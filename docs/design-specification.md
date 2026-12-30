# Project Pulse Dashboard Design Specification

## Purpose and scope

This document defines the visual and interaction contract for a small static contributor dashboard. It is design guidance for implementing `app/styles.css` and aligning `app/index.html`; it does **not** implement markup or code.

The primary experience is a first-view snapshot of project health: what needs attention, who owns it, how work is progressing, and what is coming next.

## Information hierarchy

Use the following hierarchy, from highest to lowest emphasis:

1. Page title and concise dashboard context.
2. Health summary cards showing counts or proportions by project health/status.
3. Project cards, grouped in a consistent reading order.
4. Per-card status, owner, and priority.
5. Progress and recent activity.
6. Upcoming milestone.

Recommended card reading order:

- Project name
- Status badge
- Priority badge
- Owner
- Progress
- Recent activity
- Upcoming milestone

Priority should be visually discrete rather than more prominent than health. Unknown values must remain readable and use the neutral treatment.

## Professional dashboard header

Use a top header with a clear title, optional short subtitle, and a compact context indicator.

- Title: **Project Pulse**
- Subtitle: a short sentence such as “Project health and delivery overview”
- Optional context: “Contributor view” or a short date label
- Keep the header flush with the dashboard content grid and visually lighter than the project-card surface

The header must not use a decorative hero or large illustration. It should feel operational and readable at a glance.

## Health summary cards

Place 3–4 summary cards in a horizontal grid above project cards. Examples:

- **Active projects**
- **At risk**
- **On hold**
- **Completed / delivered**

For a small static dataset, summary values may be derived by status. Label each count explicitly and include a neutral icon or short text label if it adds clarity. Do not rely on colored dots alone.

Card hierarchy:

- Large numeric value: `2rem`
- Short label: `0.875rem`, medium weight
- Optional supporting text: `0.75rem`

Health cards should use the same card radius and shadow as project cards, but with a flatter visual treatment. No card should imply interactivity unless it has a real control.

## Project cards

Each `.project-card` is a self-contained snapshot and should have this structure:

```text
[ Project name                         Status badge ]
[ Priority badge                       Owner          ]
[ Progress: 65% | bar                              ]
[ Recent activity                                  ]
[ Upcoming milestone                               ]
```

The exact markup is an implementation decision, but the visual priority should match this hierarchy. Cards must grow with content and must never clip long names or activity text.

### Ownership

Display owner as a labeled row:

- Label: **Owner**
- Value: the owner name
- Typography: `0.875rem`; name weight `600`
- Long names may wrap. Avoid truncation when space permits.

An avatar is optional. If used, it must be decorative or have accessible text; it must not be the only owner indication.

### Progress

Use a labeled progress bar with a visible percentage or completion text when numeric progress is available.

- Track: neutral surface
- Fill: primary blue
- Label: “Progress”
- Numeric value: right aligned
- At-risk or blocked projects should use status treatment, not alter the progress fill unexpectedly

Fallback: “Progress: Not provided.” If progress is unavailable, retain the row for layout consistency or render a compact text-only fallback.

### Recent activity

Render `recentActivity` as plain, readable text with a label. Keep the row to 2–3 lines where possible, but allow wrapping. Never fabricate missing activity.

Fallback: “Recent activity: Not provided.”

### Upcoming milestones

Show a milestone name and date or due label when available.

- Label: **Next milestone**
- Date: compact, aligned right on wide cards
- Missing: “Upcoming milestone: Not provided”
- Long names and dates: wrap safely

If milestone data is absent, the implementation may omit the detail cleanly rather than reserving a large empty region.

## Status and priority badges

Status and priority are text badges, never color-only indicators.

Use canonical lowercase or title-case values consistently in data. Recommended status values:

- `Active`
- `At risk`
- `On hold`
- `Complete`

Recommended priority values:

- `Low`
- `Medium`
- `High`

Unknown values must use the neutral badge and display the source text. Do not infer or translate unknown values.

Badge rules:

- Border-radius: `999px`
- Padding: `0.25rem 0.625rem`
- Font size: `0.75rem`
- Font weight: `700`
- Line height: `1.2`
- Preserve at least `4.5:1` contrast for text

