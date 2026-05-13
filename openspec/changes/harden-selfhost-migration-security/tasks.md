## 1. Upgrade Safety

- [ ] 1.1 Define preflight command output schema.
- [ ] 1.2 Check DB connectivity, pgvector availability, disk, config schema, and version compatibility.
- [ ] 1.3 Add migration lock around schema/data migration execution.
- [ ] 1.4 Add backup manifest requirement and post-check report.
- [ ] 1.5 Add rollback documentation for DB dump, config, and upload volume.

## 2. Deployment Security

- [ ] 2.1 Define canonical external URL validation.
- [ ] 2.2 Reject unsafe production mail TLS ignore settings.
- [ ] 2.3 Validate OAuth callback URLs against canonical external URL.
- [ ] 2.4 Validate storage/CDN URL host allowlists and signing-key handling.
- [ ] 2.5 Document reverse-proxy TLS termination defaults.
