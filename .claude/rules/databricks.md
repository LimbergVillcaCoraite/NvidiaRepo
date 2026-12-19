---
description: "Databricks notebook conventions for the NVDA Medallion pipeline and ML agent"
paths:
  - ".databricks_nvda/**"
---
# Databricks notebooks

- Files are Databricks source format: first line `# Databricks notebook source`, cells separated by `# COMMAND ----------`.
- Numbering is execution order: `00_` shared helpers/contracts, `01–07` Medallion + serving, `08–15` agent. Keep new notebooks in that scheme.
- Reuse `00_Common_Helpers` (logging, watermarks, data-quality) and `00_Agent_Contracts` (Pydantic models) via `%run`; do not copy their functions.
- Parameters come from `dbutils.widgets.text(...)` with a default, read once at the top. No hard-coded catalog or schema: use the `catalog`, `*_schema` widgets.
- Writes are idempotent and incremental: `MERGE INTO` on the natural key (`symbol`, `date`, …) gated by a watermark; never blind `append` or full `overwrite` of history tables.
- Do not use reserved Unity Catalog property names in `TBLPROPERTIES` (e.g. `table_type`, `owner`); use custom keys such as `'layer'='silver'`, `'rejects'='true'`.
- Invalid rows go to a rejects table, not silently dropped.
- Every ML run logs params, metrics and the model to MLflow under the `mlflow_experiment` widget.
- Agent decisions and events are written to `workspace.ml.agent_decisions` / `workspace.ml.agent_events_audit` through the contract models.
- Schema changes to `workspace.serving.*` break the API: ask first and update `backend/app/main.py` in the same PR.
- Job topology lives in `job_reset_payload.json`; keep task keys and `depends_on` consistent with notebook names.
- Deploying (`scripts/databricks_deploy.sh`) overwrites the workspace and resets the job: only with explicit approval.
