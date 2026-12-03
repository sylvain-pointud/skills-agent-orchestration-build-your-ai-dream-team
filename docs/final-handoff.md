# Project Pulse: final handoff

Project Pulse is a small static dashboard for Mona's team. It shows each active project as a card with its owner, a status badge, a priority chip, recent activity, and a short summary. The work was coordinated with GitHub Copilot CLI in a Codespace, using four custom agents defined in `.github/agents/`.

## Agent team and contributions

| Agent | What it did |
| --- | --- |
| **Orchestrator** | Split the brief into phases and gave each specialist an explicit file scope. After the plan was in place, it ran the Designer and Coder in parallel on separate files, linked by a shared class contract. It then ran an integration pass in which the Designer styled extra markup the Coder had added (`.project-card__badges`, `.dashboard__tagline`, `<li>` grid wrappers, `.dashboard__status--error`). It did no implementation work and no git operations. |
| **Planner** | Researched the repo and brief, then wrote the implementation plan saved in `docs/project-pulse-plan.md`. The plan covers file ownership, the class contract, dependencies, parallel and sequential phases, validation expectations, and risks. It wrote no code. |
| **Designer** | Owned `app/styles.css` and made the visual and accessibility decisions: branded header, responsive card grid, status badges that combine colour, a glyph, and text, a priority treatment that is readable without colour, 4.5:1 or better contrast, `:focus-visible` outlines, and `prefers-reduced-motion` and `forced-colors` support. |
| **Coder** | Owned `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`, and ran the validation below. |

The **learner** controlled all git operations (stage, commit, push) through Copilot CLI prompts in the Codespace. No agent staged, committed, or pushed.

## Deliverables

| File | Description |
| --- | --- |
| `app/index.html` | Page structure plus an inline script. The script fetches `project-data.json` and renders one `.project-card` per project using `createElement`/`textContent`, with loading, empty, and error states. |
| `app/styles.css` | All visual design: `.dashboard` layout, `.project-card` styling, status and priority badges, responsive grid, focus and reduced-motion handling. |
| `app/project-data.json` | Sample data: a top-level `projects` array of 6 projects covering every status and priority value, each with an optional `summary`. |
| `.vscode/launch.json` | Strict-JSON launch configuration that serves `app/` on port 5500 and opens `index.html`. |

## How to run

1. In VS Code, open **Run and Debug**, choose **"Run Project Pulse Dashboard"**, and start it. It runs `python3 -m http.server 5500` from `${workspaceFolder}/app`, and `serverReadyAction` should open `http://localhost:5500/index.html`.
2. Manual fallback:

   ```bash
   cd app && python3 -m http.server 5500
   ```

   Then open `http://localhost:5500/index.html` (in a Codespace, use the forwarded port 5500).

Don't open `index.html` directly as a `file://` URL. `fetch()` will fail, and the page will show an error asking you to use the launch configuration.

## Dashboard validation

Run on 2026-12-03 in the Codespace. Every check below was actually executed.

| # | Check | Result |
| --- | --- | --- |
| 1 | `python3 -m json.tool app/project-data.json` | ✅ Pass (exit 0) |
| 2 | `python3 -m json.tool .vscode/launch.json` | ✅ Pass (exit 0) |
| 3 | Schema: top-level `projects` array; each project has non-empty string `name`, `owner`, `status`, `recentActivity`, `priority` | ✅ Pass: 6 projects, 0 violations. Statuses: On track, At risk, Blocked, Complete. Priorities: High, Medium, Low. |
| 4 | `app/index.html` has the exact `<title>Project Pulse</title>`, references `styles.css` and `project-data.json`, uses `project-card`, and has the literals `status`, `recentActivity`, `priority` | ✅ Pass |
| 5 | `app/index.html` has no `innerHTML` | ✅ Pass (0 occurrences; data inserted with `textContent`) |
| 6 | `app/styles.css` has `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, and a responsive rule | ✅ Pass (`@media` breakpoints plus a `repeat(auto-fill, minmax(...))` grid) |
| 7 | `.vscode/launch.json`: name is exactly `Run Project Pulse Dashboard`, command `python3 -m http.server 5500`, cwd `${workspaceFolder}/app`, `uriFormat` `http://localhost:%s/index.html` | ✅ Pass (all four match exactly) |
| 8 | Class contract: every class emitted by the HTML/JS (including all `status--*`, `priority--*`, `priority-badge--*` modifiers and `--unknown` fallbacks) has a selector in `styles.css` | ✅ Pass: 27 classes emitted, 0 missing. Unused CSS: `.dashboard__summary` (optional summary strip that was never built) and `.is-error` (an alternative error hook). Neither causes a problem. |
| 9 | Live serve: `python3 -m http.server 5599` from `app/` (PID 24885) | ✅ Pass. `/` → 200 text/html (the dashboard, `<title>Project Pulse</title>`, no directory listing). `/index.html` → 200 text/html. `/styles.css` → 200 text/css. `/project-data.json` → 200 application/json. |
| 10 | Server output matches `serverReadyAction` pattern `Serving HTTP on .* port ([0-9]+)` | ✅ Pass. Output `Serving HTTP on 0.0.0.0 port 5599 (http://0.0.0.0:5599/) ...` captures port `5599`. |
| 11 | Server stopped by PID | ✅ Pass (`kill 24885`; the port no longer responds) |
| 12 | Render-logic smoke test: ran the inline script in Node v22 against a minimal DOM stub, using live `fetch` from the test server | ✅ Pass: 6 `<article class="project-card priority--*">` cards, each with name, owner, badges, activity, and summary. Correct status and priority modifiers. Status message cleared and hidden. |
| 13 | `.vscode/tasks.json` unchanged | ✅ Pass. `git status` is clean, and `tasks.json` has no changes since the initial commit (`911f0db`). |

**Failures:** none.

## Project handoff notes

### Known limitations and open items

- **Not tested in a real browser.** No headless browser, Playwright, or jsdom was available. Rendering was checked only with a Node DOM stub (check 12). Layout, responsive breakpoints (320–1440px), contrast, focus order, and Lighthouse scores still need a manual browser check.
- **The launch configuration was not run from VS Code.** Its JSON and server output were validated, but nobody pressed Run. It is still untested whether `serverReadyAction` with `openExternally` auto-opens the forwarded URL in Codespaces. If it doesn't, open the forwarded port 5500 manually and add `/index.html`.
- **The error state was not tested live.** The plan's "break or rename the data file" check was not run.
- **Port 5500 is fixed.** If an earlier session is still using it, the launch will fail until that server is stopped.
- **Open questions from the plan:**
  - The optional summary strip (counts by status) was not built. Its CSS (`.dashboard__summary`) is already in place.
  - The optional `summary` field was included and renders.
  - Phase 2 ran in parallel using the class contract.

### Suggested next steps

1. Run **Run Project Pulse Dashboard** in the Codespace and confirm the browser opens `/index.html` with 6 cards.
2. Use DevTools at 320, 375, 768, 1024, and 1440px to confirm column changes and no horizontal scroll. Run Lighthouse accessibility (target 90 or higher).
3. Temporarily rename `app/project-data.json` to confirm the readable error state, then restore it.
4. Optionally, have the Coder render the status-count summary strip in `app/index.html`. The Designer's `.dashboard__summary` styles already support it.
5. Review the diff, then stage, commit, and push `docs/final-handoff.md` yourself with Copilot CLI.
