# Project Pulse Dashboard Implementation Plan

## Summary

Build a lightweight static Project Pulse dashboard for contributors. It should show active projects, owners, statuses, recent activity, priorities or risk, and contributor-friendly summaries in a polished responsive card layout.

The implementation uses plain HTML, CSS, JSON, and browser-native JavaScript. No framework, package manager, remote API, or external asset dependency is required.

## Implementation phases

### 1. Confirm requirements and ownership

**Owner:** Planner and Orchestrator

- Use `.github/project-pulse-brief.md` as the product requirements source.
- Use `.github/agents/designer.agent.md` and `.github/agents/coder.agent.md` to establish specialist responsibilities.
- Keep the implementation within:
  - `app/index.html`
  - `app/styles.css`
  - `app/project-data.json`
  - `.vscode/launch.json`

### 2. Define visual and accessibility direction

**Owner:** Designer

The Designer defines the visual specification that the Coder implements:

- A clear page heading containing the exact title **Project Pulse**.
- A readable summary/header area and responsive project-card grid.
- Visual hierarchy for project name, owner, status, recent activity, priority, and risk.
- Deterministic `.dashboard` and `.project-card` CSS hooks.
- Status and priority badges that use text as well as color.
- Sufficient contrast, visible focus states, semantic headings, labels, and accessible text.
- Responsive behavior without horizontal scrolling on narrow screens.
- Rounded cards, shadows, spacing, typography, and restrained decoration.

The Designer does not directly modify implementation files unless the Orchestrator explicitly assigns that scope.

### 3. Define representative project data

**Owner:** Coder, informed by Designer

**File assignment:** `app/project-data.json`

- Create strict JSON with a top-level `projects` array.
- Include multiple representative projects.
- Every project must include `name`, `owner`, `status`, `recentActivity`, and `priority`.
- Use realistic, deterministic values and consistent status/priority vocabulary.
- Add an optional `summary` field if needed to satisfy the brief’s contributor-friendly summary requirement without replacing required fields.

### 4. Implement dashboard structure and rendering

**Owner:** Coder, supported by Designer

**File assignment:** `app/index.html`

- Create a semantic HTML document with visible **Project Pulse** text.
- Link `styles.css` and reference `project-data.json`.
- Render visible cards using the `project-card` class.
- Display every required project field.
- Use browser-native JavaScript, inline if necessary, to fetch and render the JSON.
- Include loading, empty, malformed-data, and fetch-error states.
- Preserve useful semantic content where practical if JavaScript fails.

### 5. Implement the visual system

**Owner:** Coder, following Designer direction

**File assignment:** `app/styles.css`

- Add `.dashboard` and `.project-card` selectors.
- Implement responsive layout, readable spacing, typography, contrast, borders, radii, and `box-shadow`.
- Provide accessible visual treatments for statuses and priorities, including neutral fallback styling.
- Add responsive rules for mobile and desktop widths.
- Include hover and keyboard-focus behavior without hiding essential information.
- Avoid external fonts, icons, images, and CSS frameworks.

### 6. Add VS Code preview configuration

**Owner:** Coder, reviewed by Orchestrator

**File assignment:** `.vscode/launch.json`

- Create strict JSON with no comments or trailing commas.
- Add the exact configuration name **Run Project Pulse Dashboard**.
- Run `python3 -m http.server 5500`.
- Set `cwd` to `${workspaceFolder}/app`.
- Configure `serverReadyAction` to open `http://localhost:%s/index.html`.
- Ensure the launch flow opens the application entry point rather than the `app/` directory listing.

### 7. Integrate and review

**Owner:** Orchestrator

- Compare the integrated result with this plan and the project brief.
- Confirm Designer decisions are reflected in markup and CSS.
- Confirm the Coder stayed within the assigned file scope.
- Verify that the HTML rendering logic matches the JSON schema.
- Resolve shared markup, CSS, and data assumptions before validation.

## File assignments

