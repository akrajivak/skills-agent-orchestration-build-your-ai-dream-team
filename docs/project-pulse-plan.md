# Project Pulse Implementation Plan

## Summary

Project Pulse is a static, polished team-project dashboard for Mona's contributors. It will turn a small JSON dataset into a readable set of project cards that communicate project ownership, delivery status, recent activity, and priority or risk at a glance.

## Project Pulse Goal

Create a responsive, accessible static dashboard in the `app/` directory that:

- Displays the exact title **Project Pulse**.
- Presents multiple project cards using the `project-card` class.
- Shows each project's `name`, `owner`, `status`, `recentActivity`, and `priority`.
- Uses clear status badges and a strong visual hierarchy.
- Runs in a browser from a VS Code launch configuration.
- Serves the application from `app/` and opens `http://localhost:%s/index.html`, not a directory listing.

## Ordered Implementation Phases

1. **Confirm the design and data contract**
   - Define the page structure, card fields, status treatment, priority treatment, and responsive behavior.
   - Confirm `app/project-data.json` uses a top-level `projects` array.
   - Agree on field values and fallback behavior before implementation.

2. **Prepare project data**
   - Have the Coder create `app/project-data.json` with representative projects.
   - Include `name`, `owner`, `status`, `recentActivity`, and `priority` for every project.
   - Keep the JSON valid and deterministic.

3. **Implement the application structure**
   - Have the Coder create `app/index.html` with semantic, accessible markup.
   - Add the exact Project Pulse heading and a dashboard container.
   - Reference `styles.css` and `project-data.json`.
   - Add JavaScript that fetches and validates the data, creates a visible card for every project, and applies the `project-card` class.

4. **Implement the visual system**
   - Have the Designer direct the polished card, badge, spacing, color, typography, and responsive specifications.
   - Have the Coder implement those decisions in `app/styles.css`.
   - Ensure `.dashboard` and `.project-card` exist and that card styling includes `border-radius` and `box-shadow`.
   - Preserve readability, keyboard accessibility, focus states, and a usable mobile layout.

5. **Configure the VS Code preview**
   - Create strict, comment-free JSON in `.vscode/launch.json`.
   - Add a configuration named **Run Project Pulse Dashboard**.
   - Configure it to execute `python3 -m http.server 5500` from the `app` directory.
   - Use `serverReadyAction` to open `http://localhost:%s/index.html`.

6. **Integrate and validate**
   - Start the dashboard through the launch configuration.
   - Verify the browser opens `index.html`, the cards render, data fields are visible, and responsive styling works.
   - Review the final files, fix integration issues, and stop the preview server.

## File Assignments

| File | Primary owner | Responsibilities |
| --- | --- | --- |
| `app/index.html` | Coder | Owns the exact **Project Pulse** title, semantic document structure, stylesheet link to `styles.css`, data reference/loading, project-card rendering, accessible markup, and visible display of `status`, `recentActivity`, and `priority`. |
| `app/styles.css` | Designer direction; Coder implementation | Defines `.dashboard`, `.project-card`, card `border-radius`, `box-shadow`, status and priority treatments, clear visual hierarchy, accessible contrast, focus styles, and a responsive layout. |
| `app/project-data.json` | Coder | Provides a top-level `projects` array. Every project contains `name`, `owner`, `status`, `recentActivity`, and `priority`. |
| `.vscode/launch.json` | Coder | Defines the strict-JSON **Run Project Pulse Dashboard** launch configuration, starts `python3 -m http.server 5500` in `app/`, and opens `http://localhost:%s/index.html` through `serverReadyAction`. |

The app files do not need to exist during planning, and no implementation files should be changed as part of this plan-only task.

## Designer Responsibilities

- Lead visual and accessibility decisions for the dashboard.
- Create a clear card-based information hierarchy for project name, owner, status, recent activity, and priority.
- Specify polished status badges, spacing, type scale, card radius, shadow, and color contrast.
- Define a responsive layout that works for wide and narrow viewports.
- Recommend semantic markup and accessible labels or text so status is not conveyed by color alone.
- Review the implemented HTML and CSS for visual consistency, keyboard usability, readable text, and responsive behavior.
- Ensure the dashboard looks intentional and polished rather than like a plain document or directory listing.

