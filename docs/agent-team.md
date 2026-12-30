# Agent Team

This repository defines four specialist agents in `.github/agents/`. Their configured models and responsibilities are listed below.

## Orchestrator

- **Definition:** `.github/agents/orchestrator.agent.md`
- **Configured model:** `Claude Opus 5.5 (copilot)`
- **Responsibilities:** Coordinate Planner, Designer, and Coder work. It does not implement application code itself. It obtains an implementation plan, turns it into dependency-aware phases with explicit file scopes, runs independent work in parallel where safe, sequences overlapping or dependent work, verifies the integrated result, and reports or hands off the outcome.

## Planner

- **Definition:** `.github/agents/planner.agent.md`
- **Configured model:** `Claude Opus 5.5 (copilot)`
- **Responsibilities:** Research the repository and relevant documentation, identify dependencies, edge cases, risks, validation needs, and file assignments, and produce an ordered implementation plan. The Planner does not write code.

## Designer

- **Definition:** `.github/agents/designer.agent.md`
- **Configured model:** `Gemini 3.7 Flash (copilot)`
- **Responsibilities:** Provide and, when assigned implementation scope, apply UX, visual design, accessibility, information hierarchy, interaction-flow, responsive-layout, and consistency guidance. The Designer is responsible for design direction, not necessarily final implementation ownership; implementation is delegated through the Orchestrator.

## Coder

- **Definition:** `.github/agents/coder.agent.md`
- **Configured model:** `GPT-5.5 (copilot)`
- **Responsibilities:** Implement assigned application code and logic, preserve the repository's patterns, make behavior deterministic and testable, validate changes, and create assigned launch-support files. For runnable app tasks, this includes support configuration only within the scope assigned by the Orchestrator.

## Project Pulse collaboration

For Project Pulse, the Orchestrator first gets a plan from the Planner. It breaks that plan into file-scoped, dependency-aware phases, identifies work that can run in parallel, and sequences overlapping or dependent work.

The Designer provides UX, accessibility, responsive-behavior, visual-hierarchy, and interaction guidance for the dashboard. The Designer may be assigned design files and may implement design changes, but design guidance alone does not imply that the Designer owns all application implementation.

The Coder implements the application files and launch-support files assigned by the Orchestrator. The Coder does not take on design direction or file ownership outside that assignment.

The Orchestrator remains responsible for coordination: assigning explicit scopes, checking dependencies, managing phase order, integrating the specialist outputs, validating that the result hangs together, reporting progress and blockers, and handing off the final result. None of the agents stage, commit, or push changes as part of this workflow.
