# Capacity model and benchmark protocol

The inputs are synthetic scenarios. The outputs are calculated planning values. The same file corpus, completion conditions, downstream contracts, and hardware must be used for a measured comparison.

## Workload and retention

Each illustrative file averages 128 KiB. Each normalized event averages 16 KiB, with one event per file for the example. Rates are continuous to expose worst-case volume. Replace averages with per-format size distributions, time-of-day traffic and actual event fan-out.

| Scenario | Agents | Files/s per agent | Total files/s | Raw MB/s | Raw GB/day | Raw TB/30 days | Raw GB per hour of outage |
|---|---:|---:|---:|---:|---:|---:|---:|
| Pilot | 12 | 2 | 24 | 3.15 | 272 | 8.15 | 11.32 |
| Shared fleet | 80 | 1 | 80 | 10.49 | 906 | 27.18 | 37.75 |
| Busy fleet | 120 | 25 | 3,000 | 393.22 | 33,974 | 1,019.22 | 1,415.58 |
| Stress fleet | 120 | 40 | 4,800 | 629.15 | 54,358 | 1,630.75 | 2,264.92 |

Use binary KiB for input sizes and decimal MB, GB and TB for capacity. Compute `raw_bytes_per_second = agents × files_per_agent_per_second × average_file_bytes`. Multiply by elapsed seconds and divide by the chosen display unit. A tenfold increase in file size scales transferred bytes tenfold while keeping the per-file scheduling and object counts fixed. A file containing many events increases downstream write and message demand even when the ingress byte rate stays the same.

At 4,800 files/s, one raw object per file implies **414.72 million raw object writes per full day**. Size metadata, index/WAL, and object-list behavior separately from bandwidth. Grouping archive objects is a different storage contract and requires equivalent retrieval, integrity, lifecycle and restore testing.

## Network comparison

