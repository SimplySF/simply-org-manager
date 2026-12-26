# Core (CORE)

**Package:** simply-org-manager-common (SOMC)  
**Default phase:** Phase 0 - Foundation

Shared foundation installed in the Hub and every spoke: org registry, connections, message contract, service registry, audit log.

| ID | Requirement | Priority | Phase |
| --- | --- | --- | --- |
| CORE-01 | **Org Registry.** One record per connected org with Org ID, My Domain URL, type (production, sandbox, scratch), environment tier, owner and connection status. | Must | 0 |
| CORE-02 | **Connection management and health checks.** Each spoke is reached through a Named Credential + External Credential (OAuth 2.0 JWT bearer) to a dedicated integration user; a scheduled health check updates connection status. | Must | 0 |
| CORE-03 | **Canonical message contract.** Versioned JSON envelopes (type, version, correlation ID, source org) used for every Hub-spoke and module-module message. | Must | 0 |
| CORE-04 | **Service registry.** A Custom Metadata Type maps service interfaces to implementing classes so modules call each other without hard package dependencies. | Must | 0 |
| CORE-05 | **Audit log.** Every cross-org action writes an immutable record (actor, org, action, payload hash, outcome, correlation ID). | Must | 0 |
| CORE-06 | **Persona permission sets.** Persona permission sets and permission set groups shipped per module. | Must | 0 |
| CORE-07 | **Org groups.** Org groups (for example "EMEA production") for bulk actions and visibility rules. | Should | 2 |

Priorities use MoSCoW. Requirement IDs are stable once merged: never renumber, mark removed requirements as `Withdrawn`.
