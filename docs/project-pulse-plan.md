# Mona's Project Pulse Dashboard Implementation Plan

## Summary

Build a small static, contributor-friendly dashboard in `app/` that presents active projects, ownership, health, recent activity, priority/risk, progress, and upcoming milestones. The implementation will be split across four files, with `.vscode/launch.json` providing a direct dashboard launch:

- `app/index.html`: semantic dashboard structure and project-rendering markup.
- `app/styles.css`: polished visual system and responsive desktop/mobile layout.
- `app/project-data.json`: strict top-level `projects` array and project records.
- `.vscode/launch.json`: launch named **Run Project Pulse Dashboard** that serves `app/` and opens `index.html`.

This plan does not modify or implement GitHub Actions workflow files.

## Ordered implementation steps

### 1. Planning

The Orchestrator translates the brief and repository constraints into an implementation sequence.

- Confirm the dashboard is a static app with no framework or build step.
- Finalize the project-card information hierarchy and data contract.
- Keep required project fields: `name`, `owner`, `status`, `recentActivity`, and `priority`.
- Treat progress and milestone information as optional data extensions that can be added to project records, with safe UI fallbacks when absent.
- Record file ownership before implementation to prevent overlapping edits.
- Resolve launch behavior: serve the `app/` directory, use the project folder as the launch working directory, and open `http://localhost:<port>/index.html`.

**Responsibilities:** Planner defines scope and dependencies; Orchestrator approves sequencing.

### 2. Design

The Designer defines the dashboard experience and CSS contract.

- Establish a clear header, summary/health area, project-card grid, status badges, owner treatment, activity text, priority/risk treatment, progress indicators, and upcoming milestone details.
- Use deterministic hooks including `.dashboard` and `.project-card`.
- Plan responsive behavior for wide desktop screens and narrow phones.
- Define accessible contrast, visible focus states, semantic headings, badges that do not depend on color alone, and readable spacing.
- Specify reduced-motion behavior and fallback states for missing or malformed optional fields.
- Provide rounded corners and shadows as clear visual affordances, consistent with the brief.

**Deliverable responsibility:** Designer owns the design guidance and `app/styles.css`.

### 3. Development

The Coder implements the static files in a defined sequence.

1. Create `app/project-data.json` with a top-level `projects` array.
   - Include every required field for each project.
   - Add optional `progress` and `milestones` fields only if they are needed to present explicit progress and upcoming milestones.
   - Use consistent status and priority values so badges and health indicators are deterministic.
2. Create `app/index.html` with semantic page structure and a dashboard root.
   - Include the Project Pulse title, health summary, project card container, and script or fetch logic to load and render project data.
   - Use `.dashboard` and `.project-card` hooks.
   - Display owner, status, recent activity, priority, progress, and upcoming milestone information for each project.
   - Render text fallbacks rather than leaving blank or broken cards.
3. Create `app/styles.css` from the Designer's layout guidance.
   - Style desktop card grids and mobile stacking.
   - Style status/priority badges, health indicators, progress bars, ownership, activity, and milestones.
   - Add keyboard focus states, sufficient contrast, and responsive breakpoints.
4. Create `.vscode/launch.json`.
   - Use strict JSON with no comments.
   - Name the configuration **Run Project Pulse Dashboard**.
   - Set `cwd` to `${workspaceFolder}/app`.
   - Serve the app directory and open `index.html`, not a directory listing.

**Deliverable responsibilities:** Coder owns application markup, data, launch support, and integration; Designer owns styling decisions implemented in `app/styles.css`.

### 4. Testing

Validate the implementation at file, browser, and interaction levels.

- Parse `app/project-data.json` and `.vscode/launch.json` as JSON.
- Check that every project has the five required fields.
- Verify that project cards render from data rather than containing hard-coded project records.
- Verify desktop and mobile rendering, including card reflow and no horizontal overflow.
- Exercise status, priority, progress, recent activity, owner, and milestone presentation.
- Check keyboard navigation and visible focus indicators.
- Confirm launch behavior opens `index.html` from the `app/` directory.

### 5. Validation

Complete a final integration pass and report readiness.

- Confirm the dashboard is visually recognizable as Project Pulse on first load.
- Confirm required content is visible: project health, progress, ownership, recent activity, upcoming milestones, and priority/risk.
- Confirm responsive desktop and mobile layouts.
- Run repository validation relevant to the changed files without modifying GitHub Actions workflow files.
- Record validation results, remaining risks, and an explicit handoff.

## File assignments

