# Project Pulse dashboard: implementation plan

Plan produced by the Planner agent.

## 1. Overview and goal

Build Mona's Project Pulse dashboard as a small static frontend. Contributors should see at a glance which projects are active, who owns each one, its status, recent activity, and priority. The first view must be a polished, card-based dashboard with status badges, not a bare HTML page or a directory listing.

**Deliverables (exactly 4 files):** `app/index.html`, `app/styles.css`, `app/project-data.json`, `.vscode/launch.json`.

**Git rule:** No agent (Orchestrator, Planner, Coder, Designer) may stage, commit, or push. The learner controls all git operations through Copilot CLI prompts.

**Hard requirements** (from the project brief and the Step 3 checks):

| File | Must contain / satisfy |
| --- | --- |
| `app/index.html` | Title text `Project Pulse`; a link to `styles.css`; a load of `project-data.json`; cards with class `project-card`; the literal field names `status`, `recentActivity`, `priority` in the rendering logic |
| `app/styles.css` | `.dashboard` and `.project-card` selectors, `border-radius`, `box-shadow`, responsive layout |
| `app/project-data.json` | Valid JSON, top-level `"projects"` array; each project has `name`, `owner`, `status`, `recentActivity`, `priority` |
| `.vscode/launch.json` | Strict JSON (no comments); configuration named `Run Project Pulse Dashboard`; `cwd` of `${workspaceFolder}/app`; command `python3 -m http.server 5500`; `serverReadyAction` opening `http://localhost:%s/index.html` |

## 2. File assignments

| File | Owner | Purpose |
| --- | --- | --- |
| `app/index.html` | Coder | Page structure and logic: title and header, `styles.css` link, `.dashboard` container, fetch of `project-data.json`, one `.project-card` per project (name, owner, status badge, priority, recent activity, summary), loading/empty/error states, accessibility markup specified by the Designer |
| `app/project-data.json` | Coder | Sample data: a `projects` array of about 5–6 projects with the required fields plus an optional `summary` |
| `.vscode/launch.json` | Coder | Strict-JSON launch configuration that serves `app/` on port 5500 and opens `index.html` |
| `app/styles.css` | Designer | All visual design: `.dashboard` layout, `.project-card` styling, status badges, priority treatment, typography, spacing, contrast, responsive grid, focus styles, reduced-motion handling |

Each file has exactly one owner. Neither agent edits the other's files; cross-file changes go back through the Orchestrator.

## 3. Responsibilities

### Designer (owns `app/styles.css`)

1. **Polished dashboard:** branded header, optional summary strip, and a card grid that clearly reads as Project Pulse.
1. **Project cards (`.project-card`):** `border-radius`, `box-shadow`, consistent padding, and a clear internal order (name, owner, badges, activity, summary).
1. **Status badges:** a distinct pill per status (on track, at risk, blocked, complete). The status always appears as text, and contrast is at least 4.5:1.
1. **Priority treatment:** high, medium, and low are visually ranked (for example an accent border plus a labelled chip), without relying on colour alone.
1. **Responsive layout:** CSS Grid such as `repeat(auto-fill, minmax(280px, 1fr))` under `.dashboard`; one column on phones, more on larger screens; no horizontal scroll at 320px; long text wraps.
1. **Accessibility:** visible `:focus-visible` outlines, a `prefers-reduced-motion` guard, readable type (16px base, about 1.5 line-height).
1. **Required hooks:** the literal selectors `.dashboard` and `.project-card`.
1. **Markup requirements:** give accessibility guidance (landmarks, heading levels, labels) to the Coder through the Orchestrator.
1. **Report:** design decisions, tradeoffs, files touched (only `app/styles.css`), and recommended checks. The Designer cannot run a server, so visual checks are done by the Coder, Orchestrator, or learner.

### Coder (owns `app/index.html`, `app/project-data.json`, `.vscode/launch.json`)

1. **Data:** a valid strict-JSON `projects` array using a controlled set of values.
   - `status`: `On track`, `At risk`, `Blocked`, `Complete`
   - `priority`: `High`, `Medium`, `Low`
   - `recentActivity`: a short human sentence
   - Cover every status and priority value at least once.
