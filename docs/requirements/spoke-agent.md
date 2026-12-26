# Spoke Agent (AGT)

**Package:** simply-org-manager-agent (SOMA, proposed)  
**Default phase:** Phase 0 - Foundation

Installed in every managed org. Exposes the provisioning, inventory and reporting API the Hub calls.

| ID | Requirement | Priority | Phase |
| --- | --- | --- | --- |
| AGT-01 | **Provisioning REST API.** Apex REST API to look up, create, update, freeze and deactivate users and assign or remove permission sets, PSGs, public groups, queues and licences. | Must | 2 |
| AGT-02 | **Hub-only access and idempotency.** Accepts calls only from the registered Hub integration user; every request carries an idempotency key and correlation ID. | Must | 0 |
| AGT-03 | **Access inventory export.** Inventory export: assignable access items and current user assignments, on demand and nightly. | Should | 2 |
| AGT-04 | **Deployment and package reporting.** Reports installed package versions and recent deployment results to the Hub. | Should | 3 |
| AGT-05 | **Spoke utility-bar LWC.** Utility-bar LWC in the spoke: open the Launchpad, request access, raise a case. | Could | 1 |

Priorities use MoSCoW. Requirement IDs are stable once merged: never renumber, mark removed requirements as `Withdrawn`.
