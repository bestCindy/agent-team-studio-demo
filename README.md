# Agent Team Studio — Demo

将现实团队的角色、专业能力、任务依赖、协作规则和交付标准抽象为可配置的 Agent Team，实现从需求到成果的端到端交付。

**Build Teams, Deliver Outcomes.**

[Open the demo](https://bestcindy.github.io/agent-team-studio-demo/)

Select a team and choose **预设演示** to try a sample run without an API key. Approve the manager’s plan, follow the work and review trail, then approve the proposed deliverable. The software example shows a reviewer returning a draft to the developer and reviewing the revision. It creates no commits, branches or pull requests.

## What you can build

- Start with multilingual marketing, software delivery, flight operations or GEO optimization, or design a custom team.
- Configure each role’s responsibilities, Skills, read-only MCP tools, acceptance criteria, handoffs, rework limits and human approvals.
- Follow task dependencies and review evidence, then export the team definition or download a delivery report.

## How it runs

All four presets and custom team conversations use the same TypeScript backend. LangGraph.js coordinates planning, execution, review, human approval and final acceptance. LangChain.js handles model calls for team creation, single-agent text trials and live tasks. Preset runs use sample data and require an internet connection. Workflow design and route simulation are local.

The browser requests each new step. Closing the page stops further dispatch. D1 checkpoints can be resumed from the same browser for 24 hours after the last step. Older browser-only runs remain viewable but cannot resume on the server.

GitHub and Promptwatch use read-only relays. Other Streamable HTTP MCP services must allow browser access and advertise read-only tools. The browser sends their results back to the run as client-reported evidence.

## Data and access

This public repository contains the GitHub Pages frontend. The backend and database are hosted separately. Live model and MCP usage may incur charges on your accounts. Keys are supplied for authorized calls and excluded from checkpoints. Run inputs, selected skills, outputs and query evidence may be stored in checkpoints. Do not submit confidential data.