1. **Markup and logic:**
   - `<!DOCTYPE html>`, `<html lang="en">`, viewport meta, `<title>Project Pulse</title>`, `<link rel="stylesheet" href="styles.css">`.
   - `<header>` with a single `<h1>Project Pulse</h1>`, and `<main class="dashboard">` with an `<h2>` per card.
   - An inline script that fetches `project-data.json`, checks `response.ok`, checks that `projects` is an array, and renders each project as `<article class="project-card ...">`.
   - Insert data with `textContent` or `createElement`, never `innerHTML`.
   - Add modifier classes from normalized values (see the class contract).
   - Loading, empty, and error states announced through an `aria-live="polite"` region.
   - Handle projects with missing fields without crashing.
1. **Launch config:** strict JSON, `"version": "0.2.0"`, one configuration with `name` `Run Project Pulse Dashboard`, `type` `node-terminal`, `request` `launch`, `command` `python3 -m http.server 5500`, `cwd` `${workspaceFolder}/app`, and a `serverReadyAction` with pattern `Serving HTTP on .* port ([0-9]+)`, `uriFormat` `http://localhost:%s/index.html`, and action `openExternally`.
1. **Validation:** run the terminal checks in section 6 and report files touched, what was validated, and remaining risk.

## 4. Dependencies

**Shared class contract.** The Orchestrator passes this word for word to both agents so they can work in parallel.

```text
Container:        <main class="dashboard"> (header may use .dashboard__header)
Card:             <article class="project-card priority--{high|medium|low}">
Card title:       .project-card__name (h2)
Owner:            .project-card__owner
Status badge:     <span class="status-badge status--{on-track|at-risk|blocked|complete}">
Priority chip:    <span class="priority-badge priority-badge--{high|medium|low}">
Recent activity:  .project-card__activity
Summary:          .project-card__summary (optional field)
Grid wrapper:     .project-grid (list of cards)
States:           .dashboard__status (loading/empty/error message, aria-live)
Slug rule:        lowercase, trim, spaces to hyphens ("At risk" becomes "at-risk")
Unknown values:   status--unknown / priority--unknown
```

| # | Dependency | Why |
| --- | --- | --- |
| D1 | `app/index.html` depends on `app/project-data.json` | The rendering code reads `projects[].name/owner/status/recentActivity/priority`; field names and value sets must match |
| D2 | `app/styles.css` depends on `app/index.html` | Styles only work if the markup uses the agreed classes; the contract lets the Designer start without waiting |
| D3 | `app/styles.css` depends on `app/project-data.json` | Badge and priority modifier classes come from the status and priority values |
| D4 | `.vscode/launch.json` depends on `app/index.html` | The launch config opens `index.html`; file checks pass without it, but an end-to-end run needs it |
| D5 | Accessibility markup in `index.html` depends on Designer guidance | The Designer decides accessibility details but the Coder owns the file |
| D6 | Final integration check depends on all four files | Verification needs every file in place |

## 5. Parallel work decisions

- **Phase 0 (sequential, Orchestrator):** fix the class contract, value sets, and Designer accessibility requirements. Everything else depends on this.
- **Phase 1 (sequential, Coder):** create `app/project-data.json`. It is small and fixes the value sets used by both the markup (D1) and the styles (D3). It can be skipped only if the exact value sets are pasted into both tasks.
- **Phase 2 (parallel):**
  - Coder: `app/index.html` and `.vscode/launch.json`
  - Designer: `app/styles.css`
  - Safe in parallel because the file scopes do not overlap, the only coupling is the contract fixed in Phases 0 and 1, and `launch.json` does not depend on CSS.
- **Phase 3 (sequential, integration):** serve the app and validate against section 6. Styling issues go to the Designer, markup/data/launch issues go to the Coder. Fixes run in parallel only if the contract does not change; otherwise Coder first, then Designer.

