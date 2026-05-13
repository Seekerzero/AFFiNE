## ADDED Requirements

### Requirement: Workspace contains Projects
The system SHALL allow each AFFiNE workspace to contain multiple Projects while keeping workspace as the largest account, sync, collaboration, and permission boundary.

#### Scenario: Multiple projects in one workspace
- **WHEN** a user opens a workspace with three Projects
- **THEN** the system displays all three Projects within that workspace without creating additional AFFiNE workspaces

### Requirement: Project links existing resources
A Project SHALL aggregate existing docs, folders/lists, Zotero items, arXiv papers, and attachments by link/reference instead of copying resource content.

#### Scenario: Add existing document to project
- **WHEN** a user adds an existing document to a Project
- **THEN** the system creates a Project link and leaves the original document identity and storage unchanged

### Requirement: Document can belong to multiple Projects
The system SHALL allow the same document or resource to be linked to more than one Project.

#### Scenario: Same document in two projects
- **WHEN** a user links one document to Project A and Project B
- **THEN** the document appears in both Project file lists while remaining a single underlying document

### Requirement: Project overview uses cards and categories
The system SHALL provide a Project overview UI that displays Projects as cards and supports category/status filtering.

#### Scenario: Filter project cards by category
- **WHEN** a user selects a project category filter
- **THEN** the overview displays only Project cards matching that category

### Requirement: Project detail uses split layout
The system SHALL provide a Project detail view with visual project information above and a project-scoped file/resource list below.

#### Scenario: Open project card
- **WHEN** a user opens a Project card
- **THEN** the system shows a top visual information area and a bottom list of linked docs/resources
