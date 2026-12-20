# Agentic development in Power BI

Hands-on lessons on building Power BI semantic models and reports with AI agents: PBIP projects, VS Code, GitHub Copilot, MCP servers and Git.

By [Dmitrii Solovev](https://www.linkedin.com/in/dmitriisolovev/), Microsoft Certified Trainer.

🇷🇺 [Описание на русском](README.ru.md)

## Lessons

| # | Lesson | What you do | PDF |
|---|---|---|---|
| 1 | [Use Open in VS Code button in Power BI Desktop](01-open-in-vs-code/README.md) | Open a Power BI project in VS Code with GitHub Copilot, let the agent build a model and a report, and bring the changes back without losing work | [English](01-open-in-vs-code/open-in-vs-code-en.pdf) · [Russian](01-open-in-vs-code/open-in-vs-code-ru.pdf) |

Star or watch the repo to see new lessons.

## What you need

| Tool | Link |
|---|---|
| Power BI Desktop, December 2026 release or later | [Microsoft Store](https://aka.ms/pbidesktopstore) or [Download Center](https://www.microsoft.com/download/details.aspx?id=58494) |
| Visual Studio Code | [Download](https://code.visualstudio.com/download) |
| Git for Windows | [Download](https://git-scm.com/install/windows) |
| Node.js 18 or later, for the MCP server | [Download](https://nodejs.org/en/download) |
| GitHub Copilot | [Plans and sign-up](https://github.com/features/copilot/plans) |

## Before you let an agent touch a real project

- Commit first. Agent changes to a model may be irreversible.
- Model metadata and query results reach the LLM provider behind your agent. Check your client's policy.
- Start with a sample report, not a client's.

## Questions and mistakes

Found a mistake, or a step that works differently for you? Open an [issue](../../issues) and add your Power BI Desktop version.
