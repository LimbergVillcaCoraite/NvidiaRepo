---
description: "FastAPI backend conventions"
paths:
  - "backend/**"
---
# Backend (FastAPI)

- Entry point is `backend/app/main.py`; Databricks access lives only in `backend/app/databricks_client.py`.
- Every route is `GET` under `/api/...` and returns a JSON object (never a bare list).
- Wrap Databricks calls in `try/except DatabricksCLIError` and re-raise as `HTTPException(status_code=502, ...) from exc`.
- Validate input at the edge: symbols through `_normalize_symbol`, numbers with `Query(default=..., ge=..., le=...)`.
- Never interpolate request values into SQL strings. Use Statement Execution API `parameters` with `:name` markers (see `specs/001-parameterized-sql-queries`).
- Read config with `os.getenv` plus a safe default; add new variables to `backend/.env.example` and the root `.env.example`.
- Keep the security-headers middleware, `TrustedHostMiddleware` and the CORS allow-list. Do not widen `allow_methods`.
- Pin dependencies exactly in `requirements.txt` (`package==x.y.z`).
- Before a PR: `ruff check backend` and `python -m compileall -q backend/app` pass; `uvicorn app.main:app` starts and `/api/health` returns `{"status":"ok"}`.
- New or changed endpoints are documented in the `API Endpoints` section of `README.md` in the same PR.
