# Specs — Spec-Driven Development with GitHub Spec Kit

Non-trivial changes start here, not in code. The spec is the source of truth; plan, tasks and code derive from it.

We use [GitHub Spec Kit](https://github.com/github/spec-kit) with Claude Code. Its skills (slash commands) live in `.claude/skills/speckit-*` and its scripts and templates in `.specify/`.

```
.specify/
  memory/constitution.md     # project principles, checked in every plan
  templates/                 # official Spec Kit templates (do not hand-edit)
  scripts/bash/              # helper scripts the skills call
  integration.json           # installed version (1.5.1) and integration (claude)
specs/
  NNN-feature-name/
    spec.md                  # WHAT and WHY (no technology)
    plan.md                  # HOW: architecture, Constitution Check
    research.md / data-model.md / contracts/   # created by /speckit-plan when needed
    tasks.md                 # ordered, checkable work items
```

## Flow in Claude Code

| Step | Command | Output | Review |
|------|---------|--------|--------|
| 1 | `/speckit-constitution` | `.specify/memory/constitution.md` (already done; amend by PR) | Maintainers |
| 2 | `/speckit-specify Add X so that Y…` | `specs/NNN-name/spec.md` (create branch `NNN-name` yourself) | Requester |
| 3 | `/speckit-clarify` *(recommended)* | Ambiguities resolved inside `spec.md` | Requester |
| 4 | `/speckit-plan Use FastAPI…, no new deps` | `plan.md` (+ research, data model, contracts) | Tech lead |
| 5 | `/speckit-tasks` | `tasks.md` | Implementer |
| 6 | `/speckit-analyze` *(recommended)* | Consistency report across spec/plan/tasks | Implementer |
| 7 | `/speckit-implement` | Code, ticking tasks | Pull request |

Commit after each step so every artifact is reviewable before the next one.

## Rules of thumb

- **Use SDD for**: new endpoints, schema changes, new notebooks/agents, cross-area features, anything touching `workspace.serving.*` or the deploy path.
- **Skip it for**: typos, copy changes, dependency bumps, one-line fixes.
- Requirements change → update `spec.md` first, then re-run `/speckit-plan` and `/speckit-tasks`.
- Link the spec folder in the PR description.

## Installing / updating Spec Kit

Pinned to v1.5.1 (`.specify/integration.json`). Requires [uv](https://docs.astral.sh/uv/) and Python 3.11+.

```bash
uvx --from git+https://github.com/github/spec-kit.git@v1.5.1 specify init --here --integration claude --script sh
```

Run it again to update. Review the diff afterwards and keep our `constitution.md`.

## Index

| # | Feature | Status |
|---|---------|--------|
| 001 | [Parameterized SQL queries in the API](001-parameterized-sql-queries/spec.md) | Planned |
