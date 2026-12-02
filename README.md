# agent-sync

Shared **base** `AGENTS.md` templates (commonalities only) for monorepo projects.
Project-specific details (domain context, roadmaps, database names, frontend theme names/prefixes, out-of-scope rules) live inside each project's own `AGENTS.md` files—not here.

## Structure

```text
agent-sync/
├── VERSION                  # Current semantic version of the shared base
├── CHANGELOG.md             # Summary of changes per version
├── README.md                # Sync workflow for project agents
└── base/
    ├── AGENTS.md            # Shared root monorepo, Git, Docker, and tasks.md rules
    ├── backend/
    │   └── AGENTS.md        # Shared FastAPI / SQLAlchemy / pytest rules
    └── frontend/
        └── AGENTS.md        # Shared Next.js / React / Tailwind theming & API rules
```

## How to Sync a Project (via Chat with a Project Agent)

When working inside any project repo (e.g., `vlexa`, `spr`, or a new repo), prompt that project's agent with:

> Sync our `AGENTS.md` files with the latest base in `/Users/ravisahu/installedByMe/consulting/agent-sync` while keeping all project-specific context, DB names, and theme tokens intact.

### Protocol for Project Agents

1. **Check Version:** Read `agent-sync/VERSION` and compare it against the `<!-- agent-sync-base: vX.Y.Z -->` comment in the project's `AGENTS.md` files (if missing, treat as pre-`v1.0.0`).
2. **Review Changes:** Read `agent-sync/CHANGELOG.md` and diff `agent-sync/base/` against the project's `AGENTS.md`, `backend/AGENTS.md`, and `frontend/AGENTS.md`.
3. **Merge Shared Rules Only:** Update shared sections (orchestration, Git rules, `tasks.md` workflow, backend/frontend conventions) to match `base/`.
4. **Preserve Project Specifics:** Keep or adapt `<!-- PROJECT-SPECIFIC -->` parts inside the project itself:
   - Root: client/domain context, sprint/execution roadmap, out-of-scope items, database name (`<project-database>`), client name (`<Client Name>`).
   - Frontend: app display name (`<project-frontend>`), theme names (`<website-theme>`, `<app-theme>`), and CSS token prefix (`<theme-prefix>`, e.g., `spr` or `agent`).
5. **Stamp Version:** Update the top marker `<!-- agent-sync-base: vX.Y.Z -->` in each synced file so future syncs know the baseline version.

## Updating the Base (Promoting New Commonalities)

When a general rule improves inside a project and should apply everywhere:
1. Update the corresponding file(s) under `base/` (keeping them free of project-specific names).
2. Bump `VERSION` (semver: patch for clarifications, minor for new shared rules/sections, major for breaking workflow changes).
3. Document the change in `CHANGELOG.md`.
