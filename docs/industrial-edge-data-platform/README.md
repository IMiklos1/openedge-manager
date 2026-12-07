# Industrial edge data platform proposal

This reference design evaluates OpenEdge Manager (OEM) with Apache MiNiFi and NiFi for industrial ingestion. The comparison uses a generic script-managed gateway and generated workloads. The examples describe hypothetical deployments and cost inputs.

## Recommendation

Use OEM as the control plane, MiNiFi as the edge collector, and NiFi as the central data plane. Transport each original file once across the site boundary. Store the original bytes durably, derive normalized events, and keep the database and message contracts required by existing consumers. Run device-specific parsers centrally at first. Pilot a parser at the edge when offline decisions, latency, or selective transmission justify the additional runtime dependencies.

Start with a file-based source and one existing downstream consumer. Preserve the current path until the new path matches byte integrity, event semantics, archive behavior, recovery, and performance under comparable conditions.

| Design question | Illustrative result |
|---|---|
| Can one central node serve a small pilot? | At 24 files/s and 128 KiB per file, the raw payload is about 3.15 MB/s. A single measured deployment can establish the first baseline. |
| What if the rate is per device? | At 120 agents and 25–40 files/s per agent, the raw payload is 393–629 MB/s. The example CPU model gives 9–13 eight-vCPU processing nodes for combined CPU capacity with one node down. Network, storage, and database throughput are sized separately. |
| Where does operating effort shift? | Central policies and revisioned rollout reduce machine-by-machine flow changes. Shared storage, high availability, credential lifecycle, and recovery increase the work at the center. |
| How long would a build take? | The reference estimate is 42–116 person-days, with a 71 person-day planning case. It includes a controlled migration and control-plane hardening. |

All rates, node estimates, labor estimates, and cost examples are model outputs. The OEM tests already documented in the repository are functional integration evidence. A comparative load test and production qualification are open. [OEM implementation evidence](../IMPLEMENTATION_PLAN.md)

## Reading order

1. [Baseline and functional parity](BASELINE_AND_PARITY.md)
2. [Reference architecture and network paths](REFERENCE_ARCHITECTURE.md)
3. [Capacity model and benchmark protocol](CAPACITY_AND_BENCHMARK.md)
4. [Delivery effort and total cost](DELIVERY_AND_COST.md)
5. [Migration and acceptance gates](ACCEPTANCE.md)
