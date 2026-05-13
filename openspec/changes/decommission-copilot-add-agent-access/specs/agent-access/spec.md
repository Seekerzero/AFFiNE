## ADDED Requirements

### Requirement: Agents use scoped access tokens
The system SHALL require agent access tokens with explicit workspace, resource, and action scopes for MCP/CLI operations.

#### Scenario: Agent lacks write scope
- **WHEN** an agent token has read-only scope and requests a document write
- **THEN** the system rejects the request and records the denied operation

### Requirement: Agent writes are auditable and safe
The system SHALL support dry-run and idempotency for agent write operations and SHALL record audit logs for successful and denied writes.

#### Scenario: Repeated idempotent write
- **WHEN** an agent repeats a write request with the same idempotency key
- **THEN** the system returns the original result without creating duplicate changes

### Requirement: MCP and CLI expose the same core operations
The system SHALL implement MCP and CLI on top of a shared SDK so behavior is consistent across agent clients.

#### Scenario: Read project through MCP and CLI
- **WHEN** an agent reads the same Project through MCP and CLI
- **THEN** both clients return equivalent project data subject to the same permissions