Suggested semantic treatments:

| Element | Text | Background | Border |
|---|---|---|---|
| Active | `#166534` | `#DCFCE7` | `#86EFAC` |
| At risk | `#92400E` | `#FEF3C7` | `#FCD34D` |
| On hold | `#374151` | `#F3F4F6` | `#D1D5DB` |
| Complete | `#1E40AF` | `#DBEAFE` | `#93C5FD` |
| Neutral | `#374151` | `#F3F4F6` | `#D1D5DB` |
| High priority | `#991B1B` | `#FEE2E2` | `#FCA5A5` |
| Medium priority | `#92400E` | `#FEF3C7` | `#FCD34D` |
| Low priority | `#374151` | `#E5E7EB` | `#D1D5DB` |

## Color palette

Use restrained neutral surfaces with blue as the primary interaction and progress color.

| Token | Value | Use |
|---|---|---|
| `--color-bg` | `#F4F7FB` | Page background |
| `--color-surface` | `#FFFFFF` | Cards and panels |
| `--color-text` | `#172033` | Primary text |
| `--color-text-muted` | `#5B6577` | Secondary text |
| `--color-border` | `#D9E1EC` | Dividers and borders |
| `--color-primary` | `#2563EB` | Progress and focus emphasis |
| `--color-primary-hover` | `#1D4ED8` | Interactive hover state |
| `--color-focus` | `#93C5FD` | Keyboard focus ring |
| `--color-error` | `#B91C1C` | Error states |
| `--color-error-bg` | `#FEF2F2` | Error-state surface |

Use white text only on sufficiently dark fills. Do not place pale status text on a light status background.

## Typography

Use a modern system font stack with no external font dependency:

```css
font-family: Inter, "Segoe UI", Arial, sans-serif;
```

Recommended type scale:

- Page title: `1.75rem`, weight `750`
- Section heading: `1.125rem`, weight `700`
- Card title: `1.125rem`, weight `700`
- Body: `0.9375rem`, line-height `1.5`
- Secondary: `0.875rem`, line-height `1.45`
- Badge/meta: `0.75rem`, line-height `1.2`

Set `-webkit-font-smoothing: antialiased` only if the implementation platform supports it.

## Card layout and spacing

Use a consistent spacing scale:

| Token | Value |
|---|---|
| `--space-1` | `0.25rem` |
| `--space-2` | `0.5rem` |
| `--space-3` | `0.75rem` |
| `--space-4` | `1rem` |
| `--space-5` | `1.25rem` |
| `--space-6` | `1.5rem` |
| `--space-8` | `2rem` |

Use these baseline dimensions:

- Dashboard page padding: `1.5rem`
- Dashboard maximum width: `1440px`
- Header-to-summary spacing: `1.5rem`
- Summary-to-project spacing: `2rem`
- Card inner padding: `1.25rem`
- Card grid gap: `1rem`
- Card radius: `12px`
- Card border: `1px solid --color-border`
- Card shadow: `0 6px 18px rgba(23, 32, 51, 0.08)`
- Header and summary cards may use `10px` radius
- Progress track height: `8px`

Cards should use `min-width: 0` to allow long content to wrap. Use `overflow-wrap: anywhere` for potentially unbroken names or activity text.

## Responsive behavior and breakpoints

The implementation should use container-width behavior and avoid fixed-height grids.

### Wide desktop

At `1200px` and above:

- Dashboard content: 1440px maximum, centered
- Health summary grid: 4 columns
- Project card grid: 3 columns
- Project card minimum width: approximately `300px`

### Standard desktop/tablet

At `768px–1199px`:

- Health summary grid: 2 columns
- Project card grid: 2 columns
- Page padding: `1.25rem`

### Mobile

Below `768px`:

- Page padding: `1rem`
- Health summary grid: 2 columns or a horizontal 2-column layout with compact text
- Project card grid: 1 column
- Header remains visible but wraps title/subtitle naturally
- Badges remain inline and wrap
- Progress, owner, activity, and milestone rows stack as needed
- Avoid horizontal overflow and fixed-width controls

Below `420px`:

- Health summary grid: 1 column
- Card inner padding: `1rem`
- Page padding: `0.75rem`

