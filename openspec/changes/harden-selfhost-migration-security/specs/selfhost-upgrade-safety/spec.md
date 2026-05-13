## ADDED Requirements

### Requirement: Upgrade preflight runs before migration
The system SHALL run an upgrade preflight before schema or data migrations in self-host deployments.

#### Scenario: Preflight detects missing backup
- **WHEN** preflight cannot verify a backup manifest
- **THEN** the system blocks migration and reports the missing backup requirement

### Requirement: Migration is locked
The system SHALL prevent concurrent migration jobs against the same database.

#### Scenario: Second migration starts
- **WHEN** one migration job already holds the migration lock
- **THEN** a second migration job exits without modifying the database

### Requirement: Post-check report is produced
The system SHALL produce a post-check report after migration with version, migration status, and critical service health.

#### Scenario: Migration succeeds
- **WHEN** migration completes successfully
- **THEN** the system writes a post-check report before the main service is considered ready
