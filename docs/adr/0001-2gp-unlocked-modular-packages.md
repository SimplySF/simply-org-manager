# 0001. Ship as modular 2GP unlocked packages

- Status: Accepted
- Date: 2026-12-01
- Deciders: Project lead

## Context and problem

The product spans independent capabilities (Launchpad, Access, Release, Cases, VCS) that customers may adopt separately, and runs in a Hub org plus many spoke orgs.

## Options considered

1. One unlocked package containing everything.
2. Several unlocked packages in an acyclic dependency graph around a shared Core.
3. 2GP managed packages.

## Decision

Option 2: nine 2GP unlocked packages (see [solution design](../design/solution-design.md#module-architecture)). Modules that need each other without a hard dependency use interfaces resolved through Core's service registry.

## Consequences

- Customers install only what they need; spokes carry only Core and the Agent.
- Package code and metadata are visible and editable in subscriber orgs; no IP protection and no protected custom metadata.
- CI must build and test each package against only its declared dependencies (NFR-09).
- Namespace choice is still open.