**Must be sequential:** Phase 0 before everything; data before markup and styles unless value sets are fixed in the contract; integration after all four files exist; any contract change forces Coder then Designer.

**Conservative fallback:** the Coder creates all three Coder files first, then the Designer styles the real markup. This is slower but avoids class-name mismatches.

## 6. Validation expectations

**File and content checks** (Coder or Orchestrator, in the terminal):

- `python3 -m json.tool app/project-data.json` and `python3 -m json.tool .vscode/launch.json` both exit with code 0.
- `app/index.html` contains `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority`.
- `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, `box-shadow`.
- `app/project-data.json` contains `projects`, `name`, `owner`, `status`, `recentActivity`, `priority`; every project has all five keys with non-empty string values.
- `.vscode/launch.json` contains `Run Project Pulse Dashboard` and `index.html`.
- `.vscode/tasks.json` is unchanged.

**Run checks:**

- `cd app && python3 -m http.server 5500`, then open `http://localhost:5500/index.html` (the forwarded port in Codespaces). The dashboard renders, not a directory listing.
- Run and Debug, then **Run Project Pulse Dashboard**; the browser opens `/index.html`. Stop the server afterwards.
- The browser console has no errors and `project-data.json` returns 200.
- Error path: temporarily break or rename the data file, confirm a readable error state, then restore it.

**Responsive checks:** DevTools emulation at 320, 375, 768, 1024, and 1440px. Confirm 1 to 2 to 3+ columns, no horizontal scroll, wrapping text, and badges that do not overflow.

**Accessibility checks:**

- One `<h1>`, an `<h2>` per card, `lang="en"`, and `header`/`main` landmarks.
- Status and priority shown as text; badge contrast at least 4.5:1.
- Logical tab order and visible focus.
- Lighthouse accessibility score of 90 or more as a soft target.
- `prefers-reduced-motion` disables transitions.

**Process checks:**

- Each specialist reports files touched, matching its assignment.
- `git status` shows only the new files, all unstaged. No agent commits.

## 7. Risks and edge cases

| Risk / edge case | Mitigation |
| --- | --- |
| `file://` makes `fetch()` fail | Always serve over HTTP; the error state hints to use Run Project Pulse Dashboard |
| Browser opens a directory listing | `cwd` must be `${workspaceFolder}/app` and `uriFormat` must end in `/index.html` |
| `serverReadyAction` never fires | Use `node-terminal` so output is not buffered; the pattern is `Serving HTTP on .* port ([0-9]+)`; fallback is opening the URL manually |
| Port 5500 already in use | Stop earlier sessions; the port is fixed by the step prompt |
| Codespaces `localhost` URL | VS Code port forwarding maps it; verify in the Codespace |
| Comments or trailing commas in `launch.json` | Strict JSON, caught by `json.tool` |
| Status or priority outside the contract | Normalize with the slug rule, fall back to `status--unknown` / `priority--unknown`, and still show the raw text |
| Missing or empty fields | Show a placeholder such as "Unassigned" and do not crash |
| Empty or non-array `projects` | Show the empty or error state |
| Very long names or activity text | `overflow-wrap: anywhere`; keep full text accessible |
| HTML injection through data | Use only `textContent` or `createElement` |
| Class-name drift in parallel work | Pass the contract word for word; check selectors against the rendered DOM in Phase 3 |
| Designer cannot preview | Orchestrator or Coder runs visual checks and reports back |
| Colour-only meaning | Always include text labels and check contrast |
| Literal keyphrase checks | Keep literal strings such as `recentActivity` in the code |
| Scope creep | No frameworks or build tools; create only the four assigned files and leave `tasks.json` untouched |
| Accidental git operations | No agent may stage, commit, or push |

## Open questions

1. Run Phase 2 in parallel (relies on the contract) or use the sequential fallback? Both are valid.
1. Include the optional `summary` field? Recommended, since the brief asks for a contributor-friendly summary.
1. Add a summary strip (counts by status)? Nice to have; the Coder renders it and the Designer styles it.
1. Confirm the `node-terminal` launch config with `openExternally` works in this Codespace; it needs a live run.
