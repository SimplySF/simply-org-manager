# 0002. Track work in GitHub Issues and Projects, design as docs-as-code

- Status: Accepted
- Date: 2026-12-01
- Deciders: Project lead

## Context and problem

Maintainers need to refine requirements and design, then track implementation. Options were GitHub Issues + Projects, GitLab Issues, OpenProject, Plane, Taiga and Jira.

## Decision

- Requirements and design live as Markdown in `docs/`, changed by pull request.
- Work is tracked as GitHub issues (one Feature issue per module with requirement sub-issues) in one GitHub Project with Module, Priority, Requirement ID and Size fields.
- Phases are repository milestones.
- Open design questions are issues labelled `design-question`; each resolved question ends in an ADR pull request.

## Consequences

- Free, next to the code, and the same platform as the GitHub integration we are building.
- No formal traceability matrix; requirement IDs in issue titles and docs provide it.
- Requirement text has one source of truth: `docs/requirements/`. Issue bodies link to it rather than restating changes.
