# Project Pulse agent team

Mona's Project Pulse dashboard is built by a small team of custom agents defined in `.github/agents/`. The Orchestrator coordinates the team, the Planner plans, the Designer designs, and the Coder implements. No agent works outside its assigned files.

## The team

| Agent | Model | Definition file | Responsibility |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | `.github/agents/orchestrator.agent.md` | Coordinates the Planner, Designer, and Coder. Breaks the request into phases, assigns explicit file scopes, runs parallel work only when scopes do not overlap, verifies the integrated result, and reports the outcome. |
| Planner | Claude Opus 5.5 (copilot) | `.github/agents/planner.agent.md` | Creates implementation plans by researching the repository, documentation, and edge cases. Returns ordered steps, file assignments, dependencies, parallel work decisions, and validation expectations. Creates plans only, never writes code. |
| Designer | Gemini 3.7 Flash (copilot) | `.github/agents/designer.agent.md` | Owns UI/UX, accessibility, information hierarchy, interaction flow, and visual design. For Project Pulse, creates a polished dashboard with visible project cards, status badges, clear priority treatment, readable spacing, and responsive layout, using deterministic CSS hooks such as `.dashboard` and `.project-card`. |
| Coder | GPT-5.5 (copilot) | `.github/agents/coder.agent.md` | Implements code within the assigned file scope, with clear structure, explicit errors, and testable behavior. For Project Pulse, builds `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json`, then validates the result before reporting completion. |

## How the team works together

1. The Orchestrator asks the Planner for a plan first, before any code is written. The plan lives in `docs/project-pulse-plan.md` and names every file, dependency, and validation check.
2. The Orchestrator parses the plan into phases and delegates design decisions to the Designer and implementation to the Coder, each with an explicit file scope.
3. The Designer and Coder work in parallel only when their file scopes do not overlap. The Coder waits for the data contract in `app/project-data.json` before rendering cards in `app/index.html`.
4. The Orchestrator verifies the integrated dashboard, runs validation, and writes the handoff in `docs/final-handoff.md`.
5. No agent stages, commits, or pushes changes. The learner controls all git operations.
