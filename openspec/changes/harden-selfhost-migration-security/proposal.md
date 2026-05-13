## Why

The fork will carry custom data models and integrations, so self-host upgrades must become safer than a best-effort migration job.
Deployment security also needs a clear certificate/TLS boundary to avoid certificate and callback risk.

## What Changes

- Add upgrade preflight checks for version, DB, disk, backups, config schema, external URL, and TLS assumptions.
- Add migration lock and explicit backup/post-check expectations.
- Pin production config schema to a target version rather than `latest`.
- Define TLS termination and certificate handling rules.
- Reject unsafe production TLS/mail/OAuth/storage configurations.
- Non-goals: building a full deployment platform or replacing reverse proxies.

## Capabilities

### New Capabilities
- `selfhost-upgrade-safety`: Preflight, backup, migration lock, schema/data migration, and post-check requirements.
- `deployment-security`: TLS/certificate boundary, external URL validation, mail/OAuth/storage hardening.

### Modified Capabilities

## Impact

- Self-host compose and scripts, backend config validation, migration jobs, admin docs/checklists.
- Deployment defaults for reverse proxy, mail TLS, OAuth callback, storage URL allowlists.
