# Project Constraints & Immutable Rules

This document serves as the absolute source of truth for all architectural, styling, and structural decisions. No agent or developer may bypass these constraints without explicit human approval.

## 1. Storage & Database Management

- **Schema Design:** All relational data must be modeled to at least the Third Normal Form (3NF) to ensure data integrity before any denormalization is considered for read-performance optimization.
- **Query Execution:** Application-level looping for data retrieval (e.g., N+1 query problems) is strictly prohibited. All bulk data retrieval must be executed via optimized database joins, indexed queries, or batching.
- **Data Integrity:** Primary keys, foreign key relationships, and unique constraints must be strictly enforced at the database layer, not solely relied upon at the application layer.

## 2. Logic & Algorithmic Efficiency

- **Complexity Standards:** Any custom function processing collections larger than 1,000 items must explicitly document its Big-O Time and Space Complexity in the header docstring. Operations should aim to not exceed O(N log N) time complexity.
- **State Management:** Complex application states and workflows must be strictly modeled as deterministic Finite State Machines (FSMs) to eliminate unpredictable application behavior and edge cases.
- **Data Structures:** Default to memory-efficient data structures. Use Hash Maps/Dictionaries for O(1) lookups instead of repeatedly iterating through Arrays/Lists.

## 3. System & Resource Optimization

- **Resource Handling:** All file streams, database connections, and network sockets must be explicitly and safely closed using native environment features (e.g., `try-finally` blocks or context managers) to prevent memory leaks.
- **Concurrency:** Shared mutable state across multiple threads or asynchronous processes is forbidden. Implement message passing or use localized immutable data copies to ensure thread safety.

## 4. Language & Syntax

- **Language:** TypeScript (running on Node.js/Browser).
- **Typing:** Strict static type-checking must be enabled (`"strict": true` in `tsconfig.json`). The use of the `any` type is strictly forbidden; use `unknown` for unverified payloads and apply runtime type guards (e.g., Zod or Joi) to validate data boundaries.
- **Syntax:** Use ES6+ features exclusively. Avoid `var`; use `const` by default, and `let` only when reassignment is mathematically necessary.

## 5. Web Framework & Architecture

- **Separation of Concerns:** Backend systems must adhere strictly to a 3-Tier Layered Architecture (Routes -> Controllers -> Services).
  - **Routes:** Responsible only for mapping endpoints to controllers.
  - **Controllers:** Must only parse incoming HTTP requests, delegate data to the Service layer, and return HTTP responses. No business logic or database queries are allowed here.
  - **Services:** Must contain all core business logic and database interactions.
- **Error Handling:** Controllers must not contain `try-catch` blocks for business logic. Use a global, centralized error-handling middleware to catch exceptions and format consistent JSON error responses.

## 6. Templates & Frontend (Strictly Enforced)

- **Library:** React.js (Bootstrapped via Vite or Next.js).
- **Component Architecture:** Enforce the Container/Presentational (Smart/Dumb) component pattern.
  - Presentational components must be purely functional, relying entirely on props for data and callbacks.
  - Container components must handle state and pass data down.
- **Styling (CRITICAL OVERRIDE):** Use Vanilla CSS with a modular CSS approach (`*.module.css`). Global utility frameworks like Tailwind CSS are strictly prohibited by default. Scope all component styles locally and utilize CSS Custom Properties (variables) for all design tokens.
- **Logicless Views:** Complex conditionals (e.g., nested ternaries) inside JSX are prohibited. Extract complex display logic into cleanly named helper functions or custom hooks before the `return` statement.

## 7. Workflow & Documentation

- **Production Readiness:** Before any system architecture is approved, it must be cross-referenced against `production-checklist.md` to ensure caching, security, database indexing, and operational standards are met.
- **Modular State Logging:** As the mandatory final step of every task, agents must log their exact actions and file changes into the 'Current Task Scratchpad' of /state/system-state.md
