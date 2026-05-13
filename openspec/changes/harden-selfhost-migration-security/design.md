## Context

AFFiNE self-host uses a migration container before the main service starts. The fork adds Projects, semantic indexing, and external references, making backup and migration safety more important.
Certificate risk centers on externalUrl/host/https consistency, OAuth callbacks, mail TLS, and storage/CDN URLs.

## Goals / Non-Goals

**Goals:**
- Make upgrades auditable and fail-closed.
- Ensure migrations do not run concurrently.
- Require backup and post-check signals.
- Keep TLS private keys outside the app where possible.

**Non-Goals:**
- Do not implement a new reverse proxy.
- Do not automate every infrastructure provider.

## Decisions

1. Add preflight before migration.
   - Rationale: catch config/data risks before modifying the DB.

2. Use DB-backed migration lock.
   - Rationale: prevents concurrent migration containers/jobs.

3. Terminate TLS at reverse proxy by default.
   - Rationale: reduces application certificate handling and secret exposure.

## Risks / Trade-offs

- [Risk] Preflight blocks valid advanced deployments → Mitigation: support explicit override with audit output.
- [Risk] Backup checks are environment-specific → Mitigation: define required interface and allow implementation-specific commands.