| File | Primary owner | Supporting owner | Responsibility |
|---|---|---|---|
| `docs/project-pulse-plan.md` | Planner | Orchestrator | Requirements, phases, ownership, dependencies, risks, and validation plan |
| `app/index.html` | Coder | Designer | Semantic dashboard structure, data loading, card rendering, and loading/error states |
| `app/styles.css` | Coder | Designer | Responsive visual system, dashboard/card styling, badges, spacing, and accessibility states |
| `app/project-data.json` | Coder | Designer | Deterministic project records using the required schema |
| `.vscode/launch.json` | Coder | Orchestrator | Python static server launch, `app/` working directory, and `index.html` browser target |

## Dependencies

1. The project brief and agent definitions must be reviewed before implementation.
2. Designer decisions must be available before final HTML/CSS implementation.
3. `app/project-data.json` must establish the schema before `app/index.html` rendering is finalized.
4. `app/index.html` depends on the JSON field names and must reference `styles.css` and `project-data.json`.
5. `app/styles.css` depends on the HTML class and semantic structure.
6. `.vscode/launch.json` depends on the final app location and entry point being `app/index.html`.
7. Browser validation occurs after all four implementation files exist.

## Parallel work decisions

### Work that can run in parallel

- The Planner can document the plan while the Orchestrator reviews the brief and validation files.
- The Designer can define visual and accessibility requirements while the Coder prepares representative JSON data.
- After class names and the data schema are agreed, the Coder can draft `app/styles.css` and `app/project-data.json` in parallel.

### Work that must remain sequential

- Final `app/index.html` rendering follows agreement on the JSON schema.
- CSS integration follows agreement on the HTML class structure.
- `.vscode/launch.json` is finalized after the app entry point and server requirements are confirmed.
- Integrated validation follows completion of all implementation files.
- Fixes that cross markup, CSS, and data assumptions are handled sequentially by the Coder after Orchestrator review.

The Coder owns the final implementation to prevent conflicting edits. The Orchestrator performs the integration review.

## Risks and edge cases

- Missing or malformed JSON must produce a readable error instead of an empty or broken dashboard.
- An empty `projects` array must show an explicit empty state.
- Missing individual fields should use safe fallback text rather than failing the entire page.
- Unexpected status or priority values need neutral fallback styling.
- Direct `file://` access may block `fetch()`; validation must use the configured HTTP server.
- Port `5500` may be occupied; document that conflict if it occurs during validation.
- The launch configuration must open `/index.html`, not only the server root.
- Strict JSON validation must reject comments and trailing commas in `.vscode/launch.json`.
- Responsive layout must avoid clipped text and horizontal scrolling.
- Color must not be the only indication of status or priority.

## Validation expectations

### Static validation

Confirm that:

- All required files exist.
- `app/project-data.json` parses as JSON.
- `.vscode/launch.json` parses as strict JSON.
- `app/index.html` contains `Project Pulse`, references `styles.css` and `project-data.json`, and renders `project-card` elements with status, recent activity, and priority.
- `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, and `box-shadow`.
- Every project contains `name`, `owner`, `status`, `recentActivity`, and `priority`.
- `.vscode/launch.json` contains `Run Project Pulse Dashboard`, `python3 -m http.server 5500`, `${workspaceFolder}/app`, `index.html`, `http://localhost:%s/index.html`, and `serverReadyAction`.

Run the repository’s existing validation:

```bash
bash scripts/validate-exercise.sh
```

### Manual browser validation

1. Start **Run Project Pulse Dashboard** from VS Code Run and Debug.
2. Confirm the browser opens `index.html`, not a directory listing.
3. Confirm the Project Pulse heading and project cards are visible.
4. Confirm each card shows project name, owner, status, recent activity, priority, and any summary.
5. Check desktop and narrow viewport widths for readable, non-scrolling layout.
6. Verify loading, empty, and JSON-error behavior.
7. Stop the preview server after validation.
