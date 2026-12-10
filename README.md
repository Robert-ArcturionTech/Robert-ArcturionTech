## Robert Lingoes — Software and AI Engineering

I design and build AI agent systems: knowledge-graph memory, multi-agent architecture, model routing and inference infrastructure, evaluation tooling, and native macOS integrations. I own the requirements, architecture and review; implementation is AI-assisted, working with Claude Code and OpenAI Codex.

My open-source work lives in two places: the projects below, and the [Arcturion Technologies organization](https://github.com/ArcturionTechnologies), which publishes the Arcturion Brain knowledge-graph engine, the constellation architecture for multi-agent workspaces, and the evaluation and governance tools.

## Model routing and inference infrastructure

| Build | Problem | Architecture / approach | Stack |
| --- | --- | --- | --- |
| [local-llm-router](https://github.com/Robert-ArcturionTech/local-llm-router) | Different tasks need different model sizes, and local inference competes with the machine's memory and thermal headroom. | Local-first tiered routing: picks a starting tier from the task signature (stakes, context size, bulk loops), an optional small-model complexity rating, or a rejected answer. Walks a fallback chain that steps down locally under pressure, then up to cloud tiers. Every attempt passes a thermal/heartbeat gate, a single-heavy-model lock, a rate guard and a budget tracker, and skipped attempts are logged with the reason. | Python (standard library), MLX, LM Studio / OpenAI-compatible local servers, macOS thermal signals |
| [llm-cost-meter](https://github.com/Robert-ArcturionTech/llm-cost-meter) | Usage and cost are spread across logs from different agent tools. | Reads the logs agents already write (Claude Code, Codex, router and provider logs), loads them into SQLite, and reports cost, latency and tokens per agent and per model, with efficiency findings. Missing fields stay marked as missing. | Python (standard library), SQLite |

## AI and agent systems

| Build | Problem | Architecture / approach | Stack |
| --- | --- | --- | --- |
| [cross-harness-canon](https://github.com/Robert-ArcturionTech/cross-harness-canon) | Agent instructions maintained separately per coding tool drift apart. | Generates `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `HERMES.md` and `ANTIGRAVITY.md` from one source, identical except for three registry-driven lines. A `--check` mode fails CI when any file drifts or is hand-edited. | Python (standard library, one file) |
| [agent-behavior-hooks](https://github.com/Robert-ArcturionTech/agent-behavior-hooks) | Agents have no reliable sense of time, answer length or repetition. | Claude Code hooks for a per-turn wall-clock stamp, response-length guidance tied to the question, per-model nudges, a crash-safe wrapper and a loop guard. Fail-open: if a hook breaks, the session continues. | Python (standard library) |
| [arcturion-engineering](https://github.com/Robert-ArcturionTech/arcturion-engineering) | Large codebases waste context, and changes get accepted without enough review. | A Claude Code plugin of five skills: context-engineering discipline, a local symbol index (`codegraph`) over SQLite for six languages, a budget-capped second-model review returning a PASS / CONCERNS / FAIL verdict, component scaffolds with starter tests, and a skill linter. | Python, bash, SQLite |

## Native apps and integrations

| Build | Problem | Architecture / approach | Stack |
| --- | --- | --- | --- |
| [apple-reminders-mcp](https://github.com/Robert-ArcturionTech/apple-reminders-mcp) | Assistants need to manage real tasks in Apple Reminders without fragile automation. | A native MCP server over stdio using EventKit directly (no AppleScript or shell-outs), preserving ids, alarms and notes. Deletion requires `confirm: true`. | Swift, EventKit, MCP |
| [spotify-mcp](https://github.com/Robert-ArcturionTech/spotify-mcp) | Music control from an agent needs explicit, inspectable actions. | A dependency-free MCP server (stdio JSON-RPC 2.0) exposing playback, queue, search, library and bulk playlist tools. Destructive tools return a dry-run preview unless `confirm=true`. | Python (standard library), MCP, Spotify Web API |

## How I organize agents and knowledge

Every agent gets the same numbered folder template, so one layout covers about 15 agents. Knowledge lives in four named stores, and tools and services run in a separate runtime layer. Business and personal work stay apart through capacity-scoped surfaces.

```text
<Agent>/                          Knowledge stores
├── 00 🛡 Governance              ├── Brain        knowledge-graph memory engine (SQLite)
├── 000 🤖 <Agent> core           ├── ATLAS        knowledge vault, 18 HQ domains
│   Boot · Knowledge · Memory     ├── HQ           company tower, organized by brand
│   Skills · Tools                └── Runtime      infrastructure, separate by boundary manifest
├── 01 🖥️ Jurisdiction Overview
├── 02–08 domain departments      Surfaces: Grok Bot · Claude Code · Codex · Gemini · Hermes
├── 09_Linked_Surfaces            Obsidian · Discord · Telegram · Notion · iPhone Shortcut
├── 77 🛠 Back Office · 88 📦 Deliverables · 99 🗄️ Archive   Voice · governed calendar
└── harness-neutral instruction files · approvals.json
```

Full write-up: [architecture showcase](https://github.com/ArcturionTechnologies/constellation-architecture/blob/main/docs/folder-architecture.md) · public tour: [Constellation Architecture](https://github.com/ArcturionTechnologies/constellation-architecture).

## Org-level builds

Published under [Arcturion Technologies](https://github.com/ArcturionTechnologies):

- **Knowledge and memory:** [Arcturion Brain](https://github.com/ArcturionTechnologies/arcturion-brain) (knowledge-graph memory engine with a typed predicate ontology), [Constellation Architecture](https://github.com/ArcturionTechnologies/constellation-architecture) (file-first multi-agent workspace design), [Arcturion Memory](https://github.com/ArcturionTechnologies/arcturion-memory).
- **Evaluation and governance:** [Arcturion Evals](https://github.com/ArcturionTechnologies/arcturion-evals), [Arcturion Flywheel](https://github.com/ArcturionTechnologies/arcturion-flywheel), [Arcturion Decision Router](https://github.com/ArcturionTechnologies/arcturion-decision-router), [Arcturion Governance](https://github.com/ArcturionTechnologies/arcturion-governance).
- **Native apps:** [Arcturion Images](https://github.com/ArcturionTechnologies/arcturion-images) (Swift/SwiftUI macOS media catalog).

## Contact

Open to remote roles and contract gigs in AI implementation, automation, and evaluation.

- Email: [robert@arcturiongroup.com](mailto:robert@arcturiongroup.com)
- LinkedIn: [Robert Lingoes](https://www.linkedin.com/in/robertlingoes/)
- Portfolio: [arcturiongroup.com](https://arcturiongroup.com/)
