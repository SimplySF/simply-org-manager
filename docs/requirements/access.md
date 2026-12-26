# Access Requests (ACC)

**Package:** simply-org-manager-uar (SOMUAR)  
**Default phase:** Phase 2 - Access

Centralized request, approval, provisioning and review of user access across orgs.

| ID | Requirement | Priority | Phase |
| --- | --- | --- | --- |
| ACC-01 | **Access catalog and bundles.** Admins define requestable Access Bundles per org (profile, role, permission sets, PSGs, groups, queues, licences), each with an owner. | Must | 2 |
| ACC-02 | **Request submission.** Request for self or on behalf of others: one or more orgs and bundles, justification, optional end date. | Must | 2 |
| ACC-03 | **Configurable approval chain.** Configurable approval chain per bundle (manager, bundle owner, org admin) built on Flow Orchestration or Approval Processes. | Must | 2 |
| ACC-04 | **Automated provisioning.** Automated provisioning on approval through the Spoke Agent, matched on Federation ID; result and errors written back; retries are idempotent. | Must | 2 |
| ACC-05 | **Time-bound access.** Automatic revoke on end date, reminder to requester before expiry. | Should | 2 |
| ACC-06 | **Deprovisioning and leavers.** Revoke on request, and a leaver event (from HR or IdP via API) freezes the user in every org. | Must | 2 |
| ACC-07 | **Access recertification.** Access recertification campaigns: owners confirm or revoke current holders per bundle. | Should | 4 |
| ACC-08 | **Drift report.** Drift report: access granted in a spoke outside the Hub, from the nightly inventory. | Should | 4 |
| ACC-09 | **Segregation-of-duties rules.** Segregation-of-duties rules that block conflicting bundle combinations. | Could | 4 |

Priorities use MoSCoW. Requirement IDs are stable once merged: never renumber, mark removed requirements as `Withdrawn`.
