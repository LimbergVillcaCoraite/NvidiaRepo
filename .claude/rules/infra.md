---
description: "Runtime, CI/CD and deployment conventions"
paths:
  - "docker-compose.yml"
  - "Caddyfile"
  - "scripts/**"
  - ".github/workflows/**"
  - "**/Dockerfile"
  - "frontend/nginx.conf"
---
# Infrastructure and CI/CD

- A push to `main` deploys to production (`auto-deploy.yml` → `scripts/deploy.sh` over SSH, health check, automatic rollback). Treat every change here as a production change.
- Secrets only through GitHub Actions secrets or the server `.env`. Never write hosts, IPs, users or keys into tracked files.
- Pin images and actions to a version (`caddy:2.8-alpine`, `actions/checkout@v4`); never `latest`.
- Containers expose ports on `127.0.0.1` only; Caddy is the only public entry point (80/443).
- Shell scripts start with `set -euo pipefail` and must be idempotent.
- Workflows declare least-privilege `permissions:`.
- Keep the health check (`/api/health`) and rollback steps in the deploy workflow.
- Describe the operational impact and rollback plan in the PR description.
