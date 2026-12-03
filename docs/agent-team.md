# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate the work of building Mona's Project Pulse dashboard. All agent definitions live in `.github/agents/`.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 | Breaks down requests, delegates to specialists with explicit file scopes, runs work in parallel only when scopes don't overlap, verifies the integrated result. Does not implement or run git operations. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 | Researches the repo, docs, risks and edge cases, and produces an implementation plan. Writes no code. | `.github/agents/planner.agent.md` |
| Coder | GPT-5.5 | Writes code, fixes bugs, and implements logic within the assigned file scope; validates changes before reporting. | `.github/agents/coder.agent.md` |
| Designer | Gemini 3.7 Flash | Handles UI/UX, accessibility, and visual design: polished dashboard, project cards, status badges, responsive layout, `.dashboard` / `.project-card` hooks. | `.github/agents/designer.agent.md` |

## Agent definition files

- Orchestrator: `.github/agents/orchestrator.agent.md`
- Planner: `.github/agents/planner.agent.md`
- Coder: `.github/agents/coder.agent.md`
- Designer: `.github/agents/designer.agent.md`

## How the team works together

1. **Request**: I give the Orchestrator a goal (for example, "build the Project Pulse dashboard") through Copilot CLI in the Codespace.
1. **Plan**: The Orchestrator asks the Planner to research the repository and return a plan with phases, file assignments, dependencies, and risks. The Planner writes no code.
1. **Delegate**: The Orchestrator turns the plan into phases and gives each specialist an explicit file scope and the desired outcome, not the technique.
   - **Coder** builds the dashboard logic and markup (for example, the data and page structure).
   - **Designer** styles it: project cards, status badges, priority treatment, responsive layout, and the `.dashboard` / `.project-card` hooks.
1. **Sequence**: Tasks run in parallel only when file scopes don't overlap and there are no data dependencies. Otherwise they run in order, for example Coder first, then Designer styling the result.
1. **Verify**: Each specialist validates its work and reports files touched. The Orchestrator checks that the integrated result hangs together and summarizes progress after each phase, surfacing any blockers.
1. **Review and commit**: The Orchestrator never stages, commits, or pushes. I review the result and control all git operations through Copilot CLI prompts.
