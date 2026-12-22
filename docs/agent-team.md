# Agent team

I will use GitHub Copilot CLI in a Codespace to orchestrate four custom agents for Mona's Project Pulse dashboard:

- **Orchestrator** — Uses **Claude Opus 5.5** to coordinate the team, turn the plan into dependency-aware phases, assign explicit file scopes, run independent work in parallel when possible, and verify the integrated result. Definition: `.github/agents/orchestrator.agent.md`.
- **Planner** — Uses **Claude Opus 5.5** to research the repository and requirements, identify risks and dependencies, and produce the implementation steps, file assignments, sequencing, parallel work, and validation expectations. Definition: `.github/agents/planner.agent.md`.
- **Designer** — Uses **Gemini 3.7 Flash** to guide Project Pulse usability, accessibility, information hierarchy, responsive behavior, visual clarity, project cards, status badges, priority treatment, spacing, and styling. Definition: `.github/agents/designer.agent.md`.
- **Coder** — Uses **GPT-5.5** to implement the assigned static dashboard files and runnable support configuration with clear, deterministic, testable behavior, then validate the change. Definition: `.github/agents/coder.agent.md`.

The Orchestrator will first ask the Planner for an implementation plan, then use the Designer's direction and assign the Coder the implementation scope. Work will be parallelized only when file ownership and dependencies allow it; overlapping or dependent work will run sequentially. The Orchestrator will integrate and verify the final dashboard, while I retain control of staging, committing, and pushing changes.
