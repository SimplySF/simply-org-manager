# Simply Org Manager

A Salesforce-native application for managing many Salesforce orgs from one **Hub org**:

- **Launchpad**: one landing page with launch tiles for every org and app a user can reach.
- **Access Requests**: request, approve, provision and review user access across orgs.
- **Release Management**: track releases, pipelines and deployments per org, integrated with GitHub and GitLab.
- **Case Management**: Salesforce Case as the single intake for application, access and release issues.

Built as modular **2GP unlocked packages** around a shared Core, with a lightweight Spoke Agent in each managed org.

> **Status:** requirements and design phase. Nothing is buildable yet.

## Where things live

| What | Where |
| --- | --- |
| Requirements (source of truth) | [`docs/requirements/`](docs/requirements/README.md) |
| Solution design | [`docs/design/solution-design.md`](docs/design/solution-design.md) |
| Architecture decisions | [`docs/adr/`](docs/adr/README.md) |
| Work tracking | GitHub Issues + the project board (see below) |

## How we work

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[Apache 2.0](LICENSE.txt)
