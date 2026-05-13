## ADDED Requirements

### Requirement: Local semantic embedding is default
The system SHALL use a local all-MiniLM-L6-v2-compatible embedding model by default for semantic search.

#### Scenario: Build index without cloud key
- **WHEN** no cloud embedding API key is configured
- **THEN** the system builds embeddings using the local default model

### Requirement: Semantic search returns grounded snippets
The system SHALL return search results with source resource, similarity or ranking score, matched snippet, and navigation target.

#### Scenario: Search notes by concept
- **WHEN** a user searches with a natural language research concept
- **THEN** the system returns matching notes/resources with snippets and links

### Requirement: Index can be rebuilt safely
The system SHALL support reindexing without modifying source documents or external references.

#### Scenario: Rebuild semantic index
- **WHEN** an administrator runs reindex
- **THEN** the system rebuilds vector entries while leaving docs and Zotero/arXiv mappings unchanged
