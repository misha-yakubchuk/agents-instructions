# agents-instructions

A collection of instructions for AI agents (GitHub Copilot, Cursor, etc.) that encode coding standards and best practices for React + TypeScript projects.

The instructions are based on the team's best practices from [fullstack-development/front-end-best-practices](https://github.com/fullstack-development/front-end-best-practices), extended with personal conventions accumulated across projects.

## Structure

```
.agents/
  instructions/       # Instruction files by topic (CSS, TypeScript, React, etc.)
  copilot-instructions.md # Common instructions
```

## Setup on a new project

1. Copy the `.agents/` folder from this repository into the root of your project.
2. If you are starting on an existing project, run the following prompt in your AI agent to adapt the instructions to the specific project:

---

**Onboarding prompt:**

> Analyse the project, explore its structure, approaches, and patterns (architecture, naming, component organisation, state management, and other established practices). Based on this, add AI agent instructions to the existing instruction files (`.agents/github-instructions.md` and `.agents/instructions`) depending on the context, so that agents follow the existing patterns in the project.

