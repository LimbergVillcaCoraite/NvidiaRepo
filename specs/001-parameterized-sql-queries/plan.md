# Implementation Plan: Parameterized SQL queries in the API

**Branch**: `feat/001-parameterized-sql-queries` | **Date**: 2026-12-18 | **Spec**: [spec.md](./spec.md)

## Summary

Extend `execute_sql_statement` to accept named parameters and send them in the `parameters` field of `POST /api/2.0/sql/statements`. Rewrite the four data endpoints to use `:symbol` / `:limit` markers instead of f-strings. Validation stays as is.

## Technical Context

**Areas touched**: backend
**Language/Version**: Python 3.11
**Primary dependencies**: FastAPI 0.115, requests 2.32 (no new dependencies)
**Storage**: Reads `workspace.serving.nvda_forecast_latest`, `nvda_forecast_history`, `nvda_forecast_metrics`, `workspace.bronze.yahoo_finance_prices_raw` (unchanged)
**Testing**: Before/after JSON comparison for `NVDA`; injection probes; `ruff check backend`
**Constraints**: No response-shape change; same 45 s statement timeout

## Constitution Check

| Principle | Status | Notes |
|-----------|--------|-------|
| I. Data correctness over freshness | N/A | Read-only path |
| II. Idempotent, incremental pipelines | N/A | |
| III. Stable contracts | ✅ | Response shapes unchanged (FR-003) |
| IV. Secure by default | ✅ | Purpose of the change |
| V. Reproducible, governed ML | N/A | |
| VI. Observable operations | ✅ | Errors still surface as 502 with warehouse message |
| VII. Simplicity | ✅ | No new dependency; one helper signature change |

## Design

### Changes by area

- **backend** — `backend/app/databricks_client.py`: `execute_sql_statement(statement, profile, warehouse_id, parameters: list[dict[str, str]] | None = None, timeout_seconds=45)`; add `parameters` to the create payload when present.
- **backend** — `backend/app/main.py`: replace f-string SQL in `api_forecast_latest`, `api_bronze_status`, `api_forecast_history`, `api_forecast_metrics` with markers and pass `[{"name": "symbol", "value": s, "type": "STRING"}, {"name": "limit", "value": str(n), "type": "INT"}]`.

### Contracts

No API or table contract changes.

### Data / migration

None. Single backend deploy.

## Risks & Rollback

| Risk | Mitigation | Rollback |
|------|------------|----------|
| Warehouse rejects `LIMIT :limit` | Verify on the warehouse first; if rejected, keep `limit` as a validated int literal (already bounded by `Query(ge, le)`) and document it | Revert the PR; auto-deploy redeploys previous commit |
| Type coercion changes numeric/string output | Compare JSON before/after (SC-002) | Same |
