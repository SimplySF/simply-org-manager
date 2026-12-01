# 0003. Hub and spokes integrate over authenticated REST with Named Credentials

- Status: Proposed
- Date: 2026-12-01
- Deciders: Maintainers (pending review)

## Context and problem

The Hub must provision users and read inventory and deployment data in many spoke orgs.

## Options considered

1. Apex REST on a Spoke Agent, called with OAuth 2.0 JWT bearer through Named and External Credentials.
2. Salesforce Connect cross-org adapter.
3. Salesforce to Salesforce.
4. External middleware (MuleSoft, serverless relay).

## Decision

Option 1. Salesforce Connect and Salesforce to Salesforce share record data but do not write setup objects such as User and PermissionSetAssignment, and Salesforce Connect adds per-org licence cost. Middleware adds infrastructure customers must run.

## Consequences

- One integration user per spoke with least privilege (NFR-01).
- All callouts async, idempotent, and retried (NFR-06).
- Each org registration needs a certificate exchange; a guided setup is required.
