## Why

AFFiNE workspace is already the largest account/sync/collaboration unit, but the product needs a project layer inside a workspace to organize research work without replacing existing document management.
This enables users and agents to treat a research direction, paper effort, or experiment plan as a first-class container with documents, resources, milestones, and visual status.

## What Changes

- Add a Project model under each AFFiNE workspace; one workspace can contain multiple projects.
- Allow Projects to link existing docs, folders/lists, Zotero items, arXiv papers, and attachments without copying content.
- Allow the same document/resource to belong to multiple Projects.
- Add project categories/status and a project card overview UI.
- Add project detail UI with top visual information region and bottom file/resource list.
- Add milestone schedules per Project for planning deadlines, phases, deliverables, and linked docs/resources.
- Expose Project and milestone operations to the future MCP/CLI agent access layer.
- Non-goals: replacing AFFiNE workspace, changing AFFiNE sync ownership, or adding independent project ACL in the first phase.

## Capabilities

### New Capabilities
- `project-layer`: Workspace-scoped Projects, project membership links, categories/status, card overview, and project detail layout.
- `project-milestones`: Project milestone schedules, status/progress tracking, and milestone-to-resource links.

### Modified Capabilities

## Impact

- Backend: new workspace-scoped project models, GraphQL/API resolvers, permissions inherited from workspace/doc access.
- Frontend: new Projects entry, project card overview, project detail split view, project-scoped file/resource list.
- Agent access: future MCP/CLI tools must be able to list/create/update Projects and milestones.
- Data model: project links reference existing resources and MUST NOT duplicate documents.
