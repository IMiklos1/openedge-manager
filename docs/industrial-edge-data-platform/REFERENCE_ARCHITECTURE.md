# Reference architecture

## Responsibilities

```mermaid
flowchart LR
  subgraph Edge["Site edge"]
    S["Devices and local protocol adapters"]
    A["MiNiFi and durable local spool"]
    S --> A
  end
  subgraph Central["Central data and control"]
    O["OpenEdge Manager control plane"]
    N["NiFi remote Input Port and ingress"]
    L["Durable ingest receipt and replay ledger"]
    R["Original bytes in object storage"]
    P["Parser and correlation workers"]
    D["Normalized events and database index"]
    Q["Compatibility broker and exports"]
    N --> L
    L --> R
    L --> P --> D --> Q
  end
  A -->|Outbound C2| O
  A -->|Outbound data| N
  A -->|Receipt polling| L
```

**OEM** manages edge flow design, runtime-specific compilation, artifact revisions, agent inventory, and version targeting. C2 acknowledgements record the control operation. They have no role in the receipt of production data. An already provisioned agent should keep the last validated flow and data path available during a control-plane outage. Make that an acceptance test.

**MiNiFi** claims complete source files, buffers data on durable local storage, enriches source context and sends it to the approved central endpoint. The operating system or a small local adapter can keep device-facing SMB, FTP, or HTTP behavior where a processor alone cannot satisfy it. Use the existing OEM Java or C++ option after checking the exact target manifest and platform. Ship parser dependencies separately on devices that need local parsing.

**NiFi and workers** receive files, validate source metadata, orchestrate storage and parser queues, apply correlation, and feed the normalized event sinks. Put complex format handling behind a versioned worker interface with pinned dependencies, bounded time and memory, and an explicit error result. Standard record transformations can run in NiFi. Scale parser workers without increasing C2 capacity.

The current repository verifies outbound C2 and HTTP Site-to-Site with real Java and C++ agents in its development environment. The Compose overlay provides a single development NiFi instance. Production enrollment, identity, secret handling, staged rollout, and cluster qualification are rollout work. [OEM architecture](../ARCHITECTURE.md) · [OEM security](../SECURITY.md) · [OEM implementation plan](../IMPLEMENTATION_PLAN.md)

## Durable data path

1. **Capture.** Assign a stable ingestion ID and persist source identity, original path or topic, observed time, size, hash, and flow revision before relinquishing the source. Use atomic rename or an equivalent spool commit. Preserve distinct source events with identical content.
2. **Transfer.** Send the bytes and provenance attributes over authenticated HTTP Site-to-Site. Use the receiving Input Port UUID and tested peer discovery. Where an existing receiver must remain, a compatibility HTTPS endpoint can carry the same contract with its own acceptance tests.
3. **Commit raw.** Validate integrity and persist an idempotent object key with a durable receipt record. A Site-to-Site transaction acknowledgement is transport evidence. The edge may release its local recoverable copy only after obtaining the agreed durable receipt. Prototype receipt polling or a receiver that acknowledges after a durable commit. Include a reconciler for object-write and ledger partial failures.
4. **Process.** Independently schedule versioned parse and correlation work from the raw commit. Keep unsupported and malformed data available under the approved retention and quarantine policy. Use event-time windows and durable per-key state for correlation where order or lateness matters.
5. **Publish.** Commit the business event ID, metadata index and aggregates idempotently. Commit the broker outbox row with database changes. Publish compatible messages at least once and verify consumer deduplication. Reconcile any object-store and database partial writes.
6. **Recover.** Release edge spool pressure only according to a documented retention policy. Exercise retries after a node or disk fault. Treat each node's content repository as part of the backup and recovery design. A multi-node NiFi service does not automatically give every queued item a second durable copy. [Apache NiFi administration guide](https://github.com/apache/nifi/blob/rel/nifi-2.12.0/nifi-docs/src/main/asciidoc/administration-guide.adoc)

## Network and configuration comparison

| Connection or change | Script-managed baseline | Reference target |
|---|---|---|
| Devices to edge | Existing local listeners and share access. | Keep the local, device-initiated protocols and least-privilege site ACLs. The agent's management connection is outbound. |
| Edge to central management | Project-specific config service or direct administration. | Agent-initiated, authenticated HTTPS to OEM C2. Separate administrative access and asset delivery scopes. |
| Edge to central data | Direct uploads, broker connection, optional parallel archive. | Authenticated outbound data endpoint and receipt access. Site-to-Site discovery and each advertised peer route must work through the actual proxy and firewall. Alternative HTTPS ingestion must prove equivalent receipt behavior. |
| Central to downstream | Broker, object storage, database or legacy share paths. | Keep approved central sink access with per-service identities. Limit direct WAN exposure of those internal services. |
| Metrics and administration | Local monitoring or central scraping may need additional rules. | Use outbound metric forwarding where inbound access is disallowed. Keep human-facing consoles in the administrative trust zone. |
| Configuration revision | Host packages and site-specific runtime files. | OEM flow revisions plus a separately versioned source mapping, central flow and parser release. Supply secrets by reference. Preserve audit and known-good runtime evidence. |

Centralizing flow administration leaves physical device settings, certificates, and host servicing with their owning teams. Retain the existing edge path during migration. Switch each source and consumer after proving shadow parity and rehearsing rollback. [Apache NiFi Site-to-Site](https://github.com/apache/nifi/blob/rel/nifi-2.12.0/nifi-docs/src/main/asciidoc/user-guide.adoc#site-to-site)
