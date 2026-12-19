## What and why

<!-- One or two sentences. -->

**Spec**: <!-- specs/NNN-name/ — or "trivial, no spec" -->

## Type

- [ ] feat
- [ ] fix
- [ ] refactor / chore
- [ ] docs
- [ ] ci / infra

## Areas touched

- [ ] backend
- [ ] frontend
- [ ] databricks notebooks / job
- [ ] infra / deploy path (`docker-compose.yml`, `Caddyfile`, workflows, `scripts/`)

## Checklist

- [ ] CI is green (backend lint, frontend build)
- [ ] No secrets, hosts or IPs added; new env vars are in `.env.example`
- [ ] API responses and `workspace.serving.*` schemas are backward compatible, or the break is described below
- [ ] `tasks.md` updated (if there is a spec)
- [ ] README / docs updated if behavior changed

## Deploy impact and rollback

<!-- Merging to main deploys to production. What changes at runtime, and how to roll back? -->
