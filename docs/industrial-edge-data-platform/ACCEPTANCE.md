# Migration and acceptance

A production migration is ready when the target meets the current source, processing, storage, and operating contracts on equivalent inputs. Each additional runtime or source protocol has its own acceptance evidence.

## Staged adoption

| Stage | Work | Gate |
|---|---|---|
| Inventory and baseline | Enumerate devices, source routes, file completion behavior, firmware, certificates, downstream consumers, retention, recovery owners and change windows. Record active, optional and planned dependencies separately. | Reproducible baseline, approved maximum outage and data durability, and per-agent plus aggregate throughput measurements. |
| File pilot | Start with one structured file source. Connect an OEM-managed MiNiFi to a central NiFi Input Port. Deliver raw bytes and one expected normalized output. | Source-to-sink correlation, matching hashes and fields, restart and outage replay proven. |
| Protocol and parser parity | Add protocol adapters, all active format families, correlation, database counters, broker outputs, exports, raw retrieval and quarantine. | Same accepted inputs and effective outputs for every active integration, with explicit exceptions signed off. |
| Operational readiness | Qualify pinned runtime profiles, host installation, credentials, failover, retention and backup. Measure queueing, deployment acknowledgements, telemetry and recovery costs. | Passed load and failure tests, known-good rollback, approved service levels and an operator runbook. |
| Shadow and cutover | Use independent archive prefixes, database targets and broker topics during shadowing. Move a small canary group and then the rest in waves. Keep approved rollback access during the transition. | Shadow diff reconciled by stable event ID. Owners confirm their consumer outcomes before retirement. |

## Test matrix

| Area | Evidence to collect |
|---|---|
| Host and device interfaces | Supported Windows and Linux builds, least-privilege service account, restart and offline installation. Verify incomplete writes, rename, path escaping, encode/decode behavior, share permissions, HTTP status codes and broker reconnects. |
| Raw archive | Byte-for-byte SHA-256 equality, independently retrievable objects, original source metadata and expected retention. Verify duplicate filenames and distinct legitimate events with identical bytes. |
| Parser contract | Field-for-field comparison on structured, binary, paired-file and multi-event archive fixtures. Check timestamp/DST, physical units, precision, nulls, unknown files, malformed data and schema drift. |
| Correlation | Match, missing key, ambiguous match, out-of-order arrival, and identical replay during worker or node replacement. Verify checkpoint and late-arrival behavior under a reproducible clock. |
| Durable completion | Crash after local staging, transport ACK, raw object write, receipt, database commit and message publish. Reconcile all accepted arrivals by stable ID. A resumed delivery must not increment the same business counter twice. |
| Disk and outages | Test backlog limits, high-water control, documented expiry and an operator replay. Run WAN, NiFi, object store, database and broker failures separately. Verify sustained catch-up while normal traffic continues. |
| Consumer compatibility | Schema and topic equivalence, broker QoS and retries, analytics/reporting results, legacy export integrity, permissions, and archival retrieval. |
| Deployment | Real agent manifest, target constraints, artifact integrity check, revision deployment, correlated ACK, invalid flow rejection, delayed or offline agent, canary and rollback. Validate that an OEM outage leaves the already applied data path able to run. |
| Observability | Queue and oldest-item age, throughput and latency, free disk and remaining spool hours, parser failures, durable receipt lag, durable commits, rejects, duplicates, rollout state and certificate expiry. Rehearse where the on-call operator finds and replays one item. |
| Access controls | Credential rotation, per-agent identity, least-privilege platform access, restricted Input Port and C2 scope, protected administrative interfaces, and safe handling of artifacts and secrets. |

## Release decision

Set the thresholds with the operator and downstream owners using the measured baseline. An example decision can require 100% raw hash match for accepted inputs, zero lost accepted test inputs, and zero double-counted business events. Set raw-commit latency separately from business completion. Specify how parser time, correlation windows and offline replay are counted.

Require the contracted sustained rate with stable queue depth and all active sinks enabled. Verify one-node-down capacity where the topology requires it. Confirm the worst sanctioned outage fits the spool and the replay meets the recovery deadline. Compare cost and operator effort at equivalent durability and retention.

Keep the prior pipeline intact until the shadow ledger, consumer replay and restore tests pass. On rollback pause new delivery for the affected sources, restore the last validated configuration or previous route, and reconcile in-flight IDs before reopening. Isolate shadow sinks throughout the transition to keep duplicate traffic out of business counters.

For smoke-test commands and already verified OEM interfaces, see the [project README](../../README.md) and [implementation plan](../IMPLEMENTATION_PLAN.md). For performance measurement, use the [synthetic benchmark protocol](CAPACITY_AND_BENCHMARK.md). This proposal adds design material and test specifications.
