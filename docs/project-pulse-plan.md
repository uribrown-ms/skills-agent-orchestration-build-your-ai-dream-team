# Project Pulse implementation plan

## Summary

Build Mona's lightweight, static Project Pulse dashboard so contributors can understand project ownership, status, recent activity, priority, and a short summary. Deliver a polished, accessible, responsive dashboard with visible project cards, plus a working Codespace preview.

The Planner researched the repository brief, agent definitions, exercise steps, and validation workflows. Use GitHub Copilot CLI in the Codespace to coordinate implementation. This document records the Planner's plan; application implementation and validation have not run yet.

Use native HTML, CSS, and browser JavaScript. No framework, package installation, backend, authentication, filtering, charts, editing, or production deployment is required. Preserve the existing exercise-startup task in `.vscode/tasks.json`.

## Responsibilities and file assignments

| Owner | Assigned files | Responsibility |
| --- | --- | --- |
| Planner | No implementation files | Research requirements, identify dependencies and risks, and produce the implementation plan. |
| Designer | `app/styles.css` | Implement visual hierarchy, accessible and responsive styling, project cards, status badges, priority treatment, spacing, and typography. |
| Coder | `app/index.html` | Implement semantic markup, data loading, project rendering, and explicit loading, error, and empty states. |
| Coder | `app/project-data.json` | Create the agreed data structure and approved project content. |
| Coder | `.vscode/launch.json` | Create and validate the runnable preview configuration. |
| Orchestrator | No application implementation files | Coordinate specialists, establish shared contracts and file ownership, manage dependencies, and verify integration. |

Designer may recommend HTML changes but must request them from Coder rather than edit `app/index.html`. Coder must not edit `app/styles.css` without explicit reassignment. The learner controls staging, committing, and pushing through Copilot CLI prompts.

## Ordered implementation steps

### 1. Agree on shared contracts

**Participants:** Orchestrator, Designer, and Coder. Read-only planning; no file changes.

Agree on:

- Exact page title and primary heading: **Project Pulse**.
- A `.dashboard` container and one `.project-card` per rendered project.
- Stable CSS hooks for the project grid, metadata, status badges, priority labels, and loading/error/empty states.
- Semantic heading hierarchy, readable field labels, responsive behavior, and long-text wrapping.
- Text labels for status and priority so color is not the only distinction.
- A top-level `projects` array with `name`, `owner`, `status`, `recentActivity`, and `priority` for each project.
- A representation for the brief's contributor-friendly summary; an additional `summary` string is proposed.
- Field types, status/priority vocabulary, sample content, and malformed-record handling.

Keep the small rendering script in `app/index.html` to avoid introducing an unassigned JavaScript file. Load JSON using a relative URL so it works through a Codespaces forwarded origin.

**Exit condition:** Designer and Coder share an explicit markup, data, and UI-state contract.

### 2. Implement data and rendering

**Owner:** Coder. **Files:** `app/project-data.json`, `app/index.html`.
**Dependencies:** Step 1 and approved content or permission to use clearly fictional examples.

For `app/project-data.json`, create strict JSON containing multiple projects with all agreed fields and types. Do not invent real project facts or owners. Preserve deterministic array order unless another ordering is approved.

For `app/index.html`:

- Use the exact title **Project Pulse**, document language, viewport metadata, semantic page structure, and a clear main heading.
- Reference `styles.css` and `project-data.json` with relative paths.
- Check HTTP success, parse JSON, and validate the agreed data structure.
- Render visible `.project-card` elements showing name, owner, status, recent activity, priority, and the agreed summary.
- Insert project values as text rather than interpreting them as HTML.
- Distinguish loading, empty, and error states, with appropriate accessible announcements.
- Avoid nonfunctional decorative controls.

**Exit condition:** Data renders correctly over HTTP before final styling.

### 3. Implement dashboard styling

**Owner:** Designer. **File:** `app/styles.css`.
**Dependency:** Step 1. May run in parallel with Step 2.

Include explicit `.dashboard` and `.project-card` selectors. Create visible cards, readable spacing, clear typography, status badges, priority labels, rounded corners using `border-radius`, and shadows using `box-shadow`.

Use sufficient contrast, responsive layout, long-content wrapping, and consistent loading/error/empty styling. Preserve logical reading order and essential information at increased zoom. Avoid unnecessary animation and external asset dependencies.

**Exit condition:** Styling follows the shared contract and is ready for integrated browser review. Designer reports decisions, tradeoffs, and validation recommendations.

### 4. Configure the runnable preview

**Owner:** Coder. **File:** `.vscode/launch.json`.
**Dependencies:** Step 1 for authoring; Steps 2-3 for complete runtime validation.

Create strict JSON with no comments and a configuration named exactly **Run Project Pulse Dashboard**:

- Set `cwd` to `${workspaceFolder}/app`.
- Run `python3 -m http.server 5500`.
- Include `serverReadyAction` that captures the actual port from server-ready output.
- Set the browser URI format to `http://localhost:%s/index.html`.
- Open the dashboard frontend, not the workspace root or a directory listing.

Verify a launch type supported by the installed VS Code environment. A JavaScript-debugger terminal launch is a candidate, but its schema and readiness behavior must be tested. Check output buffering and use unbuffered Python output if needed without changing the required server command.

Do not silently introduce a Python debugger dependency or modify `.vscode/tasks.json` or `.devcontainer/devcontainer.json`.

**Exit condition:** Configuration is schema-valid and ready for an actual launch test.

### 5. Integrate and resolve defects

**Coordinator:** Orchestrator. Coder retains HTML/data/launch ownership; Designer retains CSS ownership.
**Dependencies:** Steps 2-4.

