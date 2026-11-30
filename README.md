## Project Perseverance

**A local-first visual workflow studio for building, running, and supervising business automation.**

Project Perseverance is a prototype platform for turning a business problem into an executable workflow — and then watching that workflow reason, verify, recover, and report. Instead of treating automation as a pile of prompts or brittle scripts, it represents each process as a **typed dependency graph**: every step has a contract, every branch is explicit, every run produces an audit trail, and failure recovery is part of the design rather than an afterthought.

The core flow is:

```text
Business problem
      ↓
AI planning agent
      ↓
Data processing
      ↓
Verification agent ── fail ──→ Recovery agent
      ↓ pass                            ↓
Report generator ←──────────────────────┘
      ↓
Persistent business memory
      ↓
Executive report
```

### What it does

Users assemble workflows on a drag-and-drop canvas using 15 node types: triggers, AI models, AI agents, data processing, memory, decisions, sandboxed code, file operations, research, loops, testing and verification, error recovery, human approvals, analytics, and report outputs.

The workflow then runs as a validated graph. Before execution, the runtime rejects cycles, duplicate edges, dangling references, and invalid connections. During execution, it follows only the branches activated by upstream decisions, retries failed nodes according to their policies, marks unreachable nodes as skipped, and streams a live execution log.

The seeded demo workflow analyzes a month of business expenses. It processes 25 transactions across 8 categories, calculates **$15,020.12** in total spend, identifies **$1,361.17** in monthly savings opportunities, annualizes that to **$16,334.04**, verifies the evidence, and produces an executive Markdown report.

### What it is capable of

- **Visual workflow design** — drag-and-drop canvas, typed ports, branch handles such as `pass`/`fail`, `approved`/`rejected`, and `recovered`/`escalate`, plus undo/redo, autosave, templates, and an edge inspector.
- **Validated execution** — a real dependency-graph runtime with retries, branch routing, skipped-node tracking, cancellation, and persisted run history.
- **AI-assisted planning** — with Ollama and `qwen2.5:7b`, planning agents return structured JSON containing an evidence-led analysis, concrete steps, and a confidence score. If the model is unavailable or returns invalid output, a deterministic plan is used instead.
- **AI-written report commentary** — report agents receive audited metrics and recommendations, then add a clearly labelled commentary section. The underlying numbers, verification results, and recommendations remain deterministic.
- **Verification and recovery** — testing nodes emit `pass` or `fail`; recovery nodes diagnose the failure and choose `recovered` or `escalate`, so a failed check can route to remediation instead of simply crashing the run.
- **Human-in-the-loop control** — approval nodes pause a run until a person approves or rejects it. The decision and note are recorded in the audit trail, and the HTTP server remains responsive while the worker waits.
- **Persistent business memory** — scoped memories (`business`, `finance`, `customer`, `operations`, `research`) are stored in SQLite and searched by token overlap. Memory and research nodes can read and write to the same store.
- **Reporting and analytics** — executive Markdown reports, structured metrics, chart-ready series, and controlled file output inside `data/files`.
- **AI Architect** — describe an outcome and industry, and the system assembles a validated workflow graph with a trigger, agents, research, verification, recovery, memory, and output.
- **A local REST API** — workflows, runs, events, approvals, memories, and architect requests are all available over HTTP, backed by SQLite.

### How the AI is used — and bounded

Perseverance is not an autonomous agent swarm. The graph, branch routing, verification gates, retries, recovery decisions, and approvals are Python logic. The local model performs **bounded single-turn work**: structured planning, research synthesis, direct model calls, and report commentary. It cannot rewrite the workflow, invent audited totals, or override a failed verification gate.

This is deliberate. The goal is automation that is genuinely AI-assisted but still inspectable, reproducible, and safe enough for a human to trust.

### What it is not

Project Perseverance is currently a **working local prototype (v0.7)**, not a production platform. It has no authentication, tenancy, TLS, or rate limiting. Data connectors are represented by a static sample ledger rather than live CRM or accounting integrations. Reports are Markdown, with analytics exposed as chart-ready data. The AI Architect is deterministic today; model-proposed graph generation is a future layer. SQLite and in-process background threads are appropriate for a desktop studio but would need a durable queue and workers for team deployment.

### Who it is for

It is best suited to people exploring what dependable business automation could look like: operations teams automating recurring analyses, builders prototyping approval-heavy processes, and anyone interested in workflow systems where the reasoning, evidence, and human checkpoints remain visible.

In one sentence: **Project Perseverance lets you design a business process as a graph, run it with bounded AI assistance, verify the result, recover from failure, and keep a human in control at the moments that matter.**

I can also adapt this into a shorter portfolio blurb, a README introduction, or a non-technical pitch if you have a specific audience in mind.
