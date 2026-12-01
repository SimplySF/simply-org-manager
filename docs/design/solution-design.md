# Solution design

> Status: **Draft v0.1** for maintainer refinement. Changes go through pull requests; decisions are recorded as ADRs in [`docs/adr`](../adr).

Simply Org Manager (app prefix `SOM`) is a Salesforce-native app installed in one **Hub org**, with a lightweight **Spoke Agent** in each managed org. It gives a multi-org enterprise one place to request access, track releases, launch apps and log cases. It ships as a set of 2GP unlocked packages so customers install only the modules they need.

## Problem

Companies running 3 to 50+ orgs manage access, releases and support per org. Users hunt for the right login, admins provision by email or spreadsheet, and release status lives in Git, Jira and Slack with no Salesforce-side record of what is deployed where.

## Goals (v1)

- One landing page listing every org and app a user can reach, with SSO-aware launch tiles.
- One request-and-approve flow for user access (profile, permission sets, PSGs, public groups) across orgs, provisioned automatically into the target org.
- One release record that links work items, VCS branches/PRs/tags, target orgs and deployment results.
- Salesforce Case as the single intake for app, access and release issues, linked to the org, app and release.
- GitHub and GitLab supported through one provider-neutral interface.

## Non-goals (v1)

- Running deployments. CI/CD (GitHub Actions, GitLab CI, sf CLI) deploys; the Hub tracks and gates.
- Replacing an IdP. The Hub provisions Salesforce users; identity and SSO stay in Okta, Entra ID, etc.
- General data sync between orgs beyond the Hub's own metadata.
- 2GP managed packaging or AppExchange listing. Revisit after v1.

## Personas

| Persona | Lives in | Primary needs |
| --- | --- | --- |
| End user | Any org | Find and launch apps; request access; raise a case |
| Access approver (manager, app owner) | Hub | Approve or reject requests with context; see who has what |
| Org / platform admin | Hub + spokes | Register orgs; define requestable access bundles; audit provisioning |
| Release manager | Hub | Plan releases; see PR, build and deploy status per org; gate promotions |
| Developer | VCS + Hub | Link commits/PRs to work items; see release scope |
| Support agent | Hub | Triage cases by org, app and release; link defects back to releases |

## Module architecture

Nine unlocked packages in a strict, acyclic dependency graph. Seven install in the Hub; only Core and the Spoke Agent install in each spoke.

```mermaid
flowchart TD
  subgraph Hub["Hub org"]
    LPD[Launchpad] --> CORE[Core]
    ACC[Access] --> CORE
    CAS[Cases] --> CORE
    REL[Release] --> VCS[VCS Core]
    VCS --> CORE
    GH[GitHub adapter] --> VCS
    GL[GitLab adapter] --> VCS
  end
  subgraph Spoke["Each spoke org"]
    AGT[Spoke Agent] --> SCORE[Core]
  end
  CORE -. "REST callouts via Named Credential" .-> AGT
```

| Package | Prefix | Installs in | Depends on | Owns |
| --- | --- | --- | --- | --- |
| `simply-org-manager-common` | `SOMC` | Hub and spokes | - | Org registry, Application, connections, message contract, service registry, audit log, base permission sets |
| `simply-org-manager-agent` (proposed) | `SOMA` | Spokes | Common | Provisioning and inventory REST API, deployment reporting, utility-bar LWC |
| `simply-org-manager-lp` (proposed) | `SOMLP` | Hub | Common | Launchpad: tiles, landing page, preferences, banners |
| `simply-org-manager-uar` | `SOMUAR` | Hub | Common | User access requests: catalog, requests, approvals, grants, recertification |
| `simply-org-manager-cm` (proposed) | `SOMCM` | Hub | Common | Case management: record types, intake, routing, Org/Application fields on Case |
| `simply-org-manager-vcs` (proposed) | `SOMVCS` | Hub | Common | Provider interface, DTOs, repositories, links, webhook inbox |
| `simply-org-manager-vcs-github` (proposed) | `SOMGH` | Hub | VCS | GitHub App auth and API adapter |
| `simply-org-manager-vcs-gitlab` (proposed) | `SOMGL` | Hub | VCS | GitLab token/OAuth auth and API adapter |
| `simply-org-manager-rm` | `SOMRM` | Hub | Common, VCS | Release management: pipelines, releases, work items, deployments, gates; Release fields on Case and `Vcs_Link__c` |

