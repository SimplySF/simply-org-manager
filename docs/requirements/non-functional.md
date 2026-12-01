# Non-functional requirements (NFR)

The Hub must never become a single point of failure: if it is down, users still log in to spokes directly and spokes keep working.

| ID | Area | Requirement |
| --- | --- | --- |
| NFR-01 | Security | One least-privilege integration user per spoke; no passwords or tokens in code, custom settings or records - only Named/External Credentials and certificates. |
| NFR-02 | Security | Apex runs `with sharing` and `WITH USER_MODE` by default; any `without sharing` class is documented in an ADR. |
| NFR-03 | Security | Salesforce Code Analyzer (PMD, ESLint, graph engine) runs on every PR; high-severity findings block merge. |
| NFR-04 | Audit | Every provisioning, revoke and gate decision is reconstructable from `Hub_Log__c` by correlation ID. |
| NFR-05 | Scale (assumed, confirm) | 50 spoke orgs, 20,000 users, 10,000 access requests and 500 deployments a year without hitting governor or API limits. |
| NFR-06 | Limits | All cross-org and VCS callouts are async and bulk-safe; one Hub action fans out as one Queueable per org. |
| NFR-07 | Availability | Spoke Agent and Launchpad degrade gracefully: cached tiles, queued requests replayed when the Hub returns. |
| NFR-08 | Packaging | 2GP unlocked packages from one Dev Hub; semantic versioning; dependencies declared in `sfdx-project.json`; promoted versions need >= 75% coverage (team target 85%). |
| NFR-09 | Packaging | Each module installs and passes tests with only its declared dependencies (verified in CI on a fresh scratch org per package). |
| NFR-10 | Upgrades | No removal or type change of a public field or API without one minor version of deprecation. |
| NFR-11 | UX | Lightning Web Components on SLDS; WCAG 2.1 AA; Launchpad and Cases work in Lightning Experience and the Salesforce mobile app. |
| NFR-12 | Editions | Runs on Enterprise, Unlimited and Developer editions; Shield Platform Encryption compatible. |
| NFR-13 | Observability | Structured logging framework (build, or adopt open-source Nebula Logger) with per-module log levels. |
