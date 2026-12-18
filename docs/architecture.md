# Architecture and migration (0.3.0)

This repository is an independent protocol MCP server. It follows OPCUA-MCP's
instance-owned composition, explicit MCP contract and application/adapter split.
It has no runtime dependency on another IndustriAgents protocol repository or
on IndustriConnect-MCPs. The umbrella repository can pin this repository as a
submodule and launch its released command.

## Execution path

```mermaid
flowchart LR
  Client[MCP client] -->|stdio| Contract[Protocol contract and dispatcher]
  Contract --> Execution[Instance policy, admission and audit]
  Execution --> Application[Protocol application operations]
  Application --> Adapter[Native protocol adapter]
  Adapter --> Device[Configured endpoint or bus]
```

`server.py` composes one server instance and its resources. `protocol/` owns
registration, schema dispatch, SDK request context access and wire errors.
`application/` owns reads, writes, discovery, diagnostics and metadata operations.
`domain/` holds protocol types, error/outcome vocabulary, structural ports and
policy values. `adapters/` contains the native driver and owns its connection,
retry eligibility, send tracking and cancellation fences. `infrastructure/`
contains audit and execution-context support. Compatibility modules at the old
Python import paths forward to the implementation rather than owning another
connection. Some established config/codec/metadata helpers keep their root
module paths to avoid unnecessary public import breaks.

The supported deployment is local stdio with one caller context and one
configured endpoint/bus per process. Instance ownership is not a claim of
multi-tenant authorization or remote HTTP transport support. Modbus and MQTT
provide `create_server(...)` with explicit per-instance configuration; the
other protocols keep their existing server constructors with injected clients
or masters. The CLI default instance exists only for compatibility.

## Tool contract

`contract/tools.json` is the reviewed contract, including JSON schemas, routing,
legacy names and the result envelope. Its identical packaged resource is
`profibus-python/src/profibus_mcp/_contract/tools.json`.
Run `python scripts/verify_contract.py` to reject drift. There is no second
TypeScript implementation: npm carries the same wheel as the PyPI release.

| Advertised tool | Modes | Effect |
|---|---|---|
| `read_inputs` | `address`, `alias` | Read/local |
| `write_outputs` | `address`, `alias` | Changes state or consumes events |
| `scan_bus` | No mode selector | Read/local |
| `read_diagnosis` | No mode selector | Read/local |
| `list_slaves` | No mode selector | Read/local |
| `load_gsd_file` | No mode selector | Read/local |
| `get_master_status` | No mode selector | Read/local |

A mode selects one protocol operation. Parameters from different modes cannot
be mixed; unknown parameters fail before dispatch. Alias/tag modes resolve
through the existing configured map and preserve its scaling and validation.
Legacy names remain callable but are omitted from `tools/list`. Names retained
in both catalogs accept the old address form without the new selector for
migration. Those legacy forms and direct tools without a mode selector retain native
argument validation and coercion. Unknown arguments are rejected before native
validation, including on every compatibility route.

| Legacy name | Advertised replacement |
|---|---|
| `read_slave_by_alias` | `read_inputs` |
| `write_slave_by_alias` | `write_outputs` |
| `test_slave_communication` | `read_diagnosis` |
| `ping` | `get_master_status` |

Every tool returns `{success, data, error, meta}`. On the wire, `success:false`
sets MCP `isError:true`; structuredContent and the JSON text describe the same
result. Writes preserve `meta.outcome` and `meta.request_sent` from the native
adapter. A timeout/cancellation after possible dispatch is uncertain, never
converted to not_sent. There is no new generic retry loop. In particular,
retrying an unknown control outcome can apply a physical action twice.

## Bounded requests and failure outcomes

The contract declares `limits.maxNestingDepth` (32), `maxContainerItems`
(10,000), and `maxTotalValues` (50,000). An iterative walk checks these bounds,
JSON types, finite numbers and valid Unicode before schema validation, policy
admission or native dispatch. The configured `max_request_bytes` then limits
serialized arguments, including escaping. These checks bound application work
after the MCP SDK has decoded a transport frame; they are not a transport-frame
size limit.

Upfront native signature validation preserves existing coercion and proves a
refused call was `not_sent`. A handler or result-conversion failure, including a
Pydantic validation failure, does not prove that: an unexpected control error
returns `outcome: "unknown"`, `request_sent: null` and a generic MCP error without
replaying the operation or exposing its payload. Established adapter outcomes
remain authoritative. Cancellation releases admission and audits an unknown
outcome when no result was observed. If final audit persistence fails, JSON text
and structured content both carry `meta.audit_error` without changing the
observed control outcome.

## Deployment policy and audit

