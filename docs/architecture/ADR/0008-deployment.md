# ADR-0008: Single-Container Deployment with Managed PostgreSQL

- **Status:** Proposed
- **Date:** 2026-11-30
- **Decision owner:** Project owner (pending)
- **Related:** A8, `ARCHITECTURE.md` §9

## Context

The demo needs a repeatable deployment with low operations, TLS, managed backups, a scheduler, and a database that supports the concurrency model. High availability and multi-region operation are out of scope.

## Decision

- Build one Docker image containing Django, Gunicorn, templates, and collected static assets.
- Run one web instance behind the platform TLS proxy.
- Use one managed PostgreSQL database.
- Serve static files with WhiteNoise.
- Run migrations as a release step before starting the new web process.
- Run hold-expiry cleanup as a platform cron job.
- Use environment variables for secrets and configuration.
- Expose a `/healthz` endpoint that checks database connectivity.
- Use database-backed sessions and login throttling; no Redis.
- Do not add Celery, a message broker, object storage, or a CDN.
- Propose Render with managed PostgreSQL, or Fly.io with a managed PostgreSQL provider; neither is selected or verified.

## Consequences

**Positive**

- Reproducible local and deployed runtime.
- Small operational surface and low cost.
- Managed database backups and TLS.
- Portable container that can move between providers.

**Negative**

- Single instance is not highly available.
- Platform limits, cold starts, or restarts affect availability.
- The cron job and release process depend on platform features.
- No CDN means static assets are served by the app.

## Alternatives Considered

- **Vercel/serverless plus managed Postgres:** rejected; transaction and connection behavior are less predictable for this workload.
- **Kubernetes:** rejected; excessive for a single-service demo.
- **PaaS buildpacks without Docker:** viable, but Docker gives more reproducibility.
- **Self-managed PostgreSQL:** rejected; backup and patching burden.

## Approval

Pending. The final platform, region, and instance size require owner approval.
