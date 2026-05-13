## ADDED Requirements

### Requirement: TLS termination boundary is explicit
The system SHALL define a canonical production TLS boundary and default to reverse-proxy TLS termination with the app listening on internal HTTP.

#### Scenario: Production external URL configured
- **WHEN** production externalUrl is configured as HTTPS
- **THEN** the system validates proxy/canonical URL assumptions before accepting deployment readiness

### Requirement: Unsafe TLS bypass is rejected in production
The system SHALL reject production configuration that disables TLS verification for mail, OAuth, storage, or external callbacks unless an explicit audited override is used.

#### Scenario: Mail ignore TLS enabled
- **WHEN** production config enables mail TLS ignore behavior
- **THEN** preflight fails with a security error

### Requirement: External callback and storage URLs are allowlisted
The system SHALL validate OAuth callback, CORS/host, and storage/CDN URL settings against the canonical external URL or explicit allowlists.

#### Scenario: OAuth callback mismatch
- **WHEN** an OAuth callback URL does not match the canonical external URL or allowlist
- **THEN** preflight fails before deployment is marked ready
