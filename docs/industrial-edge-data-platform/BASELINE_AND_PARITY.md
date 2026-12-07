# Baseline and functional parity

The baseline is a generic industrial gateway composed of host-managed listeners, collector scripts, a local disk spool, message publishing, and central storage and ETL. It is an architectural comparison model. Select the applicable rows for the deployment being assessed.

## Component inventory

| Layer | Generic gateway baseline | OEM-centered equivalent and parity check |
|---|---|---|
| Host and installation | Native services or a Linux container runtime on an edge PC. Host provisioning, startup, updates and emergency reinstall follow local runbooks. | A pinned MiNiFi package and managed service lifecycle. Preserve offline install, reboot behavior, service-account access, upgrade, and recovery. Windows, Linux, and architecture-specific builds need qualification. |
| Filesystem input | Folder polling or filesystem events. Device writers may replace, append, rename, or hold files open. | Use MiNiFi file processors where suitable. Establish completion by producer rename or a tested stability adapter. Verify naming, recursiveness, access, restart and locked-file behavior. |
| File-transfer protocols | Devices can push to SMB or FTP. Gateways can also pull from servers. Older consumers may read an existing exported share. | Keep compatible local server endpoints for push. Use agent processors or a small adapter for pull. Preserve filenames, identity, atomic handoff, transfer errors, and the existing export until contract tests pass. |
| Web input | A local receiver handles JSON or multipart input and returns device-specific status codes. | Test MiNiFi listener capability against the exact runtime and firmware. Keep a thin listener-to-spool adapter wherever request or response semantics differ. |
| Publish/subscribe input | A local broker can take device or controller messages. Routing starts from a topic and source identity. | Read authorized topics from the appropriate local or central broker. Preserve retained messages, ordering expectations, QoS, and reconnect behavior where consumers rely on them. |
| Source context | Scripts map a device, site, line, station and relative path to the appropriate parser. | Keep a versioned mapping and carry source context with the original bytes. Verify rule priority, missing values, invalid path handling, and configuration revision attribution. |
| Structured parsing | Existing code handles JSON, CSV, XML, field mappings and schema differences. | Use NiFi record processors for transformations with proven equivalence. Adapt existing approved parsing logic when fixture coverage or custom behavior makes that safer. |
| Binary and archive parsing | Vendor files can contain custom binary blocks, paired attachments or several events in one archive. | Call an independently versioned parser worker from NiFi. Keep 1:N output, event boundaries, metadata, reject reasons, and binary fidelity. Verify late or missing companion files. |
| Event identity and correlation | Scripts associate records using source identifiers, timestamps and local context. | Use stable, durable event IDs. Partition correlation by the business key, handle out-of-order events and ambiguity, and verify state recovery. Identical bytes can belong to distinct legitimate events. |
| Raw archive | An object store or share holds original bytes, metadata and retention information. | Preserve original bytes, hashes, object references, access, retention, and any required independent recovery copy. Test retrieval as well as storage. |
| Normalized outputs | A broker, ETL worker, and database validate records and drive indexes, aggregations or reports. | NiFi coordinates the same output contracts. Use idempotent writes and a transactional outbox where database updates and broker publishing interact. Compare report and counter outcomes. |
| Delivery state | A local spool records retries, throttles ingress at capacity, and quarantines unprocessable inputs. | Track local spool, transport acceptance, durable raw commit, business output commit and retry separately. Preserve retry, quarantine, explicit expiry, operator replay and disk high-water behavior. |
| Reporting and historian | Existing dashboards, SQL consumers and optional historian or analytics sinks have their own queries and retention. | Keep active sinks and interfaces until shadow comparison passes. Treat optional future sinks as additional scope with explicit tests. |
| Fleet and configuration | The host and flow configuration may be split across files, package managers and a deployment service. | OEM owns edge flow versions and target assignment. Host packages, secrets, certificates and central NiFi flow revisions have separate lifecycle owners. |
| Observability | Service logs, disk and queue metrics, broker lag and host dashboards guide on-call response. | Retain equivalent alerts for ingest age, disk, duplicates, replay, sink errors, agent status and certificate renewal. Map them to incident and recovery runbooks. |
| Test and release tooling | Device simulators, fixtures, offline installers, backup scripts and deployment automation are maintained around the pipeline. | Keep a generated replay corpus, release manifest, installation/uninstall tests, restore rehearsal and compatibility matrix. Test missing and corrupt data explicitly. |

## Comparing operating models

| Criterion | Script-managed edge | OEM, MiNiFi and central NiFi |
|---|---|---|
| Placement of work | Edge machines spend CPU on source-specific parsing. The center handles receivers, sinks and the existing ETL. | Central worker pools absorb most parser CPU. Edge work centers on I/O, hashing, spool and transfer. |
| WAN paths | A reference installation may send originals and normalized events separately. A parallel archive path can add another copy over the site boundary. | A single raw stream can feed several downstream services inside the central network. Control, receipt and telemetry traffic are sized separately. |
| Change distribution | A parser or routing change can require updating many installations. Fast local fixes depend on the packaging and rollback process. | Change and audit edge flows centrally. Update a central parser pool once per version. A runtime extension or host change still needs a package rollout. |
| Site autonomy | Local processing can produce results during a WAN outage, subject to local dependencies. | Raw collection continues against a durable spool. Keep the specific parser and sink local if a result must be published or acted on while disconnected. |
| Shared failure modes | More site-specific variation. Central brokers and sinks still affect delivery. | Stronger central dependencies for ETL. Size and test the ingress, worker pool, storage, database and replay capacity independently. |

Existing OEM capabilities and their verified runtime scope are documented in the [project implementation plan](../IMPLEMENTATION_PLAN.md) and [processor catalogs](../PROCESSOR_CATALOG.md).
