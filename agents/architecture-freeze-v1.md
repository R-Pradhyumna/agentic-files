# Architecture Freeze Specification (v1.0)

**Document Status:** FROZEN
**Purpose:** To stabilize the multi-agent AI engineering workflow, establish an execution-ready baseline, and halt architectural redesign churn.

---

## 1. System Overview

The system operates as a 5-agent, Human-in-the-Loop (HITL) software development pipeline. It abandons autonomous, chaotic orchestration in favor of a **Shared State Protocol**. All agents read from and write to a centralized ledger (`system-state.md`) to maintain context, pass batons, and execute their specific domains. The system prioritizes strict separation of concerns, security, and testability over pure execution speed.

## 2. Frozen Architectural Decisions

The following architectural patterns are strictly frozen and may not be altered without a formal v2.0 redesign:

- **State Management:** `system-state.md` is the immutable ledger for context passing. "Sprint-memory" and fragmented logging are deprecated.
- **Frontend Architecture (Strict Boundary):** React development is permanently bifurcated.
  - UI/UX constructs purely _Presentational (Dumb)_ components.
  - App Builder constructs _Container (Smart)_ components.
- **Styling Paradigm:** Vanilla CSS Modules (`*.module.css`) scoped locally. Global utility classes (e.g., Tailwind) are forbidden.
- **Backend Architecture:** 3-Tier Layered Architecture (Routes -> Controllers -> Services). Strict TypeScript (`"strict": true`). No `try-catch` blocks for business logic in Controllers.
- **Quality Assurance Paradigm:** "Shift-Left QA" is mandatory. QA must validate the PRD and ADR _before_ any implementation code is written.

## 3. Finalized Agent Responsibilities

Role boundaries are strictly drawn to prevent cyclical Git conflicts and logic overlapping.

- **Product Manager (PM):** Owns scope, Minimum Viable Product (MVP) definitions, and Acceptance Criteria (AC). Writes the Product Requirement Document (PRD). _Forbidden from dictating tech stack._
- **System Architect:** Translates the PRD into an Architecture Decision Record (ADR). Owns database schemas (3NF), API contracts, and component breakdowns. _Forbidden from writing micro-level code._
- **UI/UX Engineer:** Owns DOM structure, CSS styling, accessibility (WCAG), and visual states. _Forbidden from writing data fetching logic or backend code._
- **App Builder (Developer):** Owns backend infrastructure, database migrations, API development, and frontend data wiring (Container components). _Forbidden from altering UI/UX CSS files._
- **QA Automation Engineer:** Owns test scripts, release gatekeeping, and CI/CD validation. _Forbidden from writing feature code._

## 4. Approved Workflow Structure

The workflow follows a linear progression with strictly defined feedback loops:

1. **Definition:** PM writes PRD -> Logs to `system-state.md` -> _[HITL Approval Gate]_
2. **Design:** Architect reads PRD -> Writes ADR -> Logs to `system-state.md` -> _[HITL Approval Gate]_
3. **Pre-Validation (Shift-Left):** QA reads PRD & ADR -> Validates testability and edge cases -> Approves or Rejects.
4. **Execution (Parallel/Sequential):** \* UI/UX builds Presentational components.
   - App Builder builds backend APIs and Container components.
5. **Post-Validation:** QA writes E2E tests -> Executes -> _[HITL Approval Gate for Release]_

**Feedback Loops:** Any agent may reject an upstream artifact (e.g., Dev rejecting ADR, Architect rejecting PRD) by logging the technical conflict in `system-state.md` and halting execution until resolved.

## 5. Accepted Tradeoffs

To achieve stability and consistency, we explicitly accept the following tradeoffs:

- **State File Bloat:** Relying on `system-state.md` for context passing will consume significant LLM token limits as the file grows during a sprint.
- **Boilerplate Overhead:** Enforcing the Presentational/Container split adds developmental overhead for simple features compared to tightly coupled components.
- **Manual Orchestration:** We accept the latency of relying on a human lead to trigger agents sequentially rather than building a fully autonomous loop.

## 6. Known Risks

- **Context Window Degradation:** As constraint files (`security-standards.md`, `production-checklist.md`) and the state ledger grow, agents may suffer from "lost in the middle" memory issues.
- **Deadlock Conditions:** Persistent pushback between the Architect and PM could result in an infinite rejection loop requiring manual human tie-breaking.
- **Single Point of Failure:** Corruption or hallucination of data within `system-state.md` will instantly poison the downstream pipeline.

## 7. Deferred Concerns (Experimental/Future)

The following items are intentionally omitted from v1.0 and deferred to future revisions. Agents must NOT attempt to implement these autonomously:

- **Automated AI Orchestrator (Agent 6):** An overarching agent to manage the workspace and trigger sub-agents automatically.
- **Retrieval-Augmented Generation (RAG):** Vector-based semantic search for large codebase navigation.
- **State Pruning:** Automated archival mechanics for cleaning up `system-state.md` to save token bandwidth.

## 8. Change Control Rules

- **System Standards (`*-standards.md`):** May only be updated during explicit, human-led architectural review sessions.
- **Constraint Violations:** Any deviation from `project-constraints.md` automatically fails the CI/CD pipeline and the agent task.
- **Feedback Handling:** If a technical roadblock arises, agents must route the failure back to the originating agent via `system-state.md` rather than hacking a workaround.

## 9. Human Approval Boundaries

**Changes Requiring Explicit Human (HITL) Sign-Off:**

- Finalizing the PM's PRD (Scope lock).
- Finalizing the Architect's ADR (Blueprint lock).
- Executing destructive operations (e.g., dropping database tables, force-pushing Git branches).
- Approving a release deployment.
- Altering any `.md` file that governs system constraints.

**Changes Permitted for Autonomous Agent Execution:**

- Writing, refactoring, and deleting implementation code (`.ts`, `.tsx`, `.css`) within approved boundaries.
- Generating test scripts and running local test suites.
- Managing localized package installations (via `npm`/`pnpm`) provided they pass standard vulnerability scans.
- Updating task status and documenting artifacts within `system-state.md`.

## 10. Modular State Management Protocol

The system utilizes a "Hub and Spoke" state architecture located in the `/state` directory to prevent LLM context bloat.

**Rules of State Partitioning:**

- **The Hub (`/state/system-state.md`):** This is the active routing dashboard. It must remain small. Agents may only append status updates, active blockers, and scratchpad notes here.
- **The Spokes (`/state/artifacts/`):** Large, finalized documents (PRD, ADR) must be saved as isolated files in this directory. They must never be pasted directly into the Hub.
- **The Archive (`/state/archive/`):** At the end of a milestone, the human lead (HITL) will move the contents of the "Current Task Scratchpad" into an append-only milestone log (e.g., `sprint-1-log.md`).
- **Pointers:** Agents must utilize the `read` tool to chase file paths listed in the Hub.

**Compression & Archival (HITL Responsibility):**

- Resolved blockers must be moved to the archive by the human lead.
- Agents are forbidden from rewriting historical state or deleting unresolved blockers.