Set `PROFIBUS_POLICY_FILE` to an explicit JSON policy file. Unknown fields
and invalid types fail at server construction. Without a policy file the native
protocol write gates continue to apply; writes are disabled by default.

```json
{
  "read_only": true,
  "allowed_tools": null,
  "allowed_operations": null,
  "max_in_flight": 64,
  "max_request_bytes": 1048576,
  "audit_path": null
}
```

`allowed_tools` restricts canonical tool names; `allowed_operations` restricts
the concrete handler names in the contract's routes. Null means unrestricted;
an empty array denies everything. Legacy names map to the same canonical
policy, so they cannot bypass it. `read_only` also denies non-read-only
operations such as scans or event-consuming polls. This is tool/operation
policy, not resolved-address or engineering-value authorization. Existing
protocol maps, value limits and write/system gates remain authoritative for
those checks. No new OPC UA-style namespace or physical interlock semantics
are implied for these different protocols.

Admission rejects excess calls immediately, with one additional slot reserved
for a local read-only diagnostic. It does not create an unbounded wait queue.
The native adapter still owns ordering and pending native I/O. Cancellation
releases the MCP admission slot; a cancelled worker thread is not assumed to
have stopped, and native send fences remain responsible for that case.

When `audit_path` is set, a write intent is appended and fsynced before dispatch.
Failure to persist that intent refuses dispatch. The final observed outcome is
appended with the same call ID; a missing result after process failure means
unknown, not success. Failure to persist a result is logged and marked
`meta.audit_error`, without resending the operation or changing its outcome.
Audit records omit payloads and credentials. Manage file retention externally;
this append-only log is not a tamper-proof external audit service.

Policy documents are read only from regular files, with a 64 KiB read bound and
at most 16 JSON nesting levels. Duplicate fields are rejected. The size bound
still applies if a file grows during the read. Audit destinations must also be
regular files; devices and pipes are refused before any audit record is written.
A FIFO cannot block policy loading or audit admission while waiting for a peer.

## Protocol capability limits

The mock backend exercises DP-style I/O and diagnostics. The disabled `serial` compatibility backend remains available. The optional `pyprofibus` backend uses a separately installed DP master runtime in an owned subprocess for configured cyclic I/O. See [its lifecycle, gates, licensing and commissioning limits](pyprofibus-backend.md). Dummy-PHY success is not evidence of a physical bus action.

## Packages

```sh
uvx profibus-mcp-server
npx -y profibus-mcp-server
```

The distribution is `profibus-mcp-server`, named like OPC UA's `opcua-mcp-server`.
0.3.0 and earlier were published as `industriagents-profibus-mcp`.
The Python import name remains `profibus_mcp`, and both `profibus-mcp` and `profibus-mcp-server`
start the server. npm requires Node 20+ and uv; uv provisions a
compatible Python on first run. npm bundles a version-checked wheel and passes
stdio, signals, environment and CLI arguments through to it. Network access is
needed on first use to resolve Python dependencies. Native drivers/permissions
are still required for live operation. The mock backend is not selected merely
because a native dependency or device is unavailable.

## Verification and release

The regression suite retains native-send counting, reply-loss, cancellation,
configuration-gate and stdio checks. New architecture tests exercise all
consolidated routes, unknown/mixed arguments, legacy-policy bypass, independent
admission state, durable intent failure and MCP error envelopes. npm tests
check the bundled version, argument boundaries, exit status and missing-uv
errors. See [release.md](release.md) for the registry workflow.

## Cross-review follow-up

Only explicit `request_sent: false` from a backend establishes that a failed
write was not sent. Missing or null evidence is preserved as `outcome: unknown`
with `request_sent: null`. A typed device rejection establishes that a request
was sent and rejected. None of these paths retries a write.

Invalid or missing deployment policy files are startup configuration errors:
the CLI exits with status 2, emits a diagnostic on stderr, and leaves stdout
free for MCP transport.

## Backend capability inspection

`get_master_status.data.capabilities` is a local, schema-described inventory of canonical
operations. It reports `scope: "backend_support"` and `device_verified: false`.
An operation's `supported` field describes the configured backend implementation;
`enabled` describes native configuration gates only. Neither field grants MCP
policy authorization or verifies a device's current state or reachability.
See [protocol research and capability matrix](protocol-research.md) for sources,
implementation evidence, migration notes and outstanding hardware/driver limits.

Every canonical operation now names an explicit `resultShapes` entry in
`contract/tools.json`; its advertised `outputSchema.data` embeds that shape.
After a deliberate contract edit run `python scripts/sync_contract.py` to refresh
embedded schemas and the packaged copy, then `python scripts/verify_contract.py`
to check parity. Tests validate real MCP result envelopes and matching text /
structured content; the installed wheel/npm smoke runs the advertised contract.
