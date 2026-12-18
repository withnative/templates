# Task board

A kanban board for your tasks, inside Native. It has four columns: **To do**, **With an agent**, **Needs you** and **Done**. Hand a card to an AI agent and the board shows its plan, its progress, and when it needs you to check something.

## What it does in your workspace

- On first use it makes a folder called **Task board** at the top of your workspace and keeps every card there.
- Each card is an ordinary Native task. Board details (column, due date, theme, agent progress) are stored as facets whose names start with `tb_`, so they never clash with anything else.
- Comments on a card are Native comments linked to that task.
- It needs full access (`native.app.v2`): it reads and writes its own folder and can start agent sessions.

## Install it

Ask your agent: "Add the Task board app from this repo to my Native workspace." The steps it follows are in [the main README](../../README.md#for-agents-install-a-template). Once added, open **Home** in Native and click **Task board**.

| | |
|---|---|
| App source | [`app.html`](app.html), one self-contained HTML file |
| Package | `ai.withnative.templates.taskboard` |
| Version | `1.0.3` |
| Install declaration | `{"contract":"native.app.v2","needs":[],"effects":[]}` |
