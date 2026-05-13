## Context

zotero-mcp default semantic search uses ChromaDB DefaultEmbeddingFunction, documented as all-MiniLM-L6-v2 with a 256 token default input limit. AFFiNE self-host already ships with pgvector, which is better for unified backup/migration.

## Goals / Non-Goals

**Goals:**
- Use all-MiniLM-L6-v2-compatible local embeddings by default.
- Store production vectors in pgvector.
- Index AFFiNE notes, titles, summaries, Zotero metadata, and extracted PDF text chunks.
- Import arXiv papers and sync Zotero items/notes.

**Non-Goals:**
- Do not require cloud embedding providers.
- Do not automatically overwrite Zotero or AFFiNE metadata on conflict.

## Decisions

1. Default to local all-MiniLM-L6-v2 embeddings.
   - Rationale: aligns with zotero-mcp default, is free/local, and avoids external data leakage.

2. Use pgvector for production.
   - Rationale: simpler backup and migration than adding ChromaDB as a required service.

3. Treat Zotero writeback as explicit.
   - Rationale: avoids surprising bidirectional sync conflicts.

## Risks / Trade-offs

- [Risk] MiniLM quality may be insufficient for some research queries → Mitigation: keep model pluggable behind config.
- [Risk] PDF extraction can be slow or lossy → Mitigation: background jobs, per-file status, and reindex support.
- [Risk] Zotero conflicts → Mitigation: show diffs and require explicit writeback.
