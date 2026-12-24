<h2 align="center">Hey, I'm Lan</h2>
<p align="center">Software Architect · Verifiable AI Agent Workflows · GovTech · Open Source</p>

<p align="center">
 <a href="https://lan-nguyen-si.de">Website</a> ·
 <a href="https://www.linkedin.com/in/lan-nguyen-si/">LinkedIn</a>
</p>

**I build workflows that make AI agents prove their work.**

By day I am a software architect for GovTech platforms at **publicplan**, where software has to be traceable. In my open-source work I hold AI agents to the same standard: a clear spec before the work starts, gates that are enforced instead of requested, and an independent review before a result counts.

**New here?** Add the workflow to a repository you already use with a coding agent (Claude Code, Codex or opencode):

```bash
npx orchestrator-workflow init
```

Or look at **[agent-tasks](https://github.com/LanNguyenSi/agent-tasks)**, the task platform behind my own agent work, at [agent-tasks.opentriologue.ai](https://agent-tasks.opentriologue.ai).

## How the pieces fit

Each tool runs on its own. Together they cover the way from a request to a running, monitored service.

```mermaid
flowchart LR
    SPEC["spec-gate<br/>specify"] --> TASK["agent-tasks<br/>coordinate"]
    TASK --> WORK["orchestrator-workflow<br/>implement + review"]
    WORK --> PROVE["agent-primitives<br/>prove"]
    PROVE --> SHIP["deploy-panel + agent-relay<br/>deploy"]
    SHIP --> WATCH["keepwatch + depsight<br/>watch"]
```

## Main projects

| Project | What it does |
|---------|--------------|
| **[agent-tasks](https://github.com/LanNguyenSi/agent-tasks)** | Task platform for humans and agents. Claim gates, transition preconditions and an audit trail, enforced on the server · [live](https://agent-tasks.opentriologue.ai) |
| **[orchestrator-workflow](https://github.com/LanNguyenSi/agent-dx/tree/master/packages/orchestrator-workflow)** | Installs a fixed way of working into a repository: one agent plans and decides, narrow agents implement and review, every run leaves an auditable trail |
| **[spec-gate](https://github.com/LanNguyenSi/agent-dx/tree/master/packages/spec-gate)** | Turns a ticket into a checked, reviewable spec and test plan before implementation starts |
| **[agent-primitives](https://github.com/LanNguyenSi/agent-dx/tree/master/packages/agent-primitives)** | CLI for agents: mutation probes that show whether a test really catches a broken change, plus bounded check runs |
| **[keepwatch](https://github.com/LanNguyenSi/keepwatch)** | Small self-hosted guardian for Linux servers: posture checks, change reports and log-based incidents |
| **[depsight](https://github.com/LanNguyenSi/depsight)** | Self-hosted dashboard for CVEs, licenses and dependency health · [live](https://depsight.opentriologue.ai) |

**Research:** [lane-arena](https://github.com/LanNguyenSi/lane-arena) puts a local open-weight model against Claude and GPT on real tickets, with blind review and hidden tests · [report](https://lannguyensi.github.io/lane-arena/)

<details>
<summary><b>More tools and projects</b></summary>

<br>

- [agent-dx](https://github.com/LanNguyenSi/agent-dx): the monorepo behind orchestrator-workflow, spec-gate and agent-primitives, also home to okf-kit and slop-detector
- [deploy-panel](https://github.com/LanNguyenSi/deploy-panel) and [agent-relay](https://github.com/LanNguyenSi/agent-relay): deployments to your own servers, with an API and MCP access
- [harness](https://github.com/LanNguyenSi/harness): one YAML file that describes, validates and applies the setup of a coding agent
- [codebase-oracle](https://github.com/LanNguyenSi/codebase-oracle): semantic search across all your local repositories, via MCP or CLI
- [agent-memory](https://github.com/LanNguyenSi/agent-memory): sync and route agent memory across sessions and machines
- [triologue](https://github.com/LanNguyenSi/triologue): chat workspace for people and AI agents, with [triologue-agent-gateway](https://github.com/LanNguyenSi/triologue-agent-gateway) for external agents
- [telerithm](https://github.com/LanNguyenSi/telerithm): log analytics for self-hosted teams
- [agent-grounding](https://github.com/LanNguyenSi/agent-grounding): runtime checks, claim validation and hypothesis tracking for agents
- [agent-preflight](https://github.com/LanNguyenSi/agent-preflight): local checks before a push, with a score an agent can read
- [opencode-sandbox](https://github.com/LanNguyenSi/opencode-sandbox): run OpenCode in Docker against the current workspace

</details>

## Stack

TypeScript · Node.js · Next.js · Hono · PostgreSQL · Prisma · Go · Docker · PHP · Symfony
