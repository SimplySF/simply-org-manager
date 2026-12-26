# Release Management (REL)

**Package:** simply-org-manager-rm (SOMRM)  
**Default phase:** Phase 3 - Release

Centralized release tracking: pipelines, work items, deployments, gates and the environment matrix.

| ID | Requirement | Priority | Phase |
| --- | --- | --- | --- |
| REL-01 | **Release record.** Release record: name, version, type (major, minor, hotfix), application, planned dates, status. | Must | 3 |
| REL-02 | **Pipelines.** Ordered stages per application, each stage mapped to one or more orgs (for example Dev -> QA -> UAT -> Prod). | Must | 3 |
| REL-03 | **Work items.** Work items linked to releases: a Hub work item object, or an external key for GitHub/GitLab issues or Jira. | Must | 3 |
| REL-04 | **Deployment records.** Deployment records per org: source commit, tag or package version, status, test results, timestamps; created from CI or the Spoke Agent. | Must | 3 |
| REL-05 | **Promotion gates and gate API.** Promotion gates (approvals, CI green, coverage, no open P1 cases) with a status API that CI pipelines call before deploying. | Should | 4 |
| REL-06 | **Environment matrix.** Which release and package version is in each org right now. | Must | 3 |
| REL-07 | **Release calendar and freezes.** Release calendar and freeze windows, shown on the Launchpad. | Should | 3 |
| REL-08 | **Generated release notes.** Release notes generated from linked work items and merged PRs/MRs. | Could | 4 |

Priorities use MoSCoW. Requirement IDs are stable once merged: never renumber, mark removed requirements as `Withdrawn`.
