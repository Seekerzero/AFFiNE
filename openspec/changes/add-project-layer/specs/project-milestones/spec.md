## ADDED Requirements

### Requirement: Project has milestones
The system SHALL allow each Project to define milestones with title, date range or due date, status, progress, description, and linked resources.

#### Scenario: Create milestone with linked document
- **WHEN** a user creates a milestone and links a document as a deliverable
- **THEN** the milestone records the document link and displays it in the Project timeline/detail UI

### Requirement: Milestone status is visible in project card
The system SHALL surface milestone progress or status summary on the Project card.

#### Scenario: Project card shows milestone progress
- **WHEN** a Project has milestones with progress values
- **THEN** the Project card displays a progress summary derived from those milestones
