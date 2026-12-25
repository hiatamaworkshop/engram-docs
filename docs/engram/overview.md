# Engram — Immune System for AI Agents

<small>Designed by Hiatama Workshop · hiatamaworkshop@gmail.com</small>

## What Engram Is

Engram is cross-session memory and behavioral intelligence for AI agents. It provides three things no other system offers together:

1. **Metabolic knowledge persistence** — Knowledge that is used survives. Knowledge that isn't, dies.
2. **Real-time behavior monitoring** — A passive sensory layer that watches what the agent does without consuming LLM inference.
3. **Predictive knowledge supply** — The system anticipates what the agent will need before it asks.

No external APIs. No LLM token cost. Fully local. Two Docker containers.

> Born from the [Sphere](https://github.com/hiatamaworkshop) project's philosophy: information has its own ecology.

## Architecture

```
┌───────────────────────────────────────────────────┐
│  AI Agent (Claude Code / any MCP client)           │
│    pull · push · flag · ls · status · watch        │
└──────────────────┬────────────────────────────────┘
                   │ MCP (stdio)
┌──────────────────▼────────────────────────────────┐
│  MCP Server                                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────┐ │
│  │  5 tools │  │ Hot Memo │  │    Receptor       │ │
│  │  + watch │  │ (session │  │ (behavior signal  │ │
│  │          │  │  context)│  │  pipeline)        │ │
│  └──────────┘  └──────────┘  └──────────────────┘ │
└──────────────────┬────────────────────────────────┘
                   │ HTTP
┌──────────────────▼────────────────────────────────┐
│  Gateway                              Docker :3100 │
│  ┌──────────┐  ┌───────────┐  ┌────────────────┐  │
│  │   Gate   │  │ Embedding │  │   Digestor     │  │
│  │(validate)│  │(MiniLM-L6)│  │ (10min batch)  │  │
│  └──────────┘  └───────────┘  └────────────────┘  │
│  MCP endpoint /mcp (Streamable HTTP, remote)      │
└──────────────────┬────────────────────────────────┘
                   │ REST
┌──────────────────▼────────────────────────────────┐
│  Qdrant                               Docker :6333 │
│  Vector search + payload storage + persistence     │
└───────────────────────────────────────────────────┘
```

## Core: Metabolic Knowledge

### The Problem with Accumulation

Every other memory system for AI agents is an accumulator. Push knowledge in, search it later, never delete. The store grows until it's too noisy to be useful.

Engram takes the opposite approach: **forgetting is the feature**. Nodes have a lifecycle. Unused knowledge decays and dies. Frequently recalled knowledge is promoted and persists. The system metabolizes information the same way biological organisms metabolize nutrients — extract value, discard waste.

### Node Lifecycle

Two states. No intermediate. Knowledge either proves its value or expires.

```
engram_push → [recent, weight:0, TTL:6h]
                    │
        ┌───────────┼───────────┐
   recall hit    no recall   engram_flag
   weight +0.35  TTL decays   weight -2/-3
        │           │           │
        ▼           ▼           ▼
   [promoted]    [expired]   [demoted]
   → fixed       deleted     → recent
```

The Digestor runs every 10 minutes: decay weights, tick TTL, promote, expire. Inactive projects hibernate (TTL frozen — knowledge doesn't rot while you're away).

Even `fixed` nodes aren't truly permanent. They decay with a 60-day half-life. If a fixed node goes ~100 days without a single recall hit, it's automatically demoted back to `recent` and re-enters the TTL cycle. No manual cleanup needed — **the metabolism handles it**.

### Density-Based Dynamic Metabolism

Fixed decay rates fail. A 6-hour TTL is too long for a quick session, too short for a month-long project. The solution comes from Sphere's original Digestor: **let the data density determine the pressure**.

```
density = nodeCount / timeSpan(hours)

Low density  (< 1 node/h)    → decay ×0.5 to ×1.0  (protect scarce knowledge)
Middle       (1–10 nodes/h)  → decay ×1.0 to ×2.0
High density (> 10 nodes/h)  → decay ×2.0 to ×3.0  (cull the flood)
```

No configuration needed. The system reads the density from existing node timestamps during each batch — no extra queries, no tracking files.

This naturally handles every project shape:
- **Short sprint**: few nodes / short span → moderate pressure
- **Long project, early**: few nodes / long span → nearly zero pressure
- **Long project, mature**: many nodes / long span → moderate pressure
- **Information explosion**: many nodes / short span → aggressive culling

### Sanitize Layer

On ingestion, a multi-phase pipeline runs without any LLM call:

1. **Gate** — Format validation (summary length, tag count, weight range)
2. **Granularity** — Reject overly long summaries (force the agent to split)
3. **Dedup** — Cosine similarity against existing nodes. ≥0.92 → merge (inherit hitCount, update summary)
4. **Normalize** — Lowercase tags, unify hyphenation

### Philosophy

**What dies, dies. What should remain, is kept by will.**

No probabilistic survival. No compression archives. Nodes either earn their place through use, or they expire. If something valuable is lost, re-push it — with fresher context. Engram covers short-to-medium term. Long-term persistence is the job of other layers (Persona distillation, Sphere collective knowledge).

## The Problem No One Else Is Solving

As AI agents become more capable, they make decisions faster — and become more vulnerable to what they *don't see*. An agent that finds a stale file via grep will confidently build on it, never knowing a newer replacement exists two directories away. **What isn't visible doesn't exist.**

The industry's response is to make models bigger, contexts longer, training better. All of these improve the *brain*. None of them address a structural gap: **no one is watching what the agent fails to look at**.

Biological organisms don't survive on brains alone. The immune system, endocrine system, and autonomic nervous system protect the body independently of conscious thought. AI agents have nothing equivalent — until now.

## Behavioral Intelligence Layer

On top of the knowledge metabolism, engram runs a **receptor** — a passive sensory layer that monitors agent behavior in real-time through tool call hooks.

```
Agent tool calls → Receptor
  ├── Normalizer     — framework-agnostic event translation
  ├── Commander      — time-window behavioral analysis (5min / 30min / session)
  ├── PathHeatmap    — multi-index file access topology
  ├── Emotion Engine — 5-axis emotion vector (frustration, seeking, confidence, fatigue, flow)
  ├── Neuron Triangle — A/B/C three-layer firing model
  └── Shadow Index   — pre-neuron staleness detection
        │
        ▼
  Interpretation Layer
  ├── receptor-rules.json — declarative method definitions
  ├── Scoring engine      — signal × state × intensity × learnedDelta
  └── Output Router       — hotmemo / engram / file / silent
```

### Key Design Principles

1. **No LLM inference in the monitoring path** — Pure signal processing. Heatmaps, decay functions, threshold comparisons.
2. **The agent doesn't have to cooperate** — Receptor observes tool call hooks. Signals surface only when genuinely needed.
3. **Separation of detection and interpretation** — The emotion engine fires signals. What to *do* about them is decided by a separate layer with declarative rules.
4. **Field coupling, not direct control** — The Meta neuron adjusts thresholds by emitting fields, not commands. Each layer is autonomous.
5. **Time decay as the universal weight** — No arbitrary coefficients. Exponential decay with configurable half-lives.

## Subsystems

### Receptor — Behavioral Observation

The receptor translates raw tool calls into normalized events, tracks behavioral patterns across time windows, and computes a 5-axis emotion vector. It is on by default, keeps a separate state for each project, and shows its signals to one **priority project** at a time.

A three-layer neuron model governs signal firing:
- **A (Flow Gate)**: When the agent is in flow, all interventions are suppressed — unless it is stuck or looping on failures.
- **B (Emotion Engine)**: Dynamic thresholds adapt to the agent's baseline via EMA.
- **C (Meta Neuron)**: Observes B's firing patterns and adjusts B's thresholds through field emission. Never fires directly.

→ [Receptor Architecture](./receptor-architecture)

### Shadow Index — Pre-Neuron Staleness Detection

A 6-axis HeatNode (access count, opened, modified, lastModified, lastAccess, lastTouchedState) with a 3-stage staleness detector that expands scope progressively: siblings → ancestors → cross-directory filename index.

Operates as a **pre-neuron monitor** — detecting states that would never trigger the neuron system because the neuron's inputs don't contain the missing information.

→ [Shadow Index](./shadow-index)

### Future Probe — Predictive Knowledge Supply

When frustration or seeking spikes, recalls knowledge about the latest tool failure, then searches near the agent's current behavioral position. No linear extrapolation — search at the centroid of recent actions, adjust the ranking by movement direction and emotion state.

Where Shadow Index validates *premises* (are you looking at the right files?), Future Probe validates *consequences* (will this lead where you think?). Together: a temporal safety net.

→ [Predictive Inference](./predictive-inference)

### Persona System — Perceptual Lens

Engram stores *what you know*. The Persona system stores *how you perceive* — an emotion baseline and threshold adjustments distilled from successful sessions.

A Persona is not a prompt, not fine-tuning, not RAG. It swaps the receptor's perceptual lens: which signals feel urgent, which feel normal. Lightweight, reversible, swappable on task transition.

### Prior Block — Session Experience Transfer

Prior Block carries a session's temporal experience as structured data — the time-series of emotional trajectory, state transitions, and knowledge references. Delivered once, early in the next session, it gives the agent episodic context without inference cost.

Three-part structure: Header (purpose) → Arc (journey) → Footer (outcome). Compact JSON arrays, not natural language. Footer includes hot file paths and method ranking from the receptor's PathHeatmap and Commander.

### Experience Package — Individual Continuity Unit

Persona (statistical fingerprint) + Prior Block (temporal trajectory) in one record: what is needed to reconstruct an AI individual's working state. It is written locally today and feeds the next session. Sharing it as a Sphere node, for cross-agent transfer, is planned.

| Layer | What it provides | Biological analogy |
|---|---|---|
| Engram (knowledge) | What you know | Declarative memory (hippocampus) |
| Prior Block | What you experienced | Episodic memory (hippocampus) |
| Persona | How you perceive | Perceptual calibration (sensory cortex) |
| Experience Package | The complete individual | Body + memory (organism) |
| Persona via Sphere | How the species perceives | Inherited instinct (genetics) |

→ [Persona & Experience Package](./persona)

### Data Cost Protocol — AI Native Data Format

If no human reads the data, there's no reason to write it in a human-readable format. DCP is the design discipline behind engram's compact data exchange: declare a schema once, write data by position, inline the schema with the payload. Applied across Prior Block, Experience Package, and instruction compilation — measured at **71% token savings** versus equivalent JSON. In the project's benchmark, DCP is 2.2x smaller than JSON and 2.7x smaller than natural language per record, with zero LLM cost for parsing.

→ [Data Cost Protocol](https://github.com/hiatamaworkshop/dcp-docs) (documented in its own repository)

## Why the Industry Won't Build This

The cost-benefit math doesn't work yet. An agent wastes 10 minutes on a stale file but still produces correct code — the output value exceeds the waste. "AI sometimes goes off track" is accepted as a limitation.

The real cost appears at scale. Autonomous agents traversing dozens of files with stale premises generate correction costs that grow nonlinearly. The agent believes it's succeeding — tests pass, types check, only the premises are wrong.

Framing this as "AI limitations" is the most dangerous outcome. It's not a limitation of the model. It's an **architectural absence** — missing monitoring infrastructure. A 10x context window still can't see files that weren't in the search results. A 10x parameter count still can't reason about what it hasn't observed.

Biology paid the cost of an immune system. Evolution kept it because organisms without one were eliminated by threats the brain couldn't perceive. When AI agents begin autonomously affecting production systems, the cost of unseen mistakes will justify this infrastructure. Until then, we build ahead.