Breakpoints are recommendations: the implementation may adjust only to prevent overflow or clipping. The card grid is the primary responsive mechanism.

## CSS naming conventions

Use deterministic, semantic hooks and avoid coupling styles to generated text or data classes.

Required hooks:

- `.dashboard`: root dashboard wrapper
- `.project-card`: individual project card

Recommended additional hooks:

- `.dashboard-header`
- `.dashboard-context`
- `.health-summary`
- `.health-card`
- `.health-card-value`
- `.health-card-label`
- `.project-grid`
- `.project-card-header`
- `.project-card-title`
- `.project-owner`
- `.project-progress`
- `.progress-track`
- `.progress-fill`
- `.project-activity`
- `.project-milestone`
- `.badge`
- `.badge-status`
- `.badge-status-active`
- `.badge-status-at-risk`
- `.badge-status-on-hold`
- `.badge-status-complete`
- `.badge-status-neutral`
- `.badge-priority`
- `.badge-priority-high`
- `.badge-priority-medium`
- `.badge-priority-low`
- `.badge-priority-neutral`
- `.empty-state`
- `.error-state`

Keep root and component selectors scoped. For example, use `.project-card .badge`, not global badge styles that alter unrelated elements. Modifier classes should not depend on the source's exact casing; implementation may normalize canonical values.

## Accessibility

The implementation should meet the following non-negotiable expectations:

- Use semantic page structure: a top-level heading for Project Pulse, section headings, and article or list semantics for project cards.
- Do not use color as the only status or health cue.
- Ensure normal text contrast of at least `4.5:1`; large text requires at least `3:1`.
- Make keyboard focus visible. Any interactive control should use a `2px` solid outline or equivalent focus ring with `2px` offset.
- Do not include inaccessible placeholder controls or clickable cards. Cards are read-only unless a real URL or action is defined.
- Progress bars should have a text label and percentage/unknown fallback. Decorative progress styling must not replace accessible text.
- Keep badge text concise and readable.
- Preserve reading and tab order; do not use CSS grid or absolute positioning to reorder content out of meaningful document order.
- Use `prefers-reduced-motion` to disable or shorten transitions and animations.
- Avoid fixed-height text containers and ensure content reflows at `200%` zoom.
- Use `:focus-visible` where supported, with a visible fallback for required browser support.

## Empty, error, and fallback states

The dashboard should remain understandable when data is incomplete:

- **Empty project list:** show a centered `.empty-state` with “No projects to show.”
- **Malformed JSON or fetch failure:** show `.error-state` with “Project data could not be loaded. Please check the project data source.”
- **Missing owner:** “Owner: Not provided”
- **Missing recent activity:** “Recent activity: Not provided”
- **Missing progress:** “Progress: Not provided”
- **Missing milestone:** “Upcoming milestone: Not provided”
- **Unknown status or priority:** use `.badge-status-neutral` or `.badge-priority-neutral` and preserve the source text
- **Long values:** wrap and never create horizontal overflow

Do not show fabricated values or silently replace malformed data with an assumed status.

## Interaction and motion

The initial dashboard is read-only, so avoid control-style affordances that have no behavior. Use hover elevation only on a genuinely interactive element. If cards become links later, define an explicit target and keyboard behavior in the implementation phase.

Recommended interaction treatment:

- No card click action in the static baseline
- Optional subtle border or shadow change on keyboard-focusable actions
- Transition duration: `120ms–180ms`
- Easing: `ease-out`
- Disable all decorative transitions under `prefers-reduced-motion`

## Implementation handoff

The following items are design recommendations and must be implemented by the Coder/Designer phase only after markup is agreed:

- Add `.dashboard` to the root dashboard container.
- Render project records through `.project-card`.
- Add semantic fallback text for missing optional fields.
- Implement the CSS custom properties and responsive breakpoints.
- Implement deterministic status and priority modifier classes.
- Add visible keyboard focus, reduced-motion support, and accessible progress text.
- Validate desktop and mobile rendering, high zoom, missing data, and unknown values.

This specification does not authorize changes to `app/index.html`, `app/project-data.json`, `.vscode/launch.json`, workflows, or any file besides this design document.