## Coder Responsibilities

- Implement the HTML, CSS, and JSON exactly as assigned in this plan.
- Use semantic HTML and client-side JavaScript to fetch and render `app/project-data.json`.
- Create a visible `.project-card` element for every project.
- Use the exact title **Project Pulse** in `app/index.html`.
- Link `styles.css` and load or reference `project-data.json`.
- Implement `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, and responsive CSS.
- Create strict JSON in `.vscode/launch.json` with no comments.
- Validate syntax and browser behavior after integration.

## Dependencies

1. The page structure and data contract should be agreed before card rendering.
2. `app/index.html` depends on the top-level `projects` key and each project's field names in `app/project-data.json`.
3. `app/styles.css` depends on the dashboard and project-card class names used in `app/index.html`.
4. JavaScript data rendering depends on `project-data.json` being served through the launch server rather than opened from `file://`.
5. `.vscode/launch.json` depends on `app/index.html` existing at the serve root and on port 5500 being available.
6. Final browser validation depends on all four implementation files existing together.

## Parallel Work Decisions

The following work may run in **parallel** after the shared data contract and page structure are confirmed:

- The Coder can create representative `app/project-data.json` content.
- The Designer can finalize `.dashboard` and `.project-card` visual specifications.
- The Coder can prepare the VS Code launch configuration because it is independent of card styling.

The Designer and Coder may also iterate on CSS and markup in short cycles once HTML class names and the data contract are stable.

## Sequential Work Decisions

The following work must remain **sequential**:

1. Confirm the file and data contract.
2. Create `project-data.json`.
3. Create the HTML structure and JSON loading/rendering behavior.
4. Add or revise CSS after the markup selectors are known.
5. Add `launch.json` only after its serve directory and target URL are known.
6. Integrate all files and run browser validation.
7. Fix discovered data, markup, styling, or launch issues and rerun validation.

## Edge Cases

- **Missing or malformed JSON:** Show a clear, non-breaking error state instead of silently producing an empty dashboard.
- **Empty projects array:** Display a useful empty state rather than leaving a blank dashboard.
- **Missing optional display text:** Use a neutral fallback such as `Unknown` or `Not provided` rather than leaving undefined values visible.
- **No JavaScript or fetch failure:** The page should not present project cards as though data loaded when it did not.
- **Long names or activity text:** Allow text to wrap or truncate consistently so cards remain usable.
- **Status and priority casing:** Normalize display text consistently where practical; do not rely on exact casing for styling.
- **Narrow screens:** Stack cards and controls without horizontal overflow.
- **Port conflicts:** Stop or select a launch configuration port only if 5500 is unavailable; the required launch configuration uses 5500.
- **Launch target:** The server must open `/index.html`, not the `app/` directory root.

## Validation Expectations

Validation should prove the complete dashboard is runnable and complete:

- `app/index.html` exists and contains the exact title **Project Pulse**.
- `app/index.html` links to `styles.css`.
- `app/index.html` loads or references `project-data.json`.
- Project cards render visibly and use the `project-card` class.
- Every rendered card shows `status`, `recentActivity`, and `priority`, along with `name` and `owner`.
- `app/styles.css` contains `.dashboard` and `.project-card`.
- Card styling includes `border-radius` and `box-shadow`.
- The layout is responsive and readable on desktop and mobile-sized viewports.
- `app/project-data.json` is valid JSON with a top-level `projects` key.
- Every project object includes `name`, `owner`, `status`, `recentActivity`, and `priority`.
- `.vscode/launch.json` is strict JSON with no comments.
- The launch configuration is named **Run Project Pulse Dashboard**.
- The launch configuration uses `python3 -m http.server 5500`, serves from `app/`, and opens `http://localhost:%s/index.html`.
- Running the launch configuration opens the dashboard in the browser, and the preview server can be stopped cleanly.

## Open Questions

- What representative project names and owners should appear in the initial dataset?
- Should status badges use a fixed vocabulary such as Active, At Risk, and Complete?
- Should priority be expressed as High, Medium, and Low, or with another severity scale?
- How much recent activity text should each project show before wrapping or truncating?
- Should missing JSON fields be hidden or replaced with explicit fallback labels?
- Is a single-page static implementation preferred, or should this dashboard include any interactions beyond card rendering?
