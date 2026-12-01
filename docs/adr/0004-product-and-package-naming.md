# 0004. Product and package naming

- Status: Accepted
- Date: 2026-12-01
- Deciders: Project lead
- Issue: #79

## Context and problem

The draft design used the working name "Multi-Org Hub" and placeholder package names (`simplysf-*`).

## Decision

- Product name: **Simply Org Manager**. Repository and base package name: `simply-org-manager`.
- App prefix: **`SOM`**.
- Each package is named `simply-org-manager-<module>` with prefix `SOM<module>`:

| Module | Package | Prefix | Status |
| --- | --- | --- | --- |
| Common (Core) | `simply-org-manager-common` | `SOMC` | Decided |
| Release Management | `simply-org-manager-rm` | `SOMRM` | Decided |
| User Access Requests | `simply-org-manager-uar` | `SOMUAR` | Decided |
| Spoke Agent | `simply-org-manager-agent` | `SOMA` | Proposed |
| Launchpad | `simply-org-manager-lp` | `SOMLP` | Proposed |
| Case Management | `simply-org-manager-cm` | `SOMCM` | Proposed |
| VCS Core | `simply-org-manager-vcs` | `SOMVCS` | Proposed |
| GitHub adapter | `simply-org-manager-vcs-github` | `SOMGH` | Proposed |
| GitLab adapter | `simply-org-manager-vcs-gitlab` | `SOMGL` | Proposed |

Proposed names become decided when the package is created; changing one before then only needs an update to this table.

## Consequences

- Requirement IDs (`CORE-`, `ACC-`, `REL-`, ...) stay as they are; IDs are never renumbered.
- Whether the per-package prefixes are also **namespaces** is decided in #73. If each package gets its own namespace, any Apex called across packages must be `global` (`@NamespaceAccessible` only works within one namespace), which affects the Common service registry design.
