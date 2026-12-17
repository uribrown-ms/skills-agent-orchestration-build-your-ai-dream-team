# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate this custom agent team to build Mona's Project Pulse dashboard. Target models below are configured in each agent definition.

| Agent | Target model | Responsibility | Agent definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the specialists, turns the plan into phases with explicit file ownership, manages dependencies, and verifies the integrated result without implementing it directly. | [orchestrator.agent.md](../.github/agents/orchestrator.agent.md) |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and dependencies, then produces an ordered implementation plan with file assignments, edge cases, risks, and validation expectations. Does not write code. | [planner.agent.md](../.github/agents/planner.agent.md) |
| Coder | GPT-5.5 (copilot) | Implements dashboard code and logic within assigned files, makes errors explicit, and validates behavior. Creates runnable-app support such as `.vscode/launch.json` when assigned. | [coder.agent.md](../.github/agents/coder.agent.md) |
| Designer | Gemini 3.7 Flash (copilot) | Shapes the dashboard's UI/UX and styling, including accessible, responsive layouts, project cards, status badges, priority treatment, and clear visual hierarchy. | [designer.agent.md](../.github/agents/designer.agent.md) |

The Orchestrator starts with the Planner, then delegates implementation and design to Coder and Designer. Tasks run in parallel only when file scopes do not overlap and there are no data dependencies; dependent or overlapping work runs sequentially. The learner controls staging, committing, and pushing through Copilot CLI prompts; the agents do not perform these git operations.
