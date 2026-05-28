# Multi-Agent HITL Engineering Framework

A strictly bounded, deterministic multi-agent software development pipeline. This framework abandons autonomous, chaotic AI orchestration in favor of a Shared State Protocol and strict Human-in-the-Loop (HITL) gatekeeping.

## System Architecture

The workflow operates using 5 distinct agent personas, each with rigidly defined operational boundaries to prevent logic overlapping and cyclical Git conflicts:

1. **Product Manager:** Owns the scope, MVP definitions, and the Product Requirement Document (PRD).
2. **System Architect:** Owns the Architecture Decision Record (ADR), database schemas, and API contracts.
3. **UI/UX Engineer:** Owns the DOM structure, visual states, and Vanilla CSS Modules (Presentational components).
4. **App Builder:** Owns the backend execution, routing, database migrations, and frontend data wiring (Container components).
5. **QA Automation Engineer:** Owns shift-left validation, testability checks, and E2E automation scripts.

## Directory Structure

- `/agents/`: Contains the immutable markdown profiles and system constraints for each agent. These define the rules of engagement.
- `/state/`: The central nervous system of the project.
  - `system-state.md`: The Hub. A lightweight ledger for active routing, blockers, and scratchpad notes.
  - `/artifacts/`: The Spokes. Contains large, finalized context documents (`current-prd.md` and `current-adr.md`).
  - `/archive/`: The storage location for closed sprint logs to prevent LLM context exhaustion.

## Getting Started (Sprint 1)

This repository is designed to be used as a template. To begin a new implementation sprint:

1. **Initialize:** Click "Use this template" on GitHub to generate a fresh repository.
2. **Clear the Ledger:** Ensure `/state/system-state.md` is cleared of any previous scratchpad notes.
3. **Phase 1 (Definition):** Direct your LLM to assume the role of the Product Manager using `/agents/product-manager.md`. Provide your high-level feature request and instruct the PM to generate the `current-prd.md`.
4. **HITL Approval:** Review the PRD. Once approved, update `system-state.md` and pass the baton to the System Architect.

## Core Rules

- **No Autonomous Handoffs:** Agents must halt and wait for human approval before proceeding to the next phase of the sprint protocol.
- **Strict Adherence to Constraints:** Any deviation from `/agents/project-constraints.md` or `/agents/security-standards.md` will result in an immediate pipeline failure.
- **Scope Boxing:** Sprints are defined by scope, not time. Do not inject mid-sprint scope changes.
