# Project Pulse implementation plan

## Goal

Build Mona's Project Pulse dashboard, a small static app that helps contributors quickly understand which projects are active, who owns each project, each project's current status, recent activity, and priority or risk level. The dashboard is a polished card-based frontend that loads its data from `app/project-data.json` and runs from the **Run Project Pulse Dashboard** launch configuration.

## Implementation phases

### Phase 1: Plan

- Orchestrator asks the Planner to create this plan.
- Output: `docs/project-pulse-plan.md`.
- No code is written in this phase.

### Phase 2: Design

- Orchestrator delegates visual and accessibility decisions to the Designer.
- Output: design direction recorded in the plan and applied in `app/styles.css`.
- The Designer defines the card layout, status badges, priority treatment, spacing, and responsive behavior.

### Phase 3: Build

- Orchestrator delegates implementation to the Coder.
- Output: `app/index.html`, `app/styles.css`, `app/project-data.json`, `.vscode/launch.json`.
- The Coder builds the dashboard, creates the VS Code launch configuration, and validates the result.

### Phase 4: Validate and hand off

- Orchestrator reviews the app files and the launch configuration, runs validation, and writes `docs/final-handoff.md`.
- Output: validation results and the handoff summary.

## File assignments

| File | Owner | Purpose |
| --- | --- | --- |
| `app/index.html` | Coder | Semantic HTML page titled "Project Pulse". Links `styles.css`, loads `project-data.json`, and renders one `.project-card` per project showing status, recentActivity, and priority. |
| `app/styles.css` | Designer, implemented by Coder | Polished card styling: `.dashboard` layout, `.project-card` cards with `border-radius` and `box-shadow`, status badges, and a responsive layout. |
| `app/project-data.json` | Coder | Project data with a top-level `projects` array. Each project has `name`, `owner`, `status`, `recentActivity`, and `priority`. |
| `.vscode/launch.json` | Coder | Strict JSON, no comments. One configuration named "Run Project Pulse Dashboard" that serves the `app/` directory with `python3 -m http.server 5500` and opens `http://localhost:%s/index.html`. |

## Designer responsibilities

- Define the dashboard's visual structure and user experience: project health, progress, ownership, activity, and upcoming milestones must be readable at a glance.
- Specify the card layout, status badges, priority treatment, spacing, typography, and responsive breakpoints.
- Keep the design accessible: semantic markup, readable contrast, and a layout that works on narrow viewports.

## Coder responsibilities

- Implement `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json` exactly as assigned.
- Keep the data contract strict: one top-level `projects` array, every project with `name`, `owner`, `status`, `recentActivity`, and `priority`.
- Use strict JSON with no comments in `.vscode/launch.json`, set `cwd` to `${workspaceFolder}/app`, and open `index.html`, not a directory listing.
- Validate before reporting completion: JSON parses, required strings are present, and the dashboard serves and loads without errors.

## Dependencies

- `app/project-data.json` must exist before `app/index.html` can render cards, because the page loads its data from that file.
- The CSS hooks `.dashboard` and `.project-card` must be defined in `app/styles.css` before the HTML classes they style are meaningful.
- `.vscode/launch.json` depends on the app files existing in `app/`, because it serves that directory.
- `docs/final-handoff.md` depends on all app files and the launch configuration being complete and validated.

## Parallel work decisions

- The Designer can define the visual system while the Coder drafts `app/project-data.json`, because the data contract and the styling do not share a file scope. This is parallel work.
- The Coder cannot render cards in `app/index.html` until the data contract is settled, so HTML rendering runs sequentially after the JSON shape is fixed.
- The launch configuration is written sequentially after the app files exist, so its `cwd` and server command point at real files.
- Validation runs sequentially last, after every file is in place.

## Validation expectations

- `app/index.html` includes the exact title "Project Pulse", links `styles.css`, references `project-data.json`, and renders project cards with the `project-card` class showing `status`, `recentActivity`, and `priority`.
- `app/styles.css` includes a `.dashboard` selector and a `.project-card` selector with `border-radius` and `box-shadow`, plus a responsive layout.
- `app/project-data.json` parses as JSON, has a top-level `projects` key, and every project includes `name`, `owner`, `status`, `recentActivity`, and `priority`.
- `.vscode/launch.json` exists, is strict JSON, includes "Run Project Pulse Dashboard", serves from `app/`, and opens `http://localhost:%s/index.html`.
- The dashboard loads without errors from the launch configuration, the layout is readable at different viewport sizes, and project health and progress information is visible.

## Edge cases

- A project with a missing field must not break rendering; every project in the data carries all five required fields.
- An empty `projects` array must render an empty state message instead of a blank page.
- A failed `fetch` of `project-data.json` must show an error message in the dashboard instead of failing silently.

## Open questions

- None. The brief, the agent definitions, and the step files fully specify the dashboard, the data contract, and the launch configuration.
