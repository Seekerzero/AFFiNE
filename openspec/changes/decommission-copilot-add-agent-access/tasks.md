## 1. Copilot Decommission

- [ ] 1.1 Inventory frontend AI/Copilot entry points and feature flags.
- [ ] 1.2 Disable AI/Copilot UI surfaces in web self-host builds.
- [ ] 1.3 Disable backend CopilotModule and CopilotRealtimeModule loading for target deployment.
- [ ] 1.4 Add explicit disabled responses for legacy Copilot routes/resolvers.
- [ ] 1.5 Add regression tests for normal document editing and sync after disabling Copilot.

## 2. Agent Access

- [ ] 2.1 Define agent token model and scopes.
- [ ] 2.2 Add audit log model for agent reads/writes.
- [ ] 2.3 Implement SDK operations for workspace, project, folder, doc, search, and external refs.
- [ ] 2.4 Implement MCP server over the SDK.
- [ ] 2.5 Implement CLI over the SDK.
- [ ] 2.6 Add dry-run and idempotency handling to write operations.
