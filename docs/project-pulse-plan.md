# Project Pulse dashboard implementation plan

## Summary

Build Mona's Project Pulse as a small static dashboard that lets contributors
scan active projects, owners, status, recent activity, priority or risk, and a
short project summary. Use the repository's plain-file approach: semantic HTML,
CSS, and JSON data, with no application framework or build system.

## Agents and responsibilities

- **Planner** defines phases, file ownership, dependencies, edge cases, and
  validation before implementation.
- **Designer** owns visual and accessibility decisions: information hierarchy,
  card layout, status and priority treatment, typography, spacing, responsive
  behavior, and keyboard/screen-reader-friendly presentation. The Designer
  should provide guidance rather than edit files assigned to the Coder.
- **Coder** implements the assigned HTML, CSS, JSON, and launch configuration,
  follows this plan, and validates the integrated dashboard. Keep file scopes
  explicit to avoid conflicting edits.
- **Orchestrator** coordinates the agents, integrates the work, and confirms
  validation; it does not implement the dashboard directly.

## Ordered implementation steps and file assignments

1. **Agree on the design and data contract.** Designer recommends the content
   hierarchy and accessible visual treatment. Planner and Orchestrator confirm
   the required fields and status/priority presentation from the project brief.
   This phase does not modify the deliverable files.
2. **Create the data and page structure.** Coder owns
   `app/project-data.json` and `app/index.html`.
   - Put a top-level `projects` array in the JSON. Each project has `name`,
     `owner`, `status`, `recentActivity`, and `priority`; use realistic,
     contributor-friendly sample values and summaries.
   - Create semantic HTML titled **Project Pulse**, reference `styles.css` and
     `project-data.json`, and render a visible `project-card` for each project.
     Display all required project fields, including status, recent activity,
     and priority.
3. **Style the dashboard.** Coder owns `app/styles.css`, using Designer's
   direction. Include `.dashboard` and `.project-card` selectors, clear status
   and priority distinctions, readable spacing, rounded cards and shadows, and
   responsive layout. Preserve readable contrast and a sensible narrow-screen
   layout.
4. **Make it runnable from VS Code.** Coder owns `.vscode/launch.json`. Add the
   exact launch configuration name **Run Project Pulse Dashboard**. Use strict
   JSON without comments, serve from `${workspaceFolder}/app` with
   `python3 -m http.server 5500`, and configure `serverReadyAction` to open
   `http://localhost:%s/index.html`. The target must be `index.html`, not the
   app directory listing.
5. **Integrate and verify.** Orchestrator checks the four assigned files
   together, runs the validations below, and reports any remaining limitation.

## Dependencies and parallel work

- The brief and JSON field contract are prerequisites for implementation.
  Designer's visual guidance should be agreed before final styling, but need
  not block initial markup or sample data.
- `app/index.html` depends on the data shape in `app/project-data.json` and the
  stylesheet path in `app/styles.css`; agree on those names and field names
  before wiring the page. The data file must exist at the referenced URL.
- Work on `app/project-data.json` and the initial semantic structure in
  `app/index.html` can proceed in parallel after the field contract is fixed;
  they have separate file ownership. Integrate and test them together because
  rendering depends on their agreement.
- Designer's visual/accessibility specification can proceed in parallel with
  the data and markup work because it does not edit those files. Styling
  implementation follows that guidance and the HTML class hooks.
- `.vscode/launch.json` can be prepared in parallel with app work because it
  has a separate file scope and a fixed launch contract. End-to-end launch
  testing must be sequential after all app files are present.
- Do not assign multiple agents the same file in parallel. If Designer is asked
  to edit CSS rather than provide direction, finish that assignment before
  Coder changes the same file.

## Edge cases and decisions

- Keep every project field present and meaningful; avoid blank owners,
  activities, statuses, or priorities. Handle an empty `projects` array with a
  clear empty-state message rather than a broken or blank dashboard.
- Treat project values as text, not trusted HTML. If rendering data with
  JavaScript, insert text safely and handle a failed JSON fetch with a visible,
  understandable error state.
- Use consistent status and priority labels, and do not rely on color alone to
  communicate either. Long project names, activity summaries, and owner names
  should wrap without overflowing cards.
- Serve the app over HTTP for the JSON fetch; opening `index.html` directly
  with a `file://` URL may block data loading in browsers. Port 5500 may already
  be occupied, so report the conflict and stop any prior preview before
  restarting. The launch URL must point to `index.html` so the browser does not
  show a directory listing.
- Keep scope to the static dashboard and its VS Code launch configuration.
  Authentication, persistence, a backend, external APIs, and a frontend
  framework are not required.

## Dependencies

No runtime or package dependencies are required. Use browser-native HTML, CSS,
and JavaScript if needed to load and render `app/project-data.json`. The launch
configuration requires Python 3 for `python3 -m http.server 5500`; verify that
it is available in the Codespace.

## Validation expectations

- Confirm all four deliverables exist and inspect that the page references the
  stylesheet and JSON data using correct relative paths.
- Parse `app/project-data.json` and `.vscode/launch.json` with
  `python3 -m json.tool`. Check that JSON contains the required top-level array
  and that each project supplies `name`, `owner`, `status`, `recentActivity`,
  and `priority`.
- Verify the HTML has the exact title **Project Pulse**, semantic structure,
  project-card markup, and visible values for each required field. Check that
  the stylesheet includes `.dashboard`, `.project-card`, `border-radius`, and
  `box-shadow`, and inspect the responsive and focus/contrast behavior.
- Start **Run Project Pulse Dashboard** in VS Code. Confirm it serves from
  `app/`, opens `http://localhost:<port>/index.html`, renders cards rather
  than a directory listing, and loads JSON successfully. Check browser console
  and network errors, narrow viewport behavior, and the empty/error states.
- The repository's Step 3 workflow additionally checks required files, key
  phrases, and JSON syntax. Run the relevant local checks available in the
  repository and treat the workflow checks as a minimum, not a substitute for
  opening the dashboard.

## Open questions

- The brief does not prescribe project names, status/priority vocabularies, or
  exact summaries. Use a small, representative sample and consistent labels
  unless Mona supplies team data.
- Confirm that Python 3 is present in the target Codespace; if not, agree on an
  available static-server command before changing the required launch behavior.