Naming follows [ADR 0004](../adr/0004-product-and-package-naming.md): `simply-org-manager-<module>` with prefix `SOM<module>`. "Core" in this document means the Common package.

Modules that need each other without a hard dependency (Launchpad's "Request access" button calling Access; Cases feeding Release gates) call through interfaces registered in Core's service registry, so each module still installs on its own.

The repo will be a monorepo with one package directory per package and one `sfdx-project.json` listing them all, so CI builds every package version in dependency order.

## Cross-org integration

The Hub and spokes talk only over authenticated Salesforce REST APIs: OAuth 2.0 JWT bearer through Named and External Credentials to a dedicated integration user in each org. Every message uses the Core envelope with a correlation ID and an idempotency key, so any call can be safely retried.

```mermaid
sequenceDiagram
  actor U as Requester
  participant H as Hub (Access)
  participant A as Spoke Agent
  U->>H: Submit request (Launchpad tile)
  H->>H: Approval chain per org + bundle line
  H->>H: Queue one job per org (idempotency key)
  H->>A: REST callout: provision user + bundle
  alt success
    A-->>H: Result
    H->>H: Record grant + audit log
    H-->>U: Notify, tile unlocks
  else error
    A-->>H: Error
    H->>H: Retry with backoff; open Access Issue case on final failure
  end
```

A rejected line stops at the approval chain and notifies the requester. Approved lines fan out as one Queueable per org, so one failing spoke never blocks the others.

| Direction | Mechanism | Used for |
| --- | --- | --- |
| Hub -> spoke | Agent Apex REST, called from Queueables | Provision, revoke, inventory pull, health check |
| Spoke -> Hub | Hub Apex REST (External Client App, JWT) | Cases from the spoke utility bar, deployment reports, nightly inventory push |
| Within one org | Platform event `Hub_Event__e` | Loosely coupled module events, such as Release freezes -> Launchpad banners |
| CI -> Hub | Hub Apex REST (JWT) | Deployment start and result |
| VCS -> Hub | Webhook to a Site endpoint | PR/MR and push events |

**Registering an org**

1. Admin creates the org record in the Hub and installs Core + Agent in the spoke.
2. A guided setup creates the External Credential, Named Credential and integration user on both sides (certificate exchange for JWT).
3. The Hub runs a health check and an initial inventory pull; the org goes Active and its tile appears.

**Why plain REST rather than Salesforce Connect or Salesforce to Salesforce:** both are built for sharing record data, not for writing setup objects such as User and PermissionSetAssignment, and Salesforce Connect adds licence cost per org. REST with Named Credentials is free, writable and testable with callout mocks.

## VCS integration

Release Management talks to GitHub and GitLab only through one Apex interface, so a third provider (Bitbucket, Azure Repos) is a new adapter package, not a change to Release.

**Provider interface (`vcs-core`)**

- `IVcsProvider`: `getRepository`, `listBranches`, `getPullRequest`, `listCommits(range)`, `createTag`, `createBranch`, `getPipelineRuns`, `postCommitStatus`, `parseWebhook(headers, body)`.
- Neutral DTOs (`VcsPullRequest`, `VcsCommit`, `VcsPipelineRun`) so Release never sees GitHub or GitLab JSON.
- Adapters are picked per repository from a Custom Metadata record (provider, API base URL, Named Credential), resolved with `Type.forName`.

**Authentication**

| Provider | Method | Where the secret lives |
| --- | --- | --- |
| GitHub / GitHub Enterprise | GitHub App: JWT signed with the app's private key, exchanged for a short-lived installation token, cached in Platform Cache | Private key in Certificate and Key Management; token endpoint via Named Credential |
| GitLab.com / self-managed | Group or project access token (or OAuth app) sent as a header | External Credential with a custom header |

**Two ways events reach the Hub** (open question, see issues labelled `design-question`)

1. **CI push (recommended primary).** A reusable GitHub Action / GitLab CI template calls the Hub's authenticated REST API with deployment start, result, test summary and commit SHA. No public endpoint is needed.
2. **Webhooks (for PR/MR and push events).** A public Apex REST endpoint on a Salesforce Site verifies the signature (`X-Hub-Signature-256` for GitHub, `X-Gitlab-Token` for GitLab) before anything else, publishes a platform event and returns 202. A subscriber running as the Automated Process user does the real work, so the guest user never touches Hub data.

**Event flow for a typical change**

1. A developer branches as `feature/WI-1234-short-name` and opens a PR/MR titled with `WI-1234`.
2. The webhook links the PR to work item WI-1234 and, through it, to its release.
3. CI deploys to the QA org and pushes the result; the Hub creates a Deployment record for that org.
4. The Hub evaluates the next stage's gate and posts a commit status (`som/release-gate`) back to the PR/MR.
5. The production pipeline calls the gate API before deploying and stops if the gate is red.

**Limits and resilience**

- All callouts run in Queueables with Transaction Finalizers for retry and backoff; never in a trigger or user transaction.
- Respect provider rate-limit headers; back off and requeue rather than fail.
- Webhook deliveries are de-duplicated on the provider's delivery ID; a nightly reconcile job re-reads open PRs to repair missed events.

## Data model

Shared reference objects (Org, Application) live in Core so every module can point at them. A link between two modules' objects is always owned by the later module in the dependency chain: unlocked packages let a dependent package add fields to its dependency's objects and to standard objects, so Release adds `Release__c` to `Vcs_Link__c` and to `Case`.

| Object | Package | Purpose | Key fields and links |
| --- | --- | --- | --- |
| `Managed_Org__c` | Core | One row per connected org | Org ID (unique external ID), My Domain URL, type, tier, Named Credential name, status, last health check |
| `Org_Group__c`, `Org_Group_Member__c` | Core | Named sets of orgs | Group-Org junction |
| `Application__c` | Core | A business application spanning one or more orgs | Owner, support queue, repositories |
| `Hub_Log__c` | Core | Audit trail | Actor, org, action, correlation ID, payload hash, outcome (Big Object archive after 90 days, to confirm) |
| `Service_Registration__mdt` | Core | Module service registry | Interface name, implementing class, active |
| `Launch_Tile__c` | Launchpad | A launchable target | Application, Org, URL / SSO link, icon, visibility rule |
| `Tile_Preference__c` | Launchpad | Per-user favourites and recents | User, Tile |
| `Access_Bundle__c`, `Access_Bundle_Item__c` | Access | Requestable access per org | Org, owner, items (type + API name), approval chain |
| `Access_Request__c`, `Access_Request_Line__c` | Access | A request and its org/bundle lines | Requester, beneficiary, justification, end date; line status per org |
| `Access_Grant__c` | Access | What a user holds today, per org and bundle | User, Org, Bundle, granted by, expires, source (Hub or drift) |
| `Pipeline__c`, `Pipeline_Stage__c` | Release | Promotion path per application | Stage order, Org(s), gate rules |
| `Release__c` | Release | A versioned release | Application, version, type, planned dates, status |
| `Work_Item__c` | Release | A unit of change | Release, external key and URL (GitHub/GitLab/Jira) |
| `Deployment__c` | Release | One deployment of one release to one org | Release, Org, commit SHA / tag / package version, status, test results |
| `Vcs_Repository__c` | VCS | A repo bound to a provider | Provider config, full name, default branch, Application |
| `Vcs_Link__c` | VCS | A PR/MR, commit, branch or tag | Type, external ID, URL, state; `Work_Item__c` and `Release__c` lookups added by Release |
| `Vcs_Event__c` | VCS | Inbound event inbox for replay and debugging | Provider delivery ID (unique), type, status, processed date |
| `Case` (standard) | Cases + others | Support intake | Record types; `Org__c`, `Application__c` (Cases); `Release__c`, `Deployment__c` (Release); `Access_Request__c` (Access) |

Object names above omit the package prefix; in metadata each carries its owning package's prefix, for example `SOMC_Managed_Org__c` and `SOMUAR_Access_Request__c` ([ADR 0004](../adr/0004-product-and-package-naming.md)).

In spoke orgs the Agent stores almost nothing: it reads and writes standard User, PermissionSetAssignment and GroupMember records and keeps a small request log for idempotency.

## Phasing

| Phase | Scope | Exit gate |
| --- | --- | --- |
| 0 - Foundation | Repo, CI, Dev Hub, Core + Spoke Agent, org registry, health checks | Hub and a spoke talk end to end in CI scratch orgs |
| 1 - Launchpad + Cases | Tiles, SSO links, case record types and intake, spoke utility bar | Pilot group live on the Launchpad |
| 2 - Access | Catalog, approval chains, provision and revoke, time-bound access | Provision and revoke work end to end |
| 3 - Release | Pipelines, deployments, GitHub adapter, environment matrix | A real release tracked to Production |
| 4 - Extend | GitLab adapter, promotion gates, recertification, drift and SoD rules | - |

Each phase is a GitHub milestone; its gate is the milestone's exit criteria.
