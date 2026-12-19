# Feature Specification: Parameterized SQL queries in the API

**Feature branch**: `feat/001-parameterized-sql-queries`
**Created**: 2026-12-18
**Status**: Planned
**Input**: The API builds SQL by inserting request values into the query text. Today a regex on the symbol limits the risk, but the safety depends on every future endpoint remembering to validate. Make it safe by construction.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Dashboard data stays identical (Priority: P1)

As a dashboard user, I see exactly the same forecast, history, metrics and Bronze status as before the change.

**Why this priority**: The change is internal; any visible difference is a regression.

**Independent test**: Call each data endpoint for `NVDA` before and after the change and compare the JSON bodies.

**Acceptance scenarios**:

1. **Given** the latest forecast exists for `NVDA`, **When** the dashboard requests it, **Then** the response body is identical to the pre-change response.
2. **Given** a `limit` within the allowed range, **When** history or metrics are requested, **Then** at most `limit` rows are returned in the same order as today.

---

### User Story 2 - Malicious input cannot change a query (Priority: P1)

As the operator, I need any value a client sends to be treated as data, never as part of the query, so that no request can read or alter other data.

**Why this priority**: Security principle IV of the constitution.

**Independent test**: Send symbols containing quotes, comments and SQL keywords; the API answers 422 or an empty result, and the warehouse query log shows the value only as a bound parameter.

**Acceptance scenarios**:

1. **Given** `symbol=NVDA' OR '1'='1`, **When** any data endpoint is called, **Then** the API answers 422 and no query is sent.
2. **Given** a symbol that passes validation, **When** the query runs, **Then** the value reaches the warehouse as a parameter, not inside the statement text.

### Edge Cases

- Symbol with lowercase letters or surrounding spaces is normalized as today (`" nvda "` → `NVDA`).
- Unknown but valid symbol returns `row: null` / empty `rows`, not an error.
- Warehouse rejects a parameter type → API answers 502 with the warehouse message, as today.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Every data query MUST receive client-supplied values as bound parameters, never as text inside the statement.
- **FR-002**: Existing input validation (symbol format, `limit` bounds) MUST remain in place as a first line of defense.
- **FR-003**: Response shapes and status codes of all existing endpoints MUST NOT change.
- **FR-004**: The shared query helper MUST make the parameterized form the only supported way to pass values.

### Key Entities

- **Query parameter**: a name, a value and a type sent alongside a statement.

## Success Criteria *(mandatory)*

- **SC-001**: 0 occurrences of request values formatted into SQL text in the API code.
- **SC-002**: Responses for the four data endpoints are byte-identical before and after for `NVDA`.
- **SC-003**: Injection probes from User Story 2 are all rejected or neutral.

## Non-Goals

- Adding authentication to the API.
- Changing which tables or columns are queried.
- Frontend changes.

## Assumptions

- The Databricks SQL Statement Execution API used today supports named parameters on the configured warehouse.

## Review Checklist

- [x] No implementation details (stack, files, APIs)
- [x] Every requirement is testable and unambiguous
- [x] Success criteria are measurable
- [x] No `[NEEDS CLARIFICATION]` markers remain
- [x] Scope and non-goals are explicit
