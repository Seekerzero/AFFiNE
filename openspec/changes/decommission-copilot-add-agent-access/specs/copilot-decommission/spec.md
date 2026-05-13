## ADDED Requirements

### Requirement: Copilot UI is unavailable
The system SHALL remove or hide user-facing AI/Copilot entry points in the target web product.

#### Scenario: User opens editor
- **WHEN** a user opens a document editor
- **THEN** no AI/Copilot button, panel, onboarding, or editor AI affordance is displayed

### Requirement: Copilot backend is disabled
The system SHALL not expose functional Copilot backend routes, realtime providers, jobs, or model provider execution in the target self-host deployment.

#### Scenario: Legacy Copilot request
- **WHEN** a client calls a legacy Copilot API
- **THEN** the system returns a clear disabled response without invoking provider/runtime code
