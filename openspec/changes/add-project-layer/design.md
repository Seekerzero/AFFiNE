## Context

Current AFFiNE has workspace-level organization and frontend folder/link structures, but it does not provide a first-class server-side Project container for research project management.
The new Project layer must sit below workspace and above folders/docs conceptually, while remaining compatible with existing document storage and folder/list management.

## Goals / Non-Goals

**Goals:**
- Model Project as a workspace-scoped resource.
- Represent membership with references so one doc can belong to multiple Projects.
- Provide card overview and split project detail UI.
- Add milestone planning tied to Project resources.

**Non-Goals:**
- Do not rename or replace AFFiNE workspace.
- Do not add independent project-level ACL in phase one.
- Do not copy document content into project records.

## Decisions

1. Project belongs to workspace.
   - Rationale: AFFiNE workspace already owns sync/auth/collaboration boundaries.
   - Alternative considered: a new “Project Workspace” layer. Rejected because it conflicts with AFFiNE terminology.

2. Project membership uses links/references.
   - Rationale: supports multi-project membership and avoids duplicate documents.
   - Alternative considered: moving docs into a project-owned tree. Rejected because it breaks existing document management.

3. Project permissions inherit workspace/doc permissions first.
   - Rationale: smallest safe implementation and avoids mismatched visibility bugs.
   - Future extension: project-level ACL if workspace-internal private projects are needed.

4. UI starts with timeline/progress visuals above a file list.
   - Rationale: satisfies the requested split view while leaving room for richer graph visualization later.

## Risks / Trade-offs

- [Risk] Project links can show resources the user cannot access → Mitigation: always intersect project visibility with existing doc/resource permission checks.
- [Risk] Project and folder semantics overlap → Mitigation: define Project as goal-oriented aggregation, folder/list as storage/navigation organization.
- [Risk] Visual graph scope grows too large → Mitigation: first implementation uses milestone timeline and summary cards; graph is a later enhancement.

## Migration Plan

- Add empty project tables/models; no existing data migration required for initial release.
- Existing docs remain visible outside Projects.
- Rollback can hide the Projects UI and leave project tables unused without touching document data.

## Open Questions

- Which first visual should ship: milestone timeline, progress statistics, or document relationship graph?
