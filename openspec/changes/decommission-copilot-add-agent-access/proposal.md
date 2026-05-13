## Why

The fork should not carry AFFiNE's user-facing Copilot product surface; the target system needs deterministic agent access through MCP/CLI instead.
This reduces product complexity and makes automation auditable.

## What Changes

- Disable and then remove user-facing Copilot/AI UI entry points.
- Disable backend Copilot modules, realtime providers, providers, runtime, jobs, conversations, transcript/action flows for self-host use.
- Preserve underlying document read/write capabilities needed by agents.
- Add a scoped agent access plane with MCP server, CLI, SDK, audit logs, dry-run, and idempotency.
- Non-goals: reimplementing chat Copilot or preserving provider BYOK UX.

## Capabilities

### New Capabilities
- `copilot-decommission`: Removal/disablement contract for AFFiNE Copilot surfaces and backend routes.
- `agent-access`: MCP/CLI/SDK access for agents with scoped tokens, auditability, and safe write semantics.

### Modified Capabilities

## Impact

- Backend paths: `packages/backend/server/src/plugins/copilot/**`, `models/copilot-*`, Copilot migrations, GraphQL schema, realtime providers.
- Frontend paths: AI buttons, AI onboarding, AI editor effects, AI chat entry points.
- New packages/modules: agent access backend plugin, MCP server, CLI, SDK.
