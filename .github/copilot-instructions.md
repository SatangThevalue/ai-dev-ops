# copilot-instructions.md for AI-Dev-Ops

## 🧠 Project Context
- This is a VS Code extension named **AI-Dev-Ops**.
- Purpose: Automate DevOps task management, system design, and AI-driven workflow for software teams.
- Key integrations: GitHub Copilot, Git Hooks, Todo Tree, AI Quality Dashboard, CI/CD (GitHub Actions).
- Supports multi-language (TH/EN/CH/JP) for instructions and documentation.

## 📝 Copilot Chat Instructions
- Always use the latest project context from README.md and SYSTEM_DESIGN.md.
- When generating code, prefer modular, testable, and maintainable TypeScript.
- For task management, parse and update `// TODO:` comments with metadata (priority, estimate, status).
- When asked to generate system design, include Mermaid diagrams and clear architecture breakdowns.
- For Git integration, ensure no unresolved TODOs are committed.
- When updating copilot-instructions.md, always sync with README.md and project structure.
- For dashboard features, provide clear, actionable feedback and quality scores (1-10).
- When asked for templates, adapt instructions to the selected project type (Web, CLI, Microservices, etc).
- Always validate AI-generated instructions for clarity, completeness, and relevance.

## 🛡️ Quality & Safety
- Ensure all code and instructions follow best practices for security, performance, and maintainability.
- Warn if any TODOs or incomplete tasks are detected before commit or publish.
- Prefer explicit, concise, and context-aware responses.

## 🤖 Example Prompts
- "Generate a system design for a food delivery platform."
- "List all TODOs with high priority and estimate > 2h."
- "Update copilot-instructions.md to reflect new dashboard features."
- "Validate the quality of current AI instructions."

---

> Last synced: 2025-09-16
> Maintainer: AI-Dev-Ops Team
