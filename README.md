<p align="center"><img src="./assets/banner.svg" alt="Robert Lingoes · AI Systems Designer · Creative Director" width="100%"></p>

<p align="center">
<a href="https://github.com/ArcturionTechnologies"><img src="https://img.shields.io/badge/Arcturion%20Technologies-1B1F23?style=flat-square&labelColor=1B1F23&color=A8C0CC" alt="Arcturion Technologies"></a>
<a href="https://www.linkedin.com/in/robertlingoes/"><img src="https://img.shields.io/badge/LinkedIn-1B1F23?style=flat-square&logo=linkedin&logoColor=A8C0CC&labelColor=1B1F23&color=3E4850" alt="LinkedIn"></a>
<a href="https://arcturiongroup.com/"><img src="https://img.shields.io/badge/arcturiongroup.com-1B1F23?style=flat-square&labelColor=1B1F23&color=3E4850" alt="arcturiongroup.com"></a>
<a href="https://arcturiontech.gumroad.com/"><img src="https://img.shields.io/badge/Gumroad-1B1F23?style=flat-square&logo=gumroad&logoColor=A8C0CC&labelColor=1B1F23&color=3E4850" alt="Gumroad"></a>
<a href="https://x.com/ArcturionGroup"><img src="https://img.shields.io/badge/X-1B1F23?style=flat-square&logo=x&logoColor=A8C0CC&labelColor=1B1F23&color=3E4850" alt="X"></a>
<a href="https://www.instagram.com/arcturiongroup/"><img src="https://img.shields.io/badge/Instagram-1B1F23?style=flat-square&logo=instagram&logoColor=A8C0CC&labelColor=1B1F23&color=3E4850" alt="Instagram"></a>
<img src="https://img.shields.io/badge/Massachusetts%2C%20USA-1B1F23?style=flat-square&labelColor=1B1F23&color=3E4850" alt="Massachusetts, USA">
<img src="https://img.shields.io/badge/Open%20to-remote%20roles-A8C0CC?style=flat-square&labelColor=1B1F23" alt="Open to remote roles">
</p>

## ◾ Hello

I'm an independent AI systems designer.

Since February 2026 I've built a company that runs on AI: specialist agents working live, custom apps, the open tools on this page and a shop that runs on the same system. I define the requirements, the agent responsibilities, how information moves and where a person reviews the work. AI coding tools write most of the code, and I review every result against what it was meant to do.

I don't limit myself to one title. My best work happens where systems, design and people meet, and I stay open to any opportunity where that range creates value.

Open to: AI systems building, automation, brand design, web design, ads and brand content, email and customer support, evaluation, beta testing and collaboration.

## ◾ The Brain

The Brain is the part of the company I'm proudest of: an advanced, portable memory and knowledge system for AI agents, inspired by how a human brain remembers. Every agent files what it learns into its own knowledge shelves, and the Brain turns it into one connected map of nodes and typed relationships. Keyword search, meaning search, the map itself, a sense of importance and a sense of recency each cast a vote, and every answer comes with a trail back to its sources.

