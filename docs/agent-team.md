# Agent team

I will use GitHub Copilot CLI in a Codespace to orchestrate a custom agent team for building Mona's Project Pulse dashboard.

- **Orchestrator** - Coordinates the specialist team, breaks the project into phased tasks, assigns file scopes, resolves dependencies, and verifies the integrated result. It uses **Claude Opus 5.5 (copilot)** and is defined at `.github/agents/orchestrator.agent.md`.
- **Planner** - Researches the repository and project requirements, identifies edge cases and dependencies, and produces implementation plans with ordered steps and file assignments. It uses **Claude Opus 5.5 (copilot)** and is defined at `.github/agents/planner.agent.md`.
- **Designer** - Leads UI/UX direction, accessibility, information hierarchy, interaction flow, responsive behavior, and visual styling for the polished Project Pulse dashboard. It uses **Gemini 3.7 Flash (copilot)** and is defined at `.github/agents/designer.agent.md`.
- **Coder** - Implements the planned application and support files with clear, deterministic, testable code, and validates runnable behavior. It uses **GPT-5.5 (copilot)** and is defined at `.github/agents/coder.agent.md`.
