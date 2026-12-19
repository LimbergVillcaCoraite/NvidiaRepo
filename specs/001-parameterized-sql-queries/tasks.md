# Tasks: Parameterized SQL queries in the API

**Input**: [spec.md](./spec.md), [plan.md](./plan.md)

## Phase 1: Setup

- [ ] T001 Capture baseline JSON for `NVDA` from the four data endpoints into a local, untracked folder — `/api/databricks/forecast/{latest,history,metrics}`, `/api/databricks/bronze/status`
- [ ] T002 Confirm the warehouse accepts `LIMIT :limit` with an `INT` parameter (one manual statement)

## Phase 2: Foundational

- [ ] T003 Add optional `parameters` argument to `execute_sql_statement` and send it in the create payload — `backend/app/databricks_client.py`

**Checkpoint**: Existing endpoints still work unchanged (no caller passes parameters yet).

## Phase 3: User Stories 1 + 2 (P1) 🎯 MVP

- [ ] T004 [US2] Parameterize `api_forecast_latest` — `backend/app/main.py`
- [ ] T005 [US2] Parameterize `api_bronze_status` — `backend/app/main.py`
- [ ] T006 [US2] Parameterize `api_forecast_history` (`symbol`, `limit`) — `backend/app/main.py`
- [ ] T007 [US2] Parameterize `api_forecast_metrics` (`symbol`, `limit`) — `backend/app/main.py`
- [ ] T008 [US1] Compare responses with the T001 baseline (SC-002)
- [ ] T009 [US2] Run injection probes from spec User Story 2 (SC-003)

**Checkpoint**: Both stories pass their independent tests.

## Phase 4: Polish

- [ ] T010 Confirm no f-string SQL with request values remains: `grep -n "f\".*WHERE\|f\"LIMIT" backend/app/main.py` is empty (SC-001)
- [ ] T011 `ruff check backend` and `python -m compileall -q backend/app` pass
- [ ] T012 Set spec status to Done and update the index in `specs/README.md`
