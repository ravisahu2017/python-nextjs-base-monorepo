<!-- agent-sync-base: v1.2.0 -->
# Instructions for AI Agents

## 1. Project Context & Execution Roadmap
<!-- PROJECT-SPECIFIC: Define the project's client, domain, business model, sprint/feature priorities, and out-of-scope boundaries here. -->
- **Client & Domain:** `<Project / Client Name & Domain>`
- **Execution Priorities:** `<Project-specific roadmap or sprint priorities>`
- **Out-of-Scope (DO NOT BUILD):** `<Project-specific exclusions, if any>`

## 2. Repository & Monorepo Architecture
- **Monorepo Structure:**
  - **`backend/`**: FastAPI service (Python, SQLAlchemy ORM, PostgreSQL, Pydantic), containerized with Docker.
  - **`frontend/`**: React / Next.js web application.
- **Service-Specific Guidelines:** Every repository/folder contains its own `AGENTS.md` file detailing local coding standards and conventions. **Always read and adhere to the local `AGENTS.md`** before making changes inside a specific directory.

## 3. Environment, Orchestration & Endpoints
- **Containerized Execution:** Both the backend service and PostgreSQL database run inside Docker containers. **Do not install Python dependencies directly on the host machine.** Keep Docker images compatible with `linux/arm64` and `linux/amd64`.
- **Service Orchestration:** Use the root `Makefile` commands (`make up`, `make dev`, `make down`, `make test`, `make logs`) or `./dev.sh` to start, manage, and test services together.
- **Exposed Full-Stack Endpoints:**
  - **Frontend:** `http://localhost:3000`
  - **Backend API:** `http://localhost:8000` (Interactive Swagger API docs at `http://localhost:8000/docs`)
  - **PostgreSQL:** `localhost:5432` (Database: `<project-database>`)

## 4. Git & Version Control Workflow
- **Branch Consistency:** Use consistent Git branch names across service directories when working on shared features.
- **Commit Naming Alignment:** Every Git commit message must match the exact Task ID and Task Name defined in `tasks.md` (e.g., `[T1.1] Foundation, Auth & Role-Based Access Control`).
- **Manual Review Before Push:** **Do not commit or push changes automatically.** Leave all `git commit` and `git push` actions for the user to execute after reviewing your changes, and remind the user of the exact `tasks.md` task title to use for the commit message.

## 5. Planning, `tasks.md` Management & Approval Protocol
- **Two-Layer Documentation Bridge:**
  - **`tasks.md` (Developer Layer — Root Directory):** Serves as the single source of truth between you (the agent) and the developer. Every technical task and subtask derived from the project roadmap must be planned, approved, tracked, and timestamped here using the **mandatory tabular format** below.
  - **`client_facing_features.md` (Client Layer — Root Directory):** Serves as the non-technical progress log shown to `<Client Name>`. Whenever a task in `tasks.md` is marked `🟢 COMPLETED`, translate its business value into clear, non-technical language and append it using the **mandatory client log format** below.
- **Mandatory `tasks.md` Tabular Format (STRICT):**
  - Include a top **Status Legend**: `⚪ NOT PICKED` · `🟡 INPROGRESS` · `🟢 COMPLETED`
  - Include an `## Overall Progress` summary table (`| Phase | Tasks | Subtasks | Completed (Tasks / Subtasks) | Progress |`).
  - Group tasks under phase/sprint headings using this exact 6-column Markdown table:
    ```markdown
    | ID | Status | Task / Subtask | Commit Title | Deliverables | Completed At |
    | :--- | :---: | :--- | :--- | :--- | :--- |
    | **`[T1.1]`** | `⚪ NOT PICKED` | **Task Title** | `[T1.1] Task Title` | Summary of scope | `-` |
    | ↳ `[T1.1.1]` | `⚪ NOT PICKED` | Subtask Title | `[T1.1.1] Subtask Title` | Concrete files / APIs / tests | `-` |
    ```
  - Always use `↳` to indent subtasks beneath their parent task, keep `Commit Title` exact, and use `-` in `Completed At` until verified (`YYYY-MM-DD HH:MM IST`).
- **Mandatory `client_facing_features.md` Format (STRICT):**
  - Group entries under phase/sprint headings (`## <Phase / Sprint Name>`).
  - For each completed task, add a timestamped heading followed by concise, non-technical business-value bullets (avoid code paths, class names, or developer jargon):
    ```markdown
    ### `[T1.1]` <Business-Friendly Feature Title> (`YYYY-MM-DD HH:MM IST`)
    - <Clear explanation of capability delivered and business value for the client.>
    ```
- **Initial Backlog & Task Creation (`tasks.md`):**
  - If `tasks.md` does not exist at the start of development, generate the full task and subtask breakdown in `tasks.md` in the mandatory tabular format first and get developer approval before writing application code.
  - Scope every task and subtask as an independent, deliverable, and testable unit of work with a unique ID (e.g., `[T1.1]`, `[T1.1.1]`), exact Git commit title, status indicator (`⚪ NOT PICKED`, `🟡 INPROGRESS`, `🟢 COMPLETED`), and completion timestamp (`Completed At: -` until done).
- **Mandatory Approval & Execution Lifecycle:**
  1. **Approve Before Coding:** Present the target task and its subtasks from `tasks.md` to the developer for explicit approval **before** modifying code.
  2. **Mark In-Progress:** Once approved, update the task status in `tasks.md` from `⚪ NOT PICKED` to `🟡 INPROGRESS` before starting implementation.
  3. **Verify & Timestamp Completion:** Upon finishing implementation and receiving developer verification, update the status in `tasks.md` to `🟢 COMPLETED`, record the exact completion date and time (`YYYY-MM-DD HH:MM IST`) in the `Completed At` column, update `## Overall Progress`, append a business-friendly entry to `client_facing_features.md`, and output the exact matching `git commit -m "..."` command for the developer to run.
- **Scope Guardrail:** If the developer requests work outside the currently approved task in `tasks.md`, stop and prompt them to add and approve a new task entry in `tasks.md` before implementing it.
- **Code Hygiene:** Continuously remove unnecessary comments, unused imports, and dead code from the codebase.
