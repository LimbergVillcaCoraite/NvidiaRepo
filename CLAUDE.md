# CLAUDE.md

Project memory for Claude Code. Area-specific rules load automatically from `.claude/rules/` when you touch matching paths.

## Project

NVDA market-data platform:

| Area | Path | Stack |
|------|------|-------|
| Data pipeline (Medallion + ML agent) | `.databricks_nvda/` | Databricks notebooks (PySpark, Delta, Unity Catalog, MLflow, LangGraph) |
| API | `backend/` | Python 3.11, FastAPI, `requests` → Databricks REST / SQL Statements API |
| Web UI | `frontend/` | React 18 + Vite 5, served by Nginx |
| Runtime / delivery | `docker-compose.yml`, `Caddyfile`, `scripts/`, `.github/workflows/` | Docker Compose, Caddy (TLS), GitHub Actions |

Data flow: Bronze → Silver → Gold → Forecast → `workspace.serving.*` tables → FastAPI → React.

## Commands

Run from the repo root unless stated otherwise.

```bash
# Backend (http://localhost:8000)
cd backend && python -m venv .venv && . .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000

# Frontend (http://localhost:5173)
cd frontend && npm ci && npm run dev
npm run build                      # must pass before opening a PR

# Full stack
docker compose up -d --build
curl -fsS http://localhost:8000/api/health   # → {"status":"ok"}

# Checks that CI runs on every PR
pip install ruff && ruff check backend
python -m compileall -q backend/app

# Databricks (deploys notebooks and resets the job — production impact, ask first)
bash scripts/databricks_deploy.sh
```

## Workflow: Spec-Driven Development (GitHub Spec Kit)

Non-trivial changes go through Spec Kit before code. Details in `specs/README.md`.

1. `/speckit-constitution` — project principles (`.specify/memory/constitution.md`). Already set; amend only by PR.
2. `/speckit-specify <what and why>` — creates `specs/NNN-name/spec.md`. The developer creates the branch (`git switch -c NNN-name`).
3. `/speckit-clarify` — resolve ambiguities before planning (recommended).
4. `/speckit-plan <tech choices>` — `plan.md` plus research/data-model/contracts, with a Constitution Check.
5. `/speckit-tasks` — ordered `tasks.md`.
6. `/speckit-analyze` — consistency check across spec, plan and tasks (recommended). `/speckit-checklist` after the plan for requirement-quality checklists.
7. `/speckit-implement` — execute tasks.

Each phase is reviewed (commit or PR) before the next. Trivial changes (typos, copy, dependency bumps, one-line fixes) skip SDD.

## Git and GitHub

Humans own history. Claude edits the working tree; a developer reviews, commits and pushes.

- Claude MUST NOT create commits, amend, push, merge, rebase, cherry-pick, revert, tag, reset `--hard`, clean, or delete branches.
- Claude MUST NOT open, merge, close or review pull requests, create releases, run or rerun workflows, or touch repo settings, secrets, variables or auth (`gh pr create|merge|close|review`, `gh release`, `gh workflow run`, `gh secret`, `gh variable`, `gh repo`, `gh api`, `gh auth`).
- Claude MUST NOT change git config or remotes.
- No AI attribution anywhere: no `Co-Authored-By: Claude …` trailers, no "Generated with Claude Code" lines, no AI mentions in commit messages, PR descriptions, code comments or docs. The human committing is the author.
- Allowed: read-only git (`status`, `diff`, `log`, `show`, `blame`), creating a local branch (`git switch -c`) when asked, and staging (`git add`) when asked.
- When work is ready, Claude stops and proposes a Conventional Commit message for the developer to use.
- These rules are enforced in `.claude/settings.json` (`permissions.deny`, `attribution`). Do not weaken them in `.claude/settings.local.json`.

Conventions for the humans committing:
- Branches off `main`: `feat/…`, `fix/…`, `chore/…`, `docs/…`; Spec Kit feature branches are `NNN-short-name`.
- Conventional Commits (`feat:`, `fix:`, `docs:`, `ci:`, `chore:`, `refactor:`, `test:`), imperative, English.
- Every change lands through a pull request. `main` auto-deploys to production (`.github/workflows/auto-deploy.yml`).

## Conventions

- Code, identifiers, commit messages and docs: English. Business comments inside notebooks may be Spanish (existing convention).
- Python: type hints on every function, f-strings, `logging` instead of `print` in library code.
- Configuration comes from environment variables; document every new one in `.env.example` (root) and the relevant `*/.env.example`.
- Table names are fully qualified: `workspace.<schema>.<table>` (schemas: `bronze`, `silver`, `gold`, `serving`, `ml`).

## Boundaries

Always:
- Keep API response shapes backward compatible; the frontend and README document them.
- Validate every user-supplied value that reaches SQL (`_normalize_symbol`, bounded `Query(..., ge=, le=)`).

Ask first:
- Changing Delta table schemas, table names, or anything under `workspace.serving.*` (the API reads it).
- Editing `docker-compose.yml`, `Caddyfile`, `.github/workflows/`, or `scripts/deploy.sh` (production path).
- Running `scripts/databricks_deploy.sh`, `databricks jobs …`, or anything that writes to the workspace.
- Adding a dependency.

Never:
- Commit `.env`, tokens, hostnames/IPs of servers, or SSH keys. Use `.env.example` with placeholders.
- Edit generated or local-only paths: `frontend/dist/`, `.tmp_dbx_nb/`, `.venv/`.
- Commit, push or perform any GitHub write action (see "Git and GitHub").

## Claude Code setup

- `.claude/rules/*.md` — path-scoped rules (`paths:` frontmatter). One rule per line, short and self-contained.
- `.claude/skills/speckit-*` — GitHub Spec Kit v1.5.1 skills (installed by `specify init`; update by re-running it, do not hand-edit).
- `.claude/settings.json` — shared team permissions (committed). Personal overrides: `.claude/settings.local.json` (git-ignored).
- When Claude repeats the same mistake, add a rule here or in `.claude/rules/` in the same PR as the fix.
