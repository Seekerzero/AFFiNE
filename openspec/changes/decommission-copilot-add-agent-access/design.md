## Context

AFFiNE Copilot is cross-cutting across frontend, backend, realtime, migrations, provider integrations, and feature gates. Removing it in one destructive pass is risky.
Agent access must be built as a separate, auditable plane rather than reusing user-facing Copilot flows.

## Goals / Non-Goals

**Goals:**
- First disable Copilot surfaces and server module loading.
- Then progressively clean unused Copilot code/data.
- Add MCP/CLI operations for docs, folders, Projects, search, Zotero/arXiv, and milestones.
- Enforce scoped tokens, audit logs, dry-run, and idempotency.

**Non-Goals:**
- Do not build conversational AI UI.
- Do not support arbitrary provider BYOK in the first agent-access layer.

## Decisions

1. Use phased decommissioning.
   - Rationale: Copilot has DB/API/realtime coupling; phase gates reduce regressions.

2. Introduce agent-access as a separate module.
   - Rationale: agent automation should be explicit and auditable, not hidden behind UI flows.

3. Write operations require dry-run and idempotency support.
   - Rationale: agents can repeat tool calls; safe semantics prevent duplicate or destructive changes.

## Risks / Trade-offs

- [Risk] Removing Copilot breaks unrelated editor code → Mitigation: first hide/disable, then delete after tests.
- [Risk] Agent token scopes become too broad → Mitigation: define workspace/doc/folder/project/action scopes and default deny.