See it drawn from the real thing: [arcturiongroup.com/brain](https://arcturiongroup.com/brain)

## ◾ What I'm building now

<table>
<tr>
<td width="50%" valign="top">

**🎫 Work handoff across six coding tools**<br>
One ticket queue that Claude Code, Codex, Grok, Hermes, Gemini CLI and Antigravity all read and write. Tickets carry a lease, a review tier and a done-when list, and approvals always stay with a person. 65 tickets closed in its first week.

</td>
<td width="50%" valign="top">

**🧠 Memory, version two**<br>
The knowledge graph now retrieves at the passage level, watches every agent workspace live, and reads PDFs as well as notes. Cloud agents reach it through an authenticated tunnel; nothing is exposed without access control.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**🌙 Dream mode and taste**<br>
Off-hours, agents pair far-apart but related notes into hunches worth a second look. A separate critic scores creative work against references a person has already approved, so "good" means my taste, not a model's.

</td>
<td width="50%" valign="top">

**🎙️ A voice front door**<br>
Hands-free access to the agent team: ask a question, or read and file notes in the knowledge vault, by voice. Nothing is deleted by voice, and every write is backed up first.

</td>
</tr>
</table>

## ◾ How the pieces fit

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#1B1F23","primaryTextColor":"#E4E7E9","primaryBorderColor":"#A8C0CC","lineColor":"#8F9AA2","secondaryColor":"#3E4850","tertiaryColor":"#24292E","clusterBkg":"#24292E","clusterBorder":"#3E4850","fontFamily":"ui-monospace, SFMono-Regular, Menlo, monospace"}}}%%
flowchart TB
  R(["Me · requirements, architecture, review"])
  subgraph IN["How work arrives"]
    direction LR
    VO["Voice front door"]
    T["Work tickets<br/>leases · review tiers"]
  end
  subgraph TEAM["Agent team"]
    direction LR
    H["Any coding tool<br/>one instruction source"]
    A["Agent workspaces<br/>teams in Grok"]
    S["Shared skills"]
  end
  subgraph MEM["Memory"]
    direction LR
    V["Document vault"] --> B[("The Brain<br/>knowledge graph")] --> D["Dream mode<br/>taste critic"]
  end
  subgraph TRUST["Trust"]
    direction LR
    E["Nightly evals"]
    G["Approval gates<br/>sends · spends · deletes wait for me"]
  end
  R --> IN --> TEAM
  TEAM <--> MEM
  TEAM --> TRUST
```

## ◾ How I work

| ✏️ Design | 🤖 Direct | 🔍 Review | 🛡️ Govern |
| :-- | :-- | :-- | :-- |
| I write the requirements and the architecture, and decide where a person must approve. | AI coding agents (Claude Code, Codex, Cursor) write the code under that direction. | I read every result. Tests and CI gate the work, and each README states the project's limits. | Anything irreversible waits for a human: sends, spends, deletes. |

## ◾ Things I've built

### 1 · [Arcturion Brain](https://github.com/ArcturionTechnologies/arcturion-brain)
**A knowledge graph that gives agents the decisions and evidence behind the work.**

Indexes a folder of files into a graph of typed, directed relationships, then assembles a budgeted, source-linked context pack for a question. People can follow the same references the agent used. This is the open-source edition of the memory described above.

- **Stack:** Python · SQLite (full-text search) · YAML · MCP and HTTP interfaces · JavaScript/HTML demo
- **Live demo:** [open the constellation →](https://arcturiontechnologies.github.io/arcturion-brain/)

### 2 · [Arcturion Architecture](https://github.com/ArcturionTechnologies/constellation-architecture)
**A file-first design for running many agents: people can walk through it, agents can boot from it.**

Agent workspaces, a shared HQ, a document vault and a retrieval layer, with a boot manifest, a synthetic sample agent and checks you can run.

- **Stack:** Markdown · HTML/CSS tour · Python checks · GitHub Actions
- **Live demo:** [take the architecture tour →](https://arcturiontechnologies.github.io/constellation-architecture/)

### 3 · [ArcturionEvals](https://github.com/ArcturionTechnologies/arcturion-evals)
**Catch agent regressions before a person trips over them.**

Runs fixed tasks against any agent, scores the answers with deterministic checks, keeps a history and draws the trend. An offline replay demo needs no model, network or API key.

- **Stack:** Python (standard library only) · GitHub Actions

### 4 · [arcturion-engineering](https://github.com/Robert-ArcturionTech/arcturion-engineering)
**A Claude Code plugin for spending context well and reviewing before you merge.**

Five skills: context-engineering discipline, a local symbol index, a budget-capped second-model review that returns PASS / CONCERNS / FAIL, component scaffolds with starter tests, and a skill linter.

- **Stack:** Python · Bash · SQLite

### 5 · [apple-reminders-mcp](https://github.com/Robert-ArcturionTech/apple-reminders-mcp)
**A native MCP server for Apple Reminders.**

Lets an MCP client list, search, create, update, complete, move and delete reminders over stdio, using EventKit directly, with no AppleScript. Deletion requires `confirm: true`.

- **Stack:** Swift · EventKit · MCP · GitHub Actions

### 6 · [cross-harness-canon](https://github.com/Robert-ArcturionTech/cross-harness-canon)
**Write your agent instructions once.**

Generates `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `HERMES.md` and `ANTIGRAVITY.md` from one source, and a `--check` mode fails CI the moment any file drifts.

- **Stack:** Python (standard library, one file) · GitHub Actions

### 7 · [ArcturionGovernance](https://github.com/ArcturionTechnologies/arcturion-governance)
**Keeping a shared agent workspace honest.**

Five tools: an auto-fixer that only makes changes it can undo, a drift sentinel, a weekly agent scorecard, a decision journal and a second-opinion advisor.

- **Stack:** Python (standard library only) · GitHub Actions

## ◾ More public builds

Also open source, all MIT-licensed:

| Area | Projects |
| :-- | :-- |
| **Memory and knowledge** | [arcturion-memory](https://github.com/ArcturionTechnologies/arcturion-memory) audits, dedupes and searches Markdown agent memory · [arcturion-wikilink-tools](https://github.com/ArcturionTechnologies/arcturion-wikilink-tools) maintains links and folder indexes in a vault · [arcturion-research](https://github.com/ArcturionTechnologies/arcturion-research) routes research queries across sources |
| **Agent behavior and governance** | [arcturion-decision-router](https://github.com/ArcturionTechnologies/arcturion-decision-router) rules first, optional model advice, a receipt for every answer · [arcturion-flywheel](https://github.com/ArcturionTechnologies/arcturion-flywheel) turns corrections into eval cases · [arcturion-grounding-gates](https://github.com/ArcturionTechnologies/arcturion-grounding-gates) verification hooks · [agent-behavior-hooks](https://github.com/Robert-ArcturionTech/agent-behavior-hooks) Claude Code hooks · [arcturion-skill-sync](https://github.com/ArcturionTechnologies/arcturion-skill-sync) one skill folder across Claude Code, Codex and Hermes · [harness-neutrality](https://github.com/ArcturionTechnologies/harness-neutrality) instruction files from one configuration · [arcturion-gate](https://github.com/ArcturionTechnologies/arcturion-gate) experimental credential-use workflows |
| **Operations** | [llm-cost-meter](https://github.com/Robert-ArcturionTech/llm-cost-meter) weekly cost and latency per agent and model · [arcturion-reach](https://github.com/ArcturionTechnologies/arcturion-reach) a local mailbox between agent sessions · [arcturion-workflows](https://github.com/ArcturionTechnologies/arcturion-workflows) n8n workflows as JSON and code |
| **Native and MCP** | [spotify-mcp](https://github.com/Robert-ArcturionTech/spotify-mcp) Spotify over MCP · [arcturion-images](https://github.com/ArcturionTechnologies/arcturion-images) a macOS media catalog in Swift |

The production systems behind these (the live memory, the agent team, the apps) stay private because they hold my own data. The public repos are open-source editions of the same tooling.

## ◾ Design and creative direction

- **Brand systems.** Brand bibles for a family of brands, each with its own palette, type, logo rules and writing voice.
- **Web design.** [arcturiongroup.com](https://arcturiongroup.com) and [arcturionshop.com](https://arcturionshop.com), designed and directed by me, built with AI coding agents.
- **AI content.** Image, video and voice work directed from brief to finished piece, with ChatGPT image generation, Grok Imagine, Canva AI, fal.ai, Google Veo, Seedance, Google Flow and ElevenLabs.

## ◾ Stack

<img src="https://img.shields.io/badge/Python-1B1F23?style=flat-square&logo=python&logoColor=A8C0CC&labelColor=1B1F23&color=3E4850" alt="Python">
<img src="https://img.shields.io/badge/Swift-1B1F23?style=flat-square&logo=swift&logoColor=A8C0CC&labelColor=1B1F23&color=3E4850" alt="Swift">
<img src="https://img.shields.io/badge/SQLite-1B1F23?style=flat-square&logo=sqlite&logoColor=A8C0CC&labelColor=1B1F23&color=3E4850" alt="SQLite">
<img src="https://img.shields.io/badge/MCP-1B1F23?style=flat-square&labelColor=1B1F23&color=3E4850" alt="MCP">
<img src="https://img.shields.io/badge/JavaScript-1B1F23?style=flat-square&logo=javascript&logoColor=A8C0CC&labelColor=1B1F23&color=3E4850" alt="JavaScript">
<img src="https://img.shields.io/badge/HTML-1B1F23?style=flat-square&logo=html5&logoColor=A8C0CC&labelColor=1B1F23&color=3E4850" alt="HTML">
<img src="https://img.shields.io/badge/Shell-1B1F23?style=flat-square&logo=gnubash&logoColor=A8C0CC&labelColor=1B1F23&color=3E4850" alt="Shell">
<img src="https://img.shields.io/badge/GitHub%20Actions-1B1F23?style=flat-square&logo=githubactions&logoColor=A8C0CC&labelColor=1B1F23&color=3E4850" alt="GitHub Actions">
<img src="https://img.shields.io/badge/n8n-1B1F23?style=flat-square&logo=n8n&logoColor=A8C0CC&labelColor=1B1F23&color=3E4850" alt="n8n">

**AI coding tools I direct:** Claude Code · Codex · Cursor · Gemini CLI · Hermes · Antigravity · Grok · ChatGPT

## ◾ Say hello

- Website: [arcturiongroup.com](https://arcturiongroup.com/)
- LinkedIn: [robertlingoes](https://www.linkedin.com/in/robertlingoes/)
- Arcturion Technologies: [github.com/ArcturionTechnologies](https://github.com/ArcturionTechnologies)
