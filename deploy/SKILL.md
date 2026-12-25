---
name: deploy
description: >-
  Use this skill when writing Dockerfiles, container configs, or production
  deployment scripts to enforce multi-stage builds, non-root execution,
  runtime secrets, and safe rollbacks.
---

# Deployment & Containerization

Standards for lean, secure, reproducible container builds and production deployments.

## 1. Lean & Secure Containers

- **Multi-stage builds:** Separate build toolchains from the runtime image so production containers contain only the compiled binary/assets and minimal runtime dependencies.
- **Non-root user:** Always create and switch to an unprivileged non-root user (`USER appuser`) inside production containers.
- **No build-time secrets:** Never bake `.env` files, API keys, or credentials into `Dockerfile` layers or images (`security` skill); inject secrets strictly at runtime via environment variables or a secret manager.

## 2. Production Readiness & Rollback

- **Healthchecks & graceful shutdown:** Expose a real healthcheck endpoint/command and handle `SIGTERM` cleanly so in-flight requests finish before exit.
- **Restricted exposure:** Bind only required ports, restrict CORS/origins in production, and verify rollback steps before deploying breaking changes.
