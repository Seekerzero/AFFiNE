## 1. Data Model and API

- [ ] 1.1 Add workspace-scoped Project and ProjectCategory schema.
- [ ] 1.2 Add ProjectLink schema that references doc/folder/zotero_item/arxiv_paper/attachment targets without copying content.
- [ ] 1.3 Add ProjectMilestone and ProjectMilestoneLink schema.
- [ ] 1.4 Add permission checks that inherit workspace/doc access.
- [ ] 1.5 Add GraphQL/API operations for project CRUD, category CRUD, project links, and milestones.

## 2. Frontend UX

- [ ] 2.1 Add Projects navigation entry under the existing workspace UI.
- [ ] 2.2 Build project card overview with category/status filters.
- [ ] 2.3 Build project detail split layout with top visual area and bottom file/resource list.
- [ ] 2.4 Add create/edit project and add/remove resource flows.
- [ ] 2.5 Add milestone timeline/progress UI.

## 3. Agent and Validation

- [ ] 3.1 Define MCP/CLI project and milestone operations for the agent-access change.
- [ ] 3.2 Add unit tests for multi-project document membership.
- [ ] 3.3 Add permission tests for inherited project visibility.
- [ ] 3.4 Add UI smoke tests for overview cards and project detail split view.
