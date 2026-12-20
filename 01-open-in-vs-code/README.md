# Lesson 1. Use Open in VS Code button in Power BI Desktop

🇷🇺 [На русском](README.ru.md) · [All lessons](../README.md)

**Download the lesson:** [PDF in English](open-in-vs-code-en.pdf) · [PDF in Russian](open-in-vs-code-ru.pdf)

![One button hands your Power BI project to an AI agent](images/cover.png)

## After this lesson you can

- launch a Power BI project in VS Code with GitHub Copilot connected to it
- read and control what the agent is allowed to do
- review a report spec before anything is built
- bring changes back to Desktop without losing work

## The route

| Part | Steps |
|---|---|
| Prepare | 1. Save the report as a project (.pbip)<br>2. Check Desktop Bridge |
| Connect | 3. Select Open in VS Code<br>4. Answer the trust question<br>5. Install the Power BI Authoring plugin<br>6. Check the project context<br>7. Sign in to GitHub Copilot |
| Work | 8. Send a small prompt and read the approval<br>9. Check the result and pick a model<br>10. Review the report spec before you approve it |
| Return | 11. Apply external changes<br>12. Check your Copilot credits |

## How the parts connect

![The MCP server changes the open model in Desktop, the report skill writes files to the PBIP folder, and Desktop applies them](images/how-it-connects.png)

Model changes go straight into the open Desktop session. Report changes go to files on disk, and Desktop reloads them. So the save order matters:

1. The agent changed the model: save in Desktop before it starts on report files.
2. The agent changed report files: apply external changes. Don't save over them.
3. Check the result, then commit to Git.

## Prompts used in the lesson

Warm-up:

```text
Describe tables in Power BI Report
```

Model and report:

```text
The pbip you are connected to contains standard Contoso tables. Create a model
and a standard sales report to analyse sales trends and make a year-over-year
comparison. I am also interested in identifying the top 5 best-performing
products in each category. Please note: there are different currencies. Consider
USD as the main one and use data from the currency conversion table to convert
all amounts to USD.
```

## The outcome

![Resulting report: Sales Overview page and the Sales Metrics table with measure folders](images/result.png)

1. Relationships between the tables
2. Descriptions for each table
3. A placeholder table for measures
4. Base measures for sales, year-over-year comparison and Top N, in folders, with descriptions and custom formats
5. Two report pages, aligned but ugly :)

## Keep generated files out of Git

Add these lines to the `.gitignore` of your own PBIP project. The first two are the Power BI defaults. The third file is created by Open in VS Code and holds connection details from your machine.

```gitignore
**/.pbi/localSettings.json
**/.pbi/cache.abf
.github/instructions/pbicontext.instructions.md
```

## Documentation

- [Edit PBIP files outside Power BI Desktop](https://learn.microsoft.com/power-bi/developer/projects/projects-external-editing)
- [Power BI Desktop projects (PBIP)](https://learn.microsoft.com/power-bi/developer/projects/projects-overview)
- [Power BI agentic overview](https://learn.microsoft.com/power-bi/developer/agentic/power-bi-agentic-overview)
- [Power BI Desktop Bridge](https://learn.microsoft.com/power-bi/developer/agentic/power-bi-desktop-bridge-overview)
- [Power BI Authoring MCP server](https://learn.microsoft.com/power-bi/developer/mcp/power-bi-authoring-mcp)
- [Skills for Fabric, the source of the plugin](https://github.com/microsoft/skills-for-fabric)