| File | Primary owner | Assignment |
|---|---|---|
| `app/index.html` | Coder | Dashboard structure, data loading, card rendering, semantic and accessible markup |
| `app/styles.css` | Designer | Visual design and responsive CSS; Coder may integrate only with scoped approval |
| `app/project-data.json` | Coder | Top-level `projects` array and project records |
| `.vscode/launch.json` | Coder | Launch configuration for a static server rooted at `app/` |
| `docs/implementation-plan.md` | Planner | Implementation phases and orchestration guidance |

No specialist should edit another specialist's file in the same phase. The Orchestrator should approve shared `app/index.html` markup and CSS hooks before implementation, then review integrated output.

## Responsibilities

- **Orchestrator:** Coordinates sequencing, delegates explicit file scopes, resolves blockers, and performs the final integration check.
- **Planner:** Produces this plan, identifies dependencies and parallel work, and keeps uncertainty explicit.
- **Designer:** Owns information hierarchy, accessibility, visual design, `.dashboard`, `.project-card`, responsive behavior, status/priority styling, and validation recommendations.
- **Coder:** Implements `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`, then integrates the agreed styling without changing design scope unexpectedly.

## Dependencies and ordering

### Sequential work

1. Planning must finish before implementation so data fields and file ownership are clear.
2. The Designer's CSS contract must define `.dashboard`, `.project-card`, breakpoints, and card content expectations before Coder markup is finalized.
3. `app/project-data.json` must be available before browser-level rendering validation.
4. `app/index.html` must load the agreed data shape before responsive and integration testing can be meaningful.
5. Launch configuration is final after the app entry point is confirmed.
6. Testing and validation follow integration.

### Parallel work

- The Designer may prepare visual direction and CSS while the Coder prepares the JSON data contract.
- Once hooks and markup expectations are agreed, the Designer may implement `app/styles.css` concurrently with Coder work on `app/project-data.json` and `.vscode/launch.json`.
- `.vscode/launch.json` may proceed independently after the final entry point and working directory are confirmed.
- Review, JSON parsing, and desktop/mobile layout checks may run after integration.

No work should run concurrently on the same file.

## Edge cases

- Empty project list: show a clear empty-state message, not a blank dashboard.
- Missing optional progress or milestone data: show "Not provided" or omit the detail cleanly without breaking layout.
- Malformed JSON or fetch failure: show an informative error state and do not render misleading project values.
- Unknown status or priority: use a neutral badge and preserve the source text.
- Long project names, owner names, activity text, or milestone names: wrap safely and prevent overflow.
- Missing recent activity: show an explicit fallback rather than stale or fabricated activity.
- Long lists or many cards: use responsive reflow and avoid fixed-height card grids that clip content.
- Narrow screens: stack cards, keep badges and text readable, and retain touch/keyboard usability.
- High zoom or enlarged text: avoid fixed-height elements and ensure content reflows.
- Color is unavailable or limited: status and priority must be identifiable by text, not color alone.
- Reduced motion: disable or reduce decorative transitions.
- Launch port conflict or unavailable browser: report a clear launch/configuration risk without changing repository tooling outside scope.

## Validation expectations

- `app/project-data.json` parses as strict JSON and has a top-level `projects` array.
- Required project keys are present and values are readable: `name`, `owner`, `status`, `recentActivity`, and `priority`.
- Optional progress and milestone fields, if added, have consistent types and safe fallbacks.
- The HTML includes a `.dashboard` hook and project rendering includes `.project-card`.
- The dashboard is visible at launch, with `index.html` served from `app/`, rather than a server directory listing.
- `.vscode/launch.json` is strict JSON, names **Run Project Pulse Dashboard**, sets `cwd` to `${workspaceFolder}/app`, and opens `index.html`.
- CSS includes a polished card treatment with rounded corners and shadows.
- Desktop and mobile layouts reflow without clipping or horizontal overflow.
- Status, priority/risk, progress, owner, recent activity, and upcoming milestone content remain understandable with text alone.
- Empty, missing, unknown, and long-value cases do not break the page.
- GitHub Actions workflow files remain untouched.

## Open questions

- Should project progress be represented as a percentage, a completion label, or both? The plan recommends optional numeric progress with a text fallback.
- Are milestone data and dates available for all projects, or should "Upcoming milestone" be an optional field with a neutral fallback?
- Which status and priority values should be treated as canonical? The implementation should preserve unknown values but should agree on common active/at-risk/on-hold or low/medium/high labels before styling.
- Should cards be filtered or sorted? The brief does not require controls, so the initial implementation should be read-only unless the Orchestrator adds a requirement.
