We are using a highly structured, **AI-driven Software Development Lifecycle (SDLC) framework** (referred to as "SpecKit"). This framework uses custom AI commands to enforce a strict pipeline from feature ideation to code implementation, ensuring every feature adheres to the project's core architectural rules.

Here is a breakdown of how the three folders work together:

---

### 1. `.claude/commands` (The AI Workflow Engine)
This folder contains customized instructions (Standard Operating Procedures) for an AI assistant (Claude) to act as different "agents" during the development process. The files map out a strict, step-by-step pipeline:

*   **`/speckit.specify`**: Takes a user's raw idea and generates a structured, non-technical **Feature Specification** (`spec.md`) focusing on user stories and measurable success criteria.
*   **`/speckit.clarify`**: An interactive agent that reads the `spec.md`, identifies ambiguities or missing edge cases, asks you exactly up to 5 multiple-choice/short-answer questions, and updates the spec based on your answers.
*   **`/speckit.plan`**: Translates the clarified spec into a **Technical Implementation Plan** (`plan.md`). It dictates the architecture, files needed, and generates required data models and API contracts.
*   **`/speckit.tasks`**: Breaks the technical plan down into an actionable, dependency-ordered **Task List** (`tasks.md`), grouping work strictly by User Story (for independent testing) and marking tasks that can be done in parallel (`[P]`).
*   **`/speckit.analyze`**: A read-only quality-assurance agent that cross-checks the `spec.md`, `plan.md`, and `tasks.md` to find inconsistencies, coverage gaps, or rule violations before any code is written.
*   **`/speckit.checklist`**: Creates "Unit Tests for English"—validating the quality and clarity of the written requirements (e.g., UX, Security, API checklists).
*   **`/speckit.implement`**: The coding agent. It reads the `tasks.md` and executes the code generation phase-by-phase (Setup -> Tests -> Core -> Integration -> Polish).
*   **`/speckit.taskstoissues`**: Uses a GitHub MCP server to convert the generated tasks into actual GitHub issues.
*   **`/speckit.constitution`**: Manages and updates the project's core rulebook.

### 2. `.specify` (Governance & Templates)
This folder acts as the "Memory and Formatting" center for the AI.

*   **`memory/constitution.md`**: This is the most critical file for the AI. It is the **non-negotiable rulebook** for the "VetLink" project. It forces the AI to follow specific architectural decisions when writing code:
    *   **Design-First:** Use OKLCH color spaces and CSS variables (no hardcoded colors).
    *   **Feature-Based Architecture:** Angular code must live in `src/app/features/[feature-name]/`.
    *   **VITA (Tiered Access):** Enforce identity verification and functional route guards (`tierGuard`) for buyers.
    *   **API-First:** Centralized API communication with typed `ServiceResult` wrappers.
    *   **Modern Angular Standards:** Enforce Standalone components and Angular Signals (no legacy NgModules or unnecessary BehaviorSubjects).
*   **`templates/`**: A collection of Markdown templates (`spec-template.md`, `tasks-template.md`, etc.) that ensure the AI always outputs documentation in a consistent, predictable format.

### 3. `specs` (The Output / Active Work)
This folder is where the output of the SpecKit pipeline lives. It houses the blueprints for specific features being built.

*   **`001-arabic-localization`**: Shows a real-world example of the framework in action.
    *   `spec.md`: The business requirements for a hybrid English/Arabic localization system, detailing how static UI and dynamic backend data should switch without a page reload.
    *   `plan.md`: The technical architecture, confirming it passes the "Constitution Check" and detailing the use of `@ngx-translate`, Angular Signals, and RTL CSS adaptation.
    *   `design-tokens-rtl.md`: Specific technical notes regarding CSS logical properties (e.g., `margin-inline-start`) and icon mirroring for the Arabic layout.

### Summary
You have built a rigorous **"Think Before You Code"** machine. Instead of asking an AI to just "write an Arabic translation feature," this system forces the AI to define the business rules, ask clarifying questions, write a technical plan, verify it against the VetLink Constitution (Angular 21 + .NET rules), break it into tasks, and *only then* write the code.
