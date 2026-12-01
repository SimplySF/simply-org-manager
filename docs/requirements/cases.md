# Case Management (CAS)

**Package:** simply-org-manager-cm (SOMCM, proposed)  
**Default phase:** Phase 1 - Launchpad + Cases

Salesforce Case as the single intake for application, release and access issues.

| ID | Requirement | Priority | Phase |
| --- | --- | --- | --- |
| CAS-01 | **Case record types.** Standard Case with record types: Application Support, Release Defect, Access Issue. | Must | 1 |
| CAS-02 | **Case links.** Case links to Org, Application, Release, Deployment and Access Request (each lookup owned by the module that owns the target object). | Must | 1 |
| CAS-03 | **Case intake channels.** Intake from Launchpad tiles, the spoke utility bar, Email-to-Case and an Experience Cloud form. | Must | 1 |
| CAS-04 | **Case routing.** Routing to queues by application and org owner (Omni-Channel optional). | Should | 1 |
| CAS-05 | **Release impact view.** Cases opened per org since a deployment; open P1s feed the REL-05 gate. | Should | 3 |
| CAS-06 | **Create VCS issue from case.** Create a GitHub/GitLab issue from a defect case and sync its state back. | Could | 4 |

Priorities use MoSCoW. Requirement IDs are stable once merged: never renumber, mark removed requirements as `Withdrawn`.
