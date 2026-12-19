---
description: "React + Vite frontend conventions"
paths:
  - "frontend/**"
---
# Frontend (React + Vite)

- Function components and hooks only; no class components.
- Call the API through `API_BASE` (`import.meta.env.VITE_API_BASE`, default `/api`). Never hard-code hosts.
- Encode every query value with `encodeURIComponent`.
- Handle loading, empty and error states for each request; a failed endpoint must not blank the whole page.
- Styles go in `src/App.css`; no new CSS framework or UI library without asking.
- Build-time variables must start with `VITE_` and be listed in `frontend/.env.example`.
- Do not edit `frontend/dist/` (build output) or commit `node_modules/`.
- Use `npm ci` (lockfile is committed). Before a PR: `npm run build` passes.
