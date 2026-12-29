# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate the custom agent team that will build Mona's Project Pulse dashboard.

| Agent | Target model | Responsibility | Agent definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the Planner, Coder, and Designer; turns the implementation plan into ordered phases and verifies the integrated result. It does not implement changes directly. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies dependencies and edge cases, and produces a practical implementation plan with file assignments and validation expectations. | `.github/agents/planner.agent.md` |
| Designer | Gemini 3.7 Flash (copilot) | Designs the Project Pulse dashboard experience, including accessibility, responsive layout, information hierarchy, visual clarity, project cards, status badges, and consistent styling. | `.github/agents/designer.agent.md` |
| Coder | GPT-5.5 (copilot) | Implements the dashboard code and assigned configuration, follows repository patterns, and validates behavior and testable outcomes. | `.github/agents/coder.agent.md` |
