# Mona's Project Pulse Dashboard Implementation Plan

## Summary

Build a polished, responsive static dashboard in `app/` that presents project health, status, and priority information from deterministic data. The implementation will add a structured HTML shell, a dedicated stylesheet, project data in JSON, and a VS Code launch configuration that opens the dashboard directly.

## Specialist responsibilities

### Designer

- Own `app/styles.css`.
- Create a polished dashboard visual system with visible project cards, status badges, priority treatment, readable spacing, shadows, rounded corners, and responsive behavior.
- Ensure accessibility through readable contrast, clear focus states, semantic-friendly visual hierarchy, and layout that works at narrow widths.
- Define deterministic CSS hooks including `.dashboard` and `.project-card`.
- Keep styling changes within `app/styles.css` unless the Orchestrator explicitly assigns an HTML hook change.

### Coder

- Own `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`.
- Build the semantic dashboard structure and load/render project data deterministically.
- Keep JavaScript behavior, if needed, in `app/index.html` unless later file assignments explicitly expand the scope.
- Create `.vscode/launch.json` with strict JSON, `cwd` set to `${workspaceFolder}/app`, and a configuration that opens `index.html` for direct preview.
- Implement explicit, testable empty/error states and keep the dashboard functional without external build tools.

## Ordered implementation steps

1. **Confirm dashboard structure and data shape.**
   - Coder reviews the repository and existing conventions.
   - Coder and Planner agree on a small project record shape for `app/project-data.json`.
   - Proposed fields: `name`, `description`, `status`, `priority`, `owner`, `progress`, and `updated`.

2. **Create the project data.**
   - Coder creates `app/project-data.json` with representative projects covering the important states, such as active, at risk, completed, and paused.
   - The data should remain deterministic and contain no secrets or environment-specific values.

3. **Create the dashboard HTML.**
   - Coder creates `app/index.html`.
   - Add a semantic page shell, dashboard heading, summary region, project-card container, and clear empty/error/loading regions.
   - Include `.dashboard` and project-card markup that matches the data and Designer's CSS hooks.
   - Render the JSON data locally so opening the file in a browser does not require a package install or build step.

4. **Create the dashboard styles.**
   - Designer creates `app/styles.css`.
   - Style the dashboard, summary content, project cards, status badges, priority treatment, and responsive grid.
   - Ensure the first view is visually identifiable as Project Pulse rather than a generic page.
   - Reuse the browser's system font stack unless the repository later establishes a font convention.

5. **Create the launch configuration.**
   - Coder creates `.vscode/launch.json` as strict JSON.
   - Set the launch working directory to `${workspaceFolder}/app`.
   - Open `index.html` so learners see the dashboard directly instead of a directory listing.
   - Use a deterministic configuration name and URL.

6. **Integrate and validate the dashboard.**
   - Coder checks markup, data, JavaScript behavior, and launch configuration.
   - Designer checks visual hierarchy, breakpoints, contrast, and accessibility.
   - The Orchestrator verifies the final result hangs together across files and corrects only assigned file scopes.

## File assignments

| File | Primary owner | Responsibility |
| --- | --- | --- |
| `app/index.html` | Coder | Semantic dashboard structure, data loading/rendering, deterministic UI markup, loading/empty/error states |
| `app/styles.css` | Designer | Complete responsive visual design, `.dashboard`, `.project-card`, badges, typography, spacing, and accessibility |
| `app/project-data.json` | Coder | Project records and representative status/priority values |
| `.vscode/launch.json` | Coder | VS Code launch setup with `cwd` set to `${workspaceFolder}/app` and `index.html` opened directly |

## Dependencies

- The project data shape must be established before HTML rendering and data fixtures are finalized.
- `app/index.html` must include stable container and badge markup before `app/styles.css` can be fully validated.
- `app/styles.css` depends on the HTML hooks and card structure but does not depend on launch configuration.
- `.vscode/launch.json` depends on `app/index.html` existing and should reference the app directory, not the repository root.
- The integration pass depends on all implementation files being present.

## Parallel work decisions

**Run in parallel**

- Designer and Coder may work concurrently only after the project data fields and base HTML hook names are agreed.
- The Designer can build `app/styles.css` while the Coder works on `app/project-data.json` and `.vscode/launch.json`.
- Coder can implement `app/index.html` and project data in parallel as long as the JSON field contract is fixed.

**Run sequentially**

- Final HTML markup must exist before the Designer validates `.project-card`, `.dashboard`, and related layout styles against real structure.
- The launch configuration must be created after the HTML entry file is established.
- The final integration pass must follow implementation of all four files.
- Any HTML hook change required by the Designer must be handled through an explicitly assigned phase to avoid overlapping Coder/Designer edits.

## Edge cases and risks

- Empty project data should render a useful empty state rather than blank cards.
- Invalid or missing JSON fields should not break the whole dashboard; provide an explicit error state.
- Long project names and descriptions may overflow cards; test wrapping and truncation behavior.
- Status and priority values need consistent casing and a limited visual mapping.
- Very small and very wide viewports should preserve a usable card layout.
- Local browser restrictions may affect JSON loading from `file://`; if browser fetch behavior is unavailable, embed or load data through a permitted deterministic approach documented in the implementation.
- Launch configuration paths and URLs must use the workspace folder rather than machine-specific absolute paths.

## Validation expectations

- `app/index.html` has no HTML syntax issues and includes the `.dashboard` and `.project-card` hooks.
- `app/project-data.json` is valid JSON and supplies enough varied projects to exercise status, priority, and progress presentation.
- `app/styles.css` provides a polished first view and a responsive layout without horizontal overflow at common desktop and mobile widths.
- Status badges, priority labels, spacing, contrast, and card hierarchy are readable and consistent.
- Interactive or dynamic behavior, if included, has deterministic loading, empty, and error states.
- `.vscode/launch.json` is strict JSON, sets `cwd` to `${workspaceFolder}/app`, and opens `index.html` from the app directory.
- The dashboard can be launched and inspected through VS Code without additional package installation or build steps.
- The Orchestrator performs a final cross-file review and reports changed files, validation performed, and any remaining risk.
