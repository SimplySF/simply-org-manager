# Requirements

One file per module. Each requirement has a stable ID and a matching GitHub issue titled `[ID] ...`.

| Module | Key | File | Requirements |
| --- | --- | --- | --- |
| Core | CORE | [core.md](core.md) | 7 |
| Spoke Agent | AGT | [spoke-agent.md](spoke-agent.md) | 5 |
| Launchpad | LPD | [launchpad.md](launchpad.md) | 7 |
| Access Requests | ACC | [access.md](access.md) | 9 |
| Release Management | REL | [release.md](release.md) | 8 |
| VCS Integration | VCS | [vcs.md](vcs.md) | 7 |
| Case Management | CAS | [cases.md](cases.md) | 6 |
| Non-functional | NFR | [non-functional.md](non-functional.md) | 13 |

## Phases

- **Phase 0 - Foundation:** Repo, CI, Dev Hub, Core + Spoke Agent, org registry, health checks. Gate: Hub and a spoke talk end to end in CI scratch orgs.
- **Phase 1 - Launchpad + Cases:** Launch tiles, SSO links, case record types and intake, spoke utility bar. Gate: pilot group live on the Launchpad.
- **Phase 2 - Access:** Access catalog, approval chains, provisioning and revoke, time-bound access. Gate: provision and revoke work end to end.
- **Phase 3 - Release:** Pipelines, deployments, GitHub adapter, environment matrix. Gate: a real release tracked to Production.
- **Phase 4 - Extend:** GitLab adapter, promotion gates, recertification, drift and SoD rules.

## Priority counts

- Must: 31
- Should: 13
- Could: 5
