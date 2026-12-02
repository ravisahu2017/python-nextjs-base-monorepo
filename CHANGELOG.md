# Changelog

All notable updates to the shared `base/` `AGENTS.md` templates are documented here.
Project-specific agents can read this log to see what changed between their current `agent-sync-base` version and the latest `VERSION`.

## [1.2.0] - 2026-12-02
### Changed
- **Root (`base/AGENTS.md`)**:
  - Enforced the strict 6-column tabular format for `tasks.md` (`ID | Status | Task / Subtask | Commit Title | Deliverables | Completed At`) with `## Overall Progress` summary table and `↳` subtask indentation.
  - Enforced the structured format for `client_facing_features.md` (grouped by phase/sprint, timestamped `### [T#.#] <Title> (YYYY-MM-DD HH:MM IST)` headings, non-technical business-value bullets).

## [1.1.0] - 2026-12-02
### Changed
- **Root (`base/AGENTS.md`)**:
  - Replaced `tasks.md` text checkboxes (`[ ]`, `[~]`, `[x]`) with color-coded status labels: `⚪ NOT PICKED` (greyish), `🟡 INPROGRESS` (yellowish), and `🟢 COMPLETED` (greenish).

## [1.0.0] - 2026-12-02
### Added
- Initial shared baseline extracted from the latest `spr` project guidelines:
  - **Root (`base/AGENTS.md`)**:
    - Placeholder section for project-specific context, roadmap, and out-of-scope rules.
    - Monorepo architecture (`backend/`, `frontend/`) and local `AGENTS.md` rule.
    - Containerized execution (`linux/arm64` and `linux/amd64`), `Makefile` / `./dev.sh` orchestration, and standard local endpoints.
    - Git workflow: consistent branch names, `tasks.md`-aligned commit messages, and manual review before commit/push.
    - Planning & approval protocol: `tasks.md` + `client_facing_features.md` two-layer bridge, `[ ]`/`[~]`/`[x]` status lifecycle with timestamps, scope guardrail, and code hygiene.
  - **Backend (`base/backend/AGENTS.md`)**:
    - `app/` directory structure (`api/v*`, `services/`, `models/`, `db/models/` with repository pattern) and isolated `tests/` rules.
  - **Frontend (`base/frontend/AGENTS.md`)**:
    - Next.js 16 / React 19 / TypeScript 5 / Tailwind v4 conventions, dual-theme semantic token rules (with `<theme-prefix>` placeholders), RSC vs. Client Component rules, API/auth patterns, and lint/build verification commands.
