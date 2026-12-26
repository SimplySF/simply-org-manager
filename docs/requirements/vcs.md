# VCS Integration (VCS)

**Package:** simply-org-manager-vcs (SOMVCS), -vcs-github (SOMGH), -vcs-gitlab (SOMGL); all proposed  
**Default phase:** Phase 3 - Release

Provider-neutral integration with GitHub and GitLab.

| ID | Requirement | Priority | Phase |
| --- | --- | --- | --- |
| VCS-01 | **Provider-neutral interface.** Provider-neutral Apex interface for repos, branches, PRs/MRs, commits, tags, pipeline runs and commit statuses. | Must | 3 |
| VCS-02 | **GitHub adapter.** GitHub adapter (GitHub.com and Enterprise Server) authenticating as a GitHub App. | Must | 3 |
| VCS-03 | **GitLab adapter.** GitLab adapter (GitLab.com and self-managed) authenticating with a group/project access token or OAuth app. | Must | 4 |
| VCS-04 | **Inbound webhooks.** Inbound webhooks with signature verification, queued and processed asynchronously. | Must | 3 |
| VCS-05 | **Auto-linking by key.** Auto-linking by key convention (for example REL-0042 or WI-1234) in branch names, PR titles and commit messages. | Must | 3 |
| VCS-06 | **Outbound commit status.** Outbound commit status / check run with gate results posted back to the PR/MR. | Should | 4 |
| VCS-07 | **Create branches and tags.** Create release branches and tags from the Hub. | Could | 4 |

Priorities use MoSCoW. Requirement IDs are stable once merged: never renumber, mark removed requirements as `Withdrawn`.
