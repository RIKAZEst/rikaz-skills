# rikaz-skills

Agent skills for the Rikaz tickets system.

| Skill | What it does |
|---|---|
| [`rikaz-tickets`](skills/rikaz-tickets/SKILL.md) | Daily brief, department summary and overdue follow-up, written the way the system shows them, and ticket actions with a confirmation before each one. |

The skill is recommended for better results. The core rules (the employee name on every action, permissions and scope) come from the system's MCP server automatically. The skill shapes how the agent presents results and carries out actions.

## Requirement

Connect your agent to the tickets system first, from **Connections & integrations › AI agent guide** inside the system. Without the connection the skill does nothing.

## Install

Claude Code, Codex, Cursor and other agents that support skills:

```
npx skills add rikazest/rikaz-skills -g
```

To update, run the same command again.

Claude app (web, desktop):

1. Download the skill ZIP from the AI agent guide in the system.
2. Make sure code execution is on: **Settings › Capabilities › Create and edit files**.
3. Go to **Customize › Skills**, click **+**, then **Create skill › Upload a skill**, and choose the ZIP.

On Team and Enterprise plans, an owner may need to enable skills for the organization first.

## Changes

Every change to a skill is reviewed before it is merged.
