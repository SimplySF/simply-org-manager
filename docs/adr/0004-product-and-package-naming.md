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
- Package prefixes are **naming prefixes, not namespaces**. They are applied to component API names so each component's owning package is obvious and names do not clash in subscriber orgs, for example:
    - Apex: `SOMC_OrgRegistryService`, `SOMUAR_ProvisioningQueueable`
    - Objects and fields: `SOMC_Managed_Org__c`, `SOMRM_Release__c`, `SOMRM_Release__c` lookup on `Case`
    - LWC: `somcOrgPicker`, `somrmEnvironmentMatrix` (LWC names must start lowercase)
    - Permission sets: `SOMUAR_Approver`
- Object names in the [solution design](../design/solution-design.md#data-model) are shown without prefixes for readability; the owning package's prefix applies.
- Whether the packages share one namespace or use none is still open in #73. Because the prefixes are not per-package namespaces, Apex calls between packages are not forced to be `global`.
