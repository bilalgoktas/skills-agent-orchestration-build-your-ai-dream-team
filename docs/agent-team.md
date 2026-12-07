# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard team:

- **Orchestrator** - Uses **Claude Opus 5.5 (copilot)** to coordinate the specialist agents, turn the Planner's research into phases, assign non-overlapping file scopes, and verify the integrated dashboard. Its definition is at `.github/agents/orchestrator.agent.md`.
- **Planner** - Uses **Claude Opus 5.5 (copilot)** to research the repository, identify implementation steps and dependencies, surface edge cases, and prepare a practical plan for the dashboard. Its definition is at `.github/agents/planner.agent.md`.
- **Coder** - Uses **GPT-5.5 (copilot)** to implement the dashboard code and runnable-app support with clear structure, explicit errors, and testable behavior. Its definition is at `.github/agents/coder.agent.md`.
- **Designer** - Uses **Gemini 3.7 Flash (copilot)** to create the dashboard's polished UI/UX, accessibility, responsive layout, visual hierarchy, and Project Pulse interaction styling. Its definition is at `.github/agents/designer.agent.md`.
