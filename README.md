# Agent Team Studio — Demo

将现实团队的角色、专业能力、任务依赖、协作规则和交付标准抽象为可配置的 Agent Team，实现从需求到成果的端到端交付。

**Build Teams, Deliver Outcomes.**

An interactive demonstration of configurable agent teams for end-to-end delivery. Design roles, skills, MCP bindings, acceptance criteria, handoffs, review loops, and human approval gates.

- Four ready-to-run team templates, including a GEO optimization team.
- Offline demonstrations, real model-backed execution, and read-only MCP connections with user-provided credentials.
- Team configuration export. The demo does not contain credentials or private project data.
- The software delivery template runs on a TypeScript backend using LangChain.js and LangGraph.js, with database-backed step checkpoints, task dependencies, review/rework and explicit human gates. Other templates retain the original browser runtime.

The browser interface is hosted on GitHub Pages. The independently hosted backend uses D1 to retain software-team run snapshots for 24-hour resumption. The browser dispatches each next station; closing the page does not start further work. Model and MCP credentials are kept in the browser and supplied for authorized requests, not stored in run checkpoints. Live calls may incur charges on your accounts. Do not submit confidential data.

The repository contains the public demo frontend, not the private development repository or the backend source.
