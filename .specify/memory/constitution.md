# NvidiaRepo Constitution

Non-negotiable principles for this project. Every `plan.md` checks against them. Amend only by pull request, with a version bump and a line in the amendment log.

## Core Principles

### I. Data Correctness Over Freshness
The pipeline publishes nothing it has not validated. Each layer (Bronze → Silver → Gold → Serving) applies its data-quality checks, routes invalid rows to a rejects table, and fails loudly instead of writing partial results. A stale but correct forecast is better than a fresh wrong one.

### II. Idempotent, Incremental Pipelines
Re-running any notebook or job with the same inputs produces the same tables. Writes use `MERGE` on natural keys gated by watermarks; history tables are never blindly appended or overwritten.

### III. Stable Contracts
`workspace.serving.*` tables and `/api/*` response shapes are public contracts consumed by the frontend. Changes are additive by default; a breaking change requires a spec, a migration note, and coordinated backend + frontend updates in the same release.

### IV. Secure by Default
No secrets, hostnames or IPs in Git. Every user-supplied value is validated at the API edge and bound as a parameter, never interpolated into SQL. Least privilege for tokens, CI permissions and network exposure (only Caddy is public).

### V. Reproducible, Governed ML
Every model run is traceable in MLflow (params, metrics, artifact). A challenger replaces the champion only through the validate → promote/rollback agent path, with the decision audited in `workspace.ml.*`. No manual model swaps in production.

### VI. Observable Operations
Every pipeline step logs through the shared logger with its run id. The API exposes `/api/health`. Deploys run a health check and roll back automatically on failure.

### VII. Simplicity
Prefer the existing stack (FastAPI, React, Databricks) and existing helpers (`00_Common_Helpers`, `00_Agent_Contracts`). New services, frameworks or dependencies need a justification in the plan.

## Delivery Workflow

- Spec-Driven Development for every non-trivial change: `spec.md` → `plan.md` → `tasks.md` → implementation, each reviewed in a pull request.
- `main` is always deployable and deploys automatically; work happens on short-lived branches.
- CI (rules sync, lint, build) must pass before merge.

## Governance

This constitution takes precedence over other conventions in the repo. `AGENTS.md` and `.github/instructions/` describe how we work day to day and must not contradict it. Reviewers reject plans that violate a principle without an explicit, justified exception in the plan's Complexity Tracking section.

**Version**: 1.0.0 | **Ratified**: 2026-12-18 | **Last Amended**: 2026-12-18

### Amendment log
- 1.0.0 (2026-12-18): Initial version.