Review the integrated dashboard against the brief and exercise instructions. Confirm CSS hooks, data fields, status/priority treatment, and UI states agree. Designer reviews visual and accessibility results; Coder verifies runtime behavior and launch support.

Assign defects to the existing file owner. Sequence contract-changing fixes and rerun affected checks.

**Exit condition:** Required functionality and preview behavior pass, or blockers are explicitly reported.

### 6. Report validation and handoff

**Coordinator:** Orchestrator. **Dependencies:** Step 5.

Report each agent's contribution, delivered paths, exact launch configuration name, checks actually run and their results, and remaining limitations. Do not report planned tests as passed.

If a later exercise task requests `docs/final-handoff.md`, explicitly assign its writer rather than expanding current implementation scope. Follow the exercise's required lowercase `validation` and `handoff` headings.

## Dependencies and parallel work decisions

| Work | Decision | Reason |
| --- | --- | --- |
| Shared contract | Sequential, first | HTML, data, and styling depend on the same field names and CSS hooks. |
| Designer styling and Coder implementation | Parallel after Step 1 | File ownership does not overlap and the shared contract is established. |
| Data structure and renderer | Coder establishes data structure before finalizing renderer | Rendering and validation depend on the agreed schema. |
| Launch configuration authoring | Independent of completed styling | Configuration can be written before final UI integration. |
| Contract-changing HTML/CSS fixes | Coordinated sequential handoff | Separate files can still have semantic dependencies. |
| Actual launch and integrated review | After application files exist | Static checks alone cannot prove browser behavior. |
| Final handoff | After integration and validation | Claims must reflect observed results. |

Do not create additional agents unnecessarily. File separation alone does not justify parallel execution when decisions or outputs are still pending.

## Edge cases and risks

| Case | Planned handling |
| --- | --- |
| Failed request or HTTP error | Show an explicit error state; check response success because `fetch()` does not reject solely for HTTP errors. |
| Invalid JSON or non-array `projects` | Report a data-format error rather than leave an uncaught rendering failure. |
| Empty project array | Show an empty state distinct from an error. |
| Missing fields or invalid types | Follow an agreed validation policy; do not silently fabricate values. Decide whether to reject the dataset or skip invalid records with a visible warning. |
| Unknown status or priority | Preserve the text with neutral styling. |
| Long text, duplicate names, or Unicode | Wrap content and avoid deriving unique DOM identifiers from names. |
| Markup-like data | Render as text, not executable or interpreted HTML. |
| Direct `file://` access or disabled JavaScript | Explain the HTTP/JavaScript dependency and validate through the required preview flow. |
| Port 5500 occupied | Surface the startup failure. Do not terminate an unrelated process or silently change the required port. |
| Buffered or unmatched readiness output | Test actual server output and the launch adapter; adjust buffering/readiness configuration. |
| Codespaces browser opening or forwarding differs | Test in the actual Codespace; localhost HTTP checks alone do not prove automatic opening. |
| Development server mistaken for deployment | Treat Python's server as preview-only and keep forwarded-port visibility private unless the learner chooses otherwise. |

## Validation expectations

### Static and data validation

- Confirm all four assigned files exist.
- Parse `app/project-data.json` and `.vscode/launch.json` with `python3 -m json.tool`.
- Check the project array, required fields, and agreed types.
- Verify relative resource paths, exact page title, project-card hooks, and required displayed fields.
- Verify CSS includes `.dashboard`, `.project-card`, `border-radius`, and `box-shadow`.
- Verify the exact launch name, command, working directory, readiness action, and index URL.
- Confirm existing exercise configuration remains unchanged.

### Runtime and content validation

- Run **Run Project Pulse Dashboard** from VS Code Run and Debug.
- Confirm the browser automatically opens the dashboard, not a directory listing.
- Confirm HTML, CSS, and JSON load successfully without unexpected console errors.
- Compare displayed card values with the JSON.
- Temporarily change a project value to verify data-driven rendering, then restore it.
- Exercise loading, empty, failed-request, malformed-data, and long-content states using temporary fixtures or browser tooling; restore temporary changes.
- Stop and restart only the preview started for this task; confirm its shutdown releases port 5500.

### Visual and accessibility validation

- Review narrow and wide layouts, including approximately 320 CSS pixels and increased zoom.
- Check contrast, heading order, wrapping, and visibility of essential content.
- Confirm status and priority are understandable without color.
- Check keyboard navigation for any implemented controls and accessible loading/error announcements.
- Confirm the first view clearly looks like a polished Project Pulse dashboard.

### Exercise-check limitations

Step 2/3 workflow checks mainly cover file existence, keyphrases, and JSON syntax. They do not prove rendering, accessibility, or launch behavior.

`scripts/validate-exercise.sh` validates template infrastructure and expects learner answer files not to be tracked. It is not the dashboard acceptance test; do not modify it to accommodate learner output.

## Open questions before implementation

1. What project content is approved, and may Coder use clearly fictional samples?
2. Should the contributor-friendly summary use an additional `summary` field?
3. What status and priority vocabulary should be used, and how should active projects be communicated without adding filtering rules?
4. Is `recentActivity` plain text or structured data? Plain text is proposed.
5. Should one malformed project reject the dataset or be skipped with a visible warning?
6. Which installed launch adapter supports the required command and browser-opening behavior?

Resolve data-contract questions before dependent implementation and environment questions before claiming the preview works.

## Sources

- Repository brief: `.github/project-pulse-brief.md`.
- Agent definitions: `.github/agents/`.
- Team summary: `docs/agent-team.md`.
- Repository exercise steps and validation workflows reviewed by Planner.
- [VS Code launch configuration and serverReadyAction](https://code.visualstudio.com/docs/debugtest/debugging-configuration).
- [Python http.server](https://docs.python.org/3/library/http.server.html).
- [MDN Fetch API usage and error handling](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch).