For file rate `F`, raw bytes `S), events per file `q` and bytes per event `E`, model the three site uplinks as follows. Central downstream traffic and retransmissions have their own budget.

| Mode | Payload bytes/s | Pilot link Gbit/s | Shared fleet link Gbit/s | Busy fleet link Gbit/s | Stress fleet link Gbit/s |
|---|---|---:|---:|---:|---:|
| OEM raw and source context | `F × S` | 0.043 | 0.145 | 5.42 | 8.67 |
| Baseline raw and normalized stream | `F × (S + qE)` | 0.049 | 0.163 | 6.10 | 9.76 |
| Baseline with an additional raw uplink copy | `F × (2S + qE)` | 0.092 | 0.307 | 11.52 | 18.43 |

The link sizes use `payload_bytes_per_second × 8 × 1.12 / 0.65 / 1e9`, with 12% protocol overhead and 65% target utilization. The one-copy design carries about 11% fewer payload bytes than the one-copy-plus-events baseline and 53% fewer than the two-copy-plus-events case. Keep equivalent archive copies inside the center when the recovery requirements call for them.

At 629 MB/s with a 40 ms round trip, the bandwidth-delay product is approximately **25 MB** of concurrent in-flight data across the link. Verify aggregate Site-to-Site transaction size, parallelism and proxy behavior under realistic RTT. Measure C2, manifest refresh, batch starts, receipt polling, and metric forwarding as separate workloads. For example, 120 agents sending a hypothetical 2 KiB heartbeat once every 60 s generate about 4 KiB/s of steady heartbeat payload before overhead. Full manifests and synchronized reconnects need separate burst measurements.

## Central server load

Model central transport and orchestration as 3 ms of CPU time per file and the parser as 9 ms per file for the OEM case. Model the baseline central stream handling as 3 ms per normalized event, with a second 2 ms per file if its optional raw ingress is also active. These are replaceable inputs.

| Files/s | Baseline central, one uplink | Baseline central, extra raw ingress | Baseline parser across edge hosts | OEM central ingress and parser | OEM nodes with one down |
|---:|---:|---:|---:|---:|---:|
| 24 | 0.072 cores | 0.120 cores | 0.216 cores | 0.288 cores | 2 |
| 80 | 0.240 cores | 0.400 cores | 0.720 cores | 0.960 cores | 2 |
| 3,000 | 9 cores | 15 cores | 27 cores | 36 cores | 9 |
| 4,800 | 14.4 cores | 24 cores | 43.2 cores | 57.6 cores | 13 |

Use `cores = files_per_second × cpu_ms_per_file / 1000`. The last column uses `ceil(cores / (8 × 0.60)) + 1` for combined processing capacity. The 60% target and single unavailable node reserve apply to this scheduler example. Storage, database, broker, coordination and ingress redundancy still require their own sizing and failure-domain choices.

At 4,800 files/s, 3 ms of orchestration plus a 2 ms parser gives 6 nodes, while a 40 ms parser gives 44 nodes under the same rules. Measure the parser separately across file types. A worker pool can scale independently. For a low-rate single-node lab, 8 vCPU, 16–32 GiB RAM and an SSD are starting parameters for the experiment. JVM heap, garbage collection, repository bandwidth, sink I/O and network pressure determine the final hardware selection.

## Buffers and catch-up

- Required spool bytes equal incoming bytes/s times the outage interval, adjusted for headroom and the high-water trigger. Reserve `raw_bytes × 1.25 / 0.75` in this example. The stress fleet would receive about 2.26 TB in one hour. The corresponding pooled reserve is about **3.77 TB**, if the entire queue had to be held on one tier.
- For one stress-fleet agent, 40 files/s at 128 KiB means about 453 GB of raw data per day. One day needs about **755 GB** of dedicated spool allocation under the same formula. Provision each tier for the outage it owns. Account separately for copies held until durable receipt, application logs and repository metadata.
- Catch-up time equals queued files divided by sustainable processing rate minus the live arrival rate. After one hour at 4,800 files/s, a verified sustained capacity of 7,200 files/s would clear the queue in two hours while live traffic continues. Measure the actual replay rate without disconnecting the live workload.
- At the shared-fleet rate, 30 days of raw and normalized object payload total **30.58 TB logical**. Two copies and a 75% target fill yield **81.54 TB physical** before metadata, backup and version retention. For already redundant usable capacity pricing, price the logical quantity.

## Benchmark protocol

1. **Generate and pin input.** Create deterministic CSV, JSON, XML, binary and archive inputs. Save a manifest with generator version, seed, file sizes, hashes, event counts, device aliases and timestamp skew. Include duplicates, invalid frames, multiple records per file and late pairs. Use no operational data.
2. **Control variables.** Fix hardware, OS, runtime, sink durability, network route, retention and logging. Use the same input sequence for the generic gateway and OEM design. Test one and two raw uplinks separately. Log all versions, digests and load-generator parameters.
3. **Vary load and duration.** Warm for 15 minutes. Measure each rate for at least 60 minutes and run three repetitions. Change file size and event fan-out separately, then run a mixed stream and an extended soak. Exercise a synchronized start, round-trip delay and backlog replay.
4. **Instrument boundaries.** Measure ingress, durable raw commit, parser completion, database commit and message availability. Record P50/P95/P99, committed throughput, bytes and age in queue, CPU time/file, RSS/heap, GC, disk I/O, S3 requests, WAL/commit metrics and wire throughput. Report dropped, retried and duplicate business events by stable ID.
5. **Inject outages.** Stop a worker, receiver, broker or database primary one at a time. Test full WAN loss, storage throttling, node disk loss and restart with pending receipts. Count all accepted inputs and prove catch-up with the same billing and retention conditions.
6. **Report reproducibly.** Publish synthetic generator settings, baselines, config revisions, rates, retry count, integrity reconciliation and sample dispersion. Keep model outputs separate from observed data. When resources are insufficient at a target rate, report the verified sustainable rate and first saturated boundary.

See [acceptance criteria](ACCEPTANCE.md) for the migration gates.
