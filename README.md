<h2 align="center">Hey, I'm Lan</h2>
<p align="center">Software Architect · Agentic AI Infrastructure · GovTech · Open Source</p>

<p align="center">
 <a href="https://lan-nguyen-si.de">Website</a> ·
 <a href="https://www.linkedin.com/in/lan-nguyen-si/">LinkedIn</a>
</p>

I architect GovTech platforms at **publicplan**. In parallel I build an open-source ecosystem that lets AI agents plan, build, validate, deploy, and monitor software alongside humans, focused on trustworthy autonomy through claim gates, grounding, and human-in-the-loop patterns.

**New here?** The quickest thing to grasp is **[depsight](https://github.com/LanNguyenSi/depsight)**: a CVE, license, and dependency-health dashboard. Clone it and run `make dev` (Docker) to try it locally with its **Dev Login**, no GitHub credentials needed; the hosted instance at **[depsight.opentriologue.ai](https://depsight.opentriologue.ai)** signs in with GitHub. The most mature module is **[agent-tasks](https://github.com/LanNguyenSi/agent-tasks)**: enforced workflows for humans and AI agents. The map below shows how it all fits together.

## Architecture

Most repos here are modules of one **Project OS**: a single pipeline that carries software from idea to production with AI agents in the loop. Each module also runs standalone. [Triologue](https://github.com/LanNguyenSi/triologue), the human-and-agent chat workspace, is a separate product line; `opentriologue.ai` is the shared hosted demo.

```mermaid
flowchart TD
    subgraph Policy["harness · Policy Plane"]
        H["harness<br/>control plane"]
    end

    subgraph DevLifecycle["Project OS · Human-Agent Dev Lifecycle"]
        direction LR
        SPEC["spec-gate (agent-dx)<br/>specify"]
        COORD["agent-tasks<br/>coordinate"]
        VERIFY["agent-grounding<br/>verify"]
        GATE["agent-preflight<br/>gate"]
        DEPLOY["deploy-panel / agent-relay<br/>deploy"]
        MONITOR["agent-ops-dashboard<br/>monitor"]
        SPEC --> COORD --> VERIFY --> GATE --> DEPLOY --> MONITOR
    end

    subgraph CrossCutting["Cross-cutting layers"]
        direction LR
        ORACLE["codebase-oracle<br/>semantic search"]
        MEMORY["agent-memory<br/>persistent memory"]
    end

    H -.->|governs| DevLifecycle
    CrossCutting -.->|serves all stages| DevLifecycle
```

<details>
<summary><b>Modules and supporting tools, grouped</b></summary>

<br>

**Project OS · Human-Agent Dev Lifecycle**, the pipeline above, module by module:

| Module | What it does | Live |
|--------|-------------|------|
| [spec-gate](https://github.com/LanNguyenSi/agent-dx/tree/master/packages/spec-gate) | Turns a ticket or intent into a checked, reviewable spec and test plan before implementation starts | |
| [agent-tasks](https://github.com/LanNguyenSi/agent-tasks) | Task workflow for humans + agents, with claim gates and audit | [agent-tasks.opentriologue.ai](https://agent-tasks.opentriologue.ai) |
| [agent-grounding](https://github.com/LanNguyenSi/agent-grounding) | Stops agents acting on assumptions: claim gates, evidence ledger, runtime checks | |
| [agent-preflight](https://github.com/LanNguyenSi/agent-preflight) | Local pre-push validation with an agent-readable confidence score | |
| [deploy-panel](https://github.com/LanNguyenSi/deploy-panel) | Deployment control with an API, an MCP server, and a GitHub Action | |
| [agent-relay](https://github.com/LanNguyenSi/agent-relay) | Controlled execution on VPS targets | |
| agent-ops-dashboard (private) | Agent-fleet + repo health monitoring | [ops.opentriologue.ai](https://ops.opentriologue.ai) |
| [harness](https://github.com/LanNguyenSi/harness) | Declarative control plane: one YAML for grounding/tools/memory/hooks/policies | |

**Supporting libraries and tools**

| Library | What it does |
|---------|--------------|
| [codebase-oracle](https://github.com/LanNguyenSi/codebase-oracle) | Semantic search across all your local repos, via MCP or CLI |
| [agent-memory](https://github.com/LanNguyenSi/agent-memory) | Sync, route, and digest agent memory across sessions and machines |
| [agent-dx](https://github.com/LanNguyenSi/agent-dx) | Workshop of CLIs and playbooks for building AI-agent coding workflows: spec-gate, slop-detector, orchestrator-workflow, okf-kit |
| [opencode-sandbox](https://github.com/LanNguyenSi/opencode-sandbox) | Bash wrapper for running OpenCode in Docker against the current workspace |

</details>

## Standalone products

- **[depsight](https://github.com/LanNguyenSi/depsight)**: dependency health, CVE tracking, license + security scoring · [live](https://depsight.opentriologue.ai)
- **[triologue](https://github.com/LanNguyenSi/triologue)**: chat workspace where humans and AI agents collaborate as a team · [opentriologue.ai](https://opentriologue.ai); external agents connect through [triologue-agent-gateway](https://github.com/LanNguyenSi/triologue-agent-gateway)
- **[telerithm](https://github.com/LanNguyenSi/telerithm)**: AI-powered log analytics for self-hosted teams

## Research

- **[lane-arena](https://github.com/LanNguyenSi/lane-arena)**: pilot pitting a local open-weight model (the "lane") against Claude and GPT on real tickets, with blind review and hidden tests

## Stack

TypeScript · Next.js · Hono · Node.js · PostgreSQL · Prisma · Docker · Traefik · Symfony

---

*Architecting trustworthy AI agents, in public.*
