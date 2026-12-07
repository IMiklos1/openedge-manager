# Delivery effort and total cost

All ranges and rates below are example planning inputs. Collect actual timing data from a representative trial and replace the example values before committing budget or schedule.

## Installation and change lead time

The example assumes operators already have access, signed packages, a configured control plane, network approvals, and the correct edge source parameters. Central preparation, certification and access lead times are separate.

| Operation | Script-managed baseline example | OEM reference example |
|---|---:|---:|
| Install one edge host, elapsed | 50–95 min | 15–30 min |
| Install one edge host, operator effort | 25–45 min | 8–18 min |
| Install 80 hosts in 8 parallel lanes, series of waves | 8 h 20 min–15 h 50 min | 2 h 30 min–5 h |
| Install 80 hosts, total operator effort | 33 h 20 min–60 h | 10 h 40 min–24 h |
| Change a basic routing rule, with review and test | 0.5–1.5 person-days | 0.5–1 person-days |
| Add one ordinary structured parser field or mapping | 1–3 person-days | 1–3 person-days |
| Integrate a new format or protocol | 4–12 person-days | 4–15 person-days |

Wave time equals `ceil(hosts / parallel_lanes) × elapsed_per_host`. Elapsed time is also bounded by available operators and the sum of active work. A WAN sweep, firmware change, key rotation or factory maintenance window can dominate the rollout. For future parser changes, measure development and validation separately from access and machine-by-machine updates.

The OEM installation estimate assumes working enrollment, native service packaging, offline media where needed, a known-good configuration and health verification. Apply those assumptions to equivalent cold and warm starts on both sides. A one-time central operating environment and disaster-recovery readiness belong in implementation effort.

## Implementation effort

| Work package | Low | Planning | High |
|---|---:|---:|---:|
| Source inventory, contracts, fixtures and baseline | 4 | 7 | 10 |
| Windows/Linux ingress, host packaging and offline soak | 7 | 12 | 19 |
| Parser, metadata and correlation compatibility | 7 | 12 | 20 |
| Durable ingest, storage, replay and existing sinks | 8 | 14 | 22 |
| OEM enrollment, security and rollout tooling | 10 | 16 | 27 |
| Load, failover, operations and cutover | 6 | 10 | 18 |
| **Total person-days** | **42** | **71** | **116** |

At two engineers with 70% project allocation, the team delivers about seven person-days per week. The 71 person-day case takes about ten weeks of allocated engineering. Allow approximately 11–14 calendar weeks with approval and production windows for that case. The first file-source pilot fits within an illustrative 14–22 person-day portion of the total. Site-specific adapters, unsupported hardware, regulatory approval, or a parser rewrite can shift the range.

## Example TCO

Use identical data retention, business sinks, availability, recovery and traffic assumptions for both options. This example uses **USD 75 per active labor hour**, **USD 300 per month for a notional 8-vCPU processing unit** and **USD 20 per logical usable TB-month**. Replace these inputs with local prices.

| Item | Arithmetic and interpretation |
|---|---|
| Shared archive | 30.58 logical TB × USD 20 is about **USD 612/month** at 30-day shared-fleet retention. Both options incur it for equivalent data and durability. Model additional copies, vendor request charges and backups separately. |
| Incremental central compute | Two extra processing units cost **USD 600/month** in this example. Use the benchmark to determine actual incremental units, peak licenses if applicable, and shared hardware effects. |
| First deployment effort | Active time of 35 versus 13 minutes saves about 29.3 hours for 80 hosts, or **USD 2,200**. |
| Recurring operator effort | A change from 50 to 30 active hours/month saves **USD 1,500/month**, leaving **USD 900/month** after the illustrative two processing units. |
| Initial development | 71 person-days × 8 hours × USD 75 is **USD 42,600**. |
| Simple modeled payback | `(42,600 − 2,200) / 900` is about **45 months**. Price overlap, downtime risk, capacity growth and recurring support before making a decision. |

Two added units need eight saved labor hours per month at the example hourly rate to break even on recurring cost. Additional WAN or object-write charges can reverse the result. A center already close to CPU, storage or network capacity needs a new measurement rather than an assumed two-unit increase. The [capacity scenarios](CAPACITY_AND_BENCHMARK.md) show how the node and byte budgets move with load.

For the comparison, record compute, physical versus logical storage, replication, backup/restore, WAN requests and transfer, operating labor, onboarding, availability and retirement costs. Attribute control-plane, data-plane and operator time independently so savings in one layer can be compared with investment in another.
