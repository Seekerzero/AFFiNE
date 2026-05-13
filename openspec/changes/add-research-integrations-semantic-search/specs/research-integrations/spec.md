## ADDED Requirements

### Requirement: Import arXiv paper
The system SHALL import an arXiv paper by URL or id, including metadata and PDF association when available.

#### Scenario: Import arXiv URL
- **WHEN** a user submits an arXiv URL
- **THEN** the system creates or links an AFFiNE resource with arXiv metadata and PDF reference

### Requirement: Sync Zotero resources
The system SHALL read Zotero items, collections, attachments, and notes and map them to AFFiNE external references.

#### Scenario: Link Zotero item to document
- **WHEN** a user links a Zotero item to an AFFiNE document
- **THEN** the system records the Zotero item key and displays the association in AFFiNE

### Requirement: Write notes back to Zotero explicitly
The system SHALL allow a user or scoped agent to write an AFFiNE note to a Zotero child note only through an explicit action.

#### Scenario: Add Zotero child note
- **WHEN** a user chooses to write an AFFiNE note back to Zotero
- **THEN** the system creates or updates a Zotero child note and records the mapping
