## Why

The fork is intended for research work, so documents need semantic retrieval and direct arXiv/Zotero workflows rather than isolated note storage.
This lets users import papers, search across notes and metadata, and write notes back to Zotero.

## What Changes

- Add local-first semantic indexing using the zotero-mcp default model alignment: all-MiniLM-L6-v2.
- Prefer pgvector storage in production because AFFiNE self-host already uses Postgres/pgvector.
- Add arXiv import by URL/id and PDF/metadata association.
- Add Zotero search/sync and child note writeback.
- Add external reference mappings between AFFiNE docs/resources and Zotero/arXiv resources.
- Non-goals: automatic bidirectional overwrite sync in the first phase.

## Capabilities

### New Capabilities
- `semantic-search`: Local embedding index, hybrid search, reindexing, and result snippets.
- `research-integrations`: arXiv import, Zotero resource sync, and Zotero note writeback.

### Modified Capabilities

## Impact

- Backend/worker: semantic indexer, pgvector tables, text extraction jobs.
- Integrations: Zotero Web/local connector boundary, arXiv metadata/PDF import.
- Frontend: import flows, search UI, resource link display.
- Agent access: MCP/CLI tools for semantic search and research integrations.
