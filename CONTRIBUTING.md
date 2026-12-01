# Contributing

## Refinement workflow

1. **Requirements live in `docs/requirements/`.** Every requirement has a stable ID (`CORE-01`, `ACC-04`, ...). Change wording, priority or phase by pull request; never renumber.
2. **Each requirement has one issue** titled `[ID] Short title`, a sub-issue of its module's `Epic:` issue. The issue holds discussion, acceptance criteria and implementation tasks; the doc holds the requirement text.
3. **Open design questions** are issues labelled `design-question`. A question is closed by the pull request that adds its ADR in `docs/adr/`.
4. **Definition of Ready:** a requirement issue is `Ready` when its text is merged in `docs/requirements/`, it has acceptance criteria, and it has a Size.
5. **Phases** are milestones. A milestone closes when its exit gate (in the milestone description) is met.

## Project board fields

| Field | Values |
| --- | --- |
| Status | Backlog, Needs refinement, Ready, In progress, In review, Done |
| Module | Core, Spoke Agent, Launchpad, Access, Release, VCS, Cases, Cross-cutting |
| Priority | Must, Should, Could, Won't (v1) |
| Requirement ID | Free text, for example `ACC-04` |
| Size | XS, S, M, L, XL |

## Naming conventions

- Branches: `feature/<REQ-ID>-short-name`, `fix/<issue>-short-name`, `docs/<topic>`.
- Commits follow [Conventional Commits](https://www.conventionalcommits.org/), with the requirement ID in the scope where it applies: `feat(ACC-04): provision bundle via agent`.
