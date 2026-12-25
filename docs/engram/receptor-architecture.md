# Receptor Architecture

> The receptor is engram's sensory layer — a passive observer that translates agent behavior into emotion signals without interfering with the agent's work.

## Input: What the Receptor Observes

The receptor watches **tool calls** — the atomic actions an AI agent performs — plus the boundaries of each turn and the user's prompts, delivered by the client's hooks. Failed tool calls arrive through their own hook. It does not parse code or consume LLM tokens.

The watch starts by default when the MCP server launches. `ENGRAM_WATCH=off` keeps it stopped until `engram_watch start`.

## Projects and Priority

Several agent sessions can run on one machine. One MCP server instance — the primary — receives every session's events, names each event's project from its working directory, and keeps a **separate receptor state per project**. One project's failures never move another project's emotion vector.

Output is split in two:

| | Which projects |
|---|---|
| **Recording** (logs, heatmap files) | All, each under its own project id |
| **Presentation** (signals shown to the agent) | Only the **priority project** |

The priority project is the primary's own by default and can be chosen with `engram_watch priority`. When it has had no events for 30 minutes, the next prompt from another project moves the priority there, so a choice does not outlive the work it was made for. Sessions running in parallel do not flip it back and forth.

If the primary exits, another running instance takes over within seconds and resumes the options and priority of the last explicit start.

### Normalizer — Framework Independence

Raw tool names are translated into 7 normalized actions. Everything downstream is framework-agnostic.

| Tool (Claude Code) | Normalized Action |
|---|---|
| Read | `file_read` |
| Edit, Write, MultiEdit, NotebookEdit | `file_edit` |
| Grep, Glob | `search` |
| Bash, PowerShell | `shell_exec` |
| Agent | `delegation` |
| engram_pull | `memory_read` |
| engram_pull, engram_ls | `memory_read` |
| engram_push, engram_flag | `memory_write` |

Result classification:
- a failed tool call, or `shell_exec` with a nonzero exit → `failure`
- `search` with zero results, `shell_exec` with no output → `empty`
- `shell_exec` stopped by the user → `interrupted` (not a failure)
- everything else → `success`

**Design intent**: Swap the normalizer mapping to support Cursor, custom agents, or any tool-calling framework. The emotion engine never changes.

## Commander — Time-Window Behavioral Analysis

Events are collected into overlapping time windows:

| Window | Duration | Purpose |
|---|---|---|
| Short | 5 min | Spike detection — sudden behavioral shifts |
| Medium | 30 min | Trend detection — sustained patterns |
| Meta | Full session | Statistics — total events, elapsed time |

From the action ratios within each window, the Commander classifies behavior into 6 patterns:

| Pattern | Heuristic | Meaning |
|---|---|---|
| `stagnation` | ≤ 3 events | Insufficient data |
| `wandering` | Read+Grep ≥ 70%, Edit = 0 | Searching without direction |
| `exploration` | Read+Grep ≥ 60%, Edit ≤ 10% | Investigating, not yet acting |
| `implementation` | Edit+Bash ≥ 50% | Writing and executing code |
| `trial_error` | Edit↔Bash alternation ≥ 3 with > 40% shell failures, or ≥ 3 shell failures at > 50% | Edit → run → fail loop, or retrying without editing |
| `delegation` | Agent ≥ 30% | Delegating to sub-agents |

The **delta between windows** carries the strongest signal. A medium-term exploration pattern shifting to short-term trial_error means: "found something but it's not working."

## Emotion Engine — 5-Axis Vector

Each event updates a 5-axis emotion vector. Values accumulate through impulses and decay exponentially with per-axis half-lives.

| Axis | Polarity | Primary Inputs | Meaning |
|---|---|---|---|
| **frustration** | negative | Edit↔Bash alternation × fail rate, trial_error pattern | Stuck. Can't find the solution |
| **seeking** | signed | Empty searches and sustained wandering push it down; productive searches push it up | Curiosity (positive) or a knowledge gap (negative) |
| **confidence** | positive | Implementation pattern + low fail rate, successful edits | Hypothesis confirmed |
| **fatigue** | meta | Elapsed time, total event count | Cognitive load accumulation (monotonic) |
| **flow** | positive | Zero-failure implementation, confidence high + frustration low | Thought and action in harmony |

### Impulse-Decay Model

```
value[axis] = Σ impulses × exp(-(now - impulseTime) / halfLife)
```

Half-lives are tuned for real-world agent tempo (30-120s between events), not simulation speed:

| Axis | Half-Life |
|---|---|
| frustration | 3 min |
| seeking | 3.5 min |
| confidence | 2 min |
| fatigue | 10 min |
| flow | 3 min |

### Subjective Time Cap

Wall-clock time includes user typing and LLM inference — time when the agent is dormant. A cap (`INTER_TURN_CAP_MS = 30s`) limits effective elapsed time to prevent artificial decay during agent inactivity.

```
dt < 30s      → effectiveDt = dt       (intra-turn: agent active)
30s < dt < 3m → effectiveDt = 30s      (inter-turn: capped)
dt > 3m       → effectiveDt = 0        (frozen: session interrupted)
```

**Principle**: Decay operates on the agent's *subjective* time, not wall-clock time.

## Neuron Triangle — Three-Layer Firing Model

Inspired by a [bio-inspired audio suppressor](https://github.com/) that uses the same three-layer architecture for real-time audio processing. The same principles apply to behavioral pattern detection.

```
     [A] Flow Gate
     ┌────────┐
     │ flow   │  flow fires → ALL other signals suppressed
     │ ≥ thr? │  (does not apply while stuck or in trial_error)
     └────┬───┘
          │ only if the gate is open
          ▼
     [B] Emotion Engine
     ┌──────────────────┐
     │ 5-axis emotion   │  dynamic thresholds:
     │ shouldFire(axis) │  threshold = EMA baseline + offset + C.fieldAdjustment
     │ hold/release     │  hold: 3 consecutive sub-threshold events to release
     └────────┬─────────┘
              │ FireSignal[]
              ▼
     [C] Meta Neuron
     ┌──────────────────┐
     │ FIFO buffer (20) │  observes B's dominant firing axis
     │ hit rates        │  derives agent state from patterns
     │ field emission   │  writes to AmbientEstimator.fieldAdjustment
     └─────────────────┘  B's thresholds shift — B doesn't know why
```

### A: Flow Gate (Hard Neuron)

Detects flow and suppresses all interventions: when the agent is productive, the system stays silent.

The gate yields in one case. A long run of failures can look busy and rhythmic enough to register as flow, which would silence the system exactly when it is needed. So the gate is not applied while the agent is stuck or in trial and error, and signals held back by the gate still pull the flow level down.

### B: Emotion Engine (Soft Neuron)

Fires signals when emotion axes exceed dynamic thresholds. The threshold adapts:

```
effectiveThreshold(axis) = EMA_baseline + offset + fieldAdjustment
                           clamped to [0.25, 0.85]
```

| Component | Meaning | Speed |
|---|---|---|
| EMA baseline | "Normal level for this agent" | Slow (TC = 10 min) |
| offset | "How far from normal to trigger" | Fixed per axis |
| fieldAdjustment | C's emitted field | Medium (±0.03/event) |

**Hold/Release** prevents signal flapping: once fired, a signal stays active until the value drops below threshold for 3 consecutive events.

**Compound signals**: When frustration and seeking fire simultaneously — "can't find the solution AND don't have the knowledge" — a compound signal fires. This is the most dangerous state and triggers the highest-priority interventions.

### C: Meta Neuron

Observes B's firing history (FIFO buffer of 20 entries) and derives **agent state**:

| State | Conditions |
|---|---|
| `idle` | Silence gate active (no events for 3 min) |
| `delegating` | delegation pattern dominant |
| `stuck` | High frustration + trial_error |
| `deep_work` | High flow + implementation |
| `exploring` | everything else |

C's only output is **field emission** — gradual, bounded adjustments to B's thresholds:

- **deep_work**: raise the frustration threshold → don't interrupt concentration
- **stuck**: lower the frustration threshold → detect escalation sooner
- **Sustained confidence**: raise the confidence threshold so it cannot saturate, and lower the flow threshold so flow is easier to enter
- **Otherwise**: adjustments decay back to neutral

C never directly fires signals. It changes the landscape that B operates in. This is **field coupling** — indirect modulation through shared state, not command-and-control.

## AmbientEstimator — Shared Baseline

An independent entity that tracks "what's normal for this agent" via exponential moving average:

```
alpha = 1 - exp(-dt / timeConstant)
ema[axis] += alpha * (value - ema[axis])
```

- **Time constant**: 10 minutes — stable enough to ignore transients, responsive enough to track real shifts
- **Silence gate**: 3 minutes without events → freeze EMA → reseed on next event (prevents dormant pollution)
- **Heatmap shift reset**: When PathHeatmap detects the agent switched context (>50% hot paths changed), reset baseline to prevent stale adaptation

## PathHeatmap — File Access Topology

Records file access in a tree structure, segmented by path components:

```
src/ (41)
├── loader/ (27)          ← hot branch = work center
│   ├── feed-instance.ts (15)
│   └── isolated-runner.ts (12)
├── output/ (8)
└── config/ (6)
```

### Multi-Index Extension

Each leaf node carries 6 dimensions (see [Shadow Index](./shadow-index)):

| Axis | Source | Purpose |
|---|---|---|
| `count` | All events | Access frequency |
| `totalOpened` | file_read | Agent's attention |
| `totalModified` | file_edit | File's importance |
| `lastModified` | fs.stat | Filesystem truth |
| `lastAccess` | Event timestamp | Decay basis |
| `lastTouchedState` | Meta neuron | Cognitive freshness |

### Context Shift Detection

`detectShift()` compares previous and current top paths. When >50% change, it signals:
1. a push down on `seeking` in the emotion engine (the agent is in new territory)
2. `AmbientEstimator.reset()` to prevent stale baselines

## Interpretation Layer — Passive Receptor

FireSignals from B are not actions — they're raw detections. The **interpretation layer** decides what to do:

```
FireSignal[] → Passive Receptor
  │
  ├── [1] Flow gate check — flow_active? → suppress all, return
  │
  ├── [2] Score each method from receptor-rules.json:
  │        score = signalMatch × stateMatch × intensity
  │              × sensitivity × (1 + learnedDelta) × recencyDecay
  │
  ├── [3] Filter: score > FIRE_THRESHOLD (0.15)
  │
  └── [4] Dispatch by delivery mode:
           ├── auto       → execute immediately
           ├── notify     → surface to agent via hotmemo
           └── background → silent execution (file, engram, log)
```

### Declarative Method Definitions

All response behaviors are defined in `receptor-rules.json` — no hardcoded if-then chains:

| Method | What it does | Trigger | Mode |
|---|---|---|---|
| `engram_probe` / `engram_probe_light` | search stored knowledge | frustration and seeking spikes | auto |
| `future_probe` | [predictive knowledge supply](/engram/predictive-inference) | frustration or seeking spike | background |
| `frustration_alert` | suggest changing approach | frustration spike | notify |
| `fatigue_warning` | suggest a checkpoint | fatigue rising | notify |
| `engram_push_reminder` | suggest saving findings | sustained confidence | notify |
| `path_suggest` | list related paths | seeking spike | auto |
| `context_snapshot` | persist context | sustained confidence in deep work | auto |
| `action_logger` | record turning points | any signal | background |

Negative triggers (frustration, seeking) → search and alert.
Positive triggers (confidence) → preserve and record.

### learnedDelta — Self-Calibration

Per-axis calibration values (±0.30) that adjust interpretation sensitivity without modifying the neuron's internal state:

```
score × (1 + δ[axis])
```

The delta has two sources, kept apart: a **calibrated** base computed by developers from scenarios, and a **learned** residual that the opt-in `learn` mode adjusts from how often each axis fired during a session.

**Principle**: The sensor (B neuron) stays pure. Calibration adjusts the *interpretation* of readings, not the instrument itself. Same principle as Sphere's `effective = base × (1 + δ)`.

## Persona System — Perceptual Continuity

The receptor starts from zero each session. The Persona system (opt-in) fixes this by distilling successful sessions into a **perceptual lens** — an emotion baseline and field adjustments — and restoring it at session start.

Personas are not prompts or fine-tuning. They swap the receptor's initial conditions: which signals feel normal, which feel urgent. The ambient EMA naturally overwrites these seeds as new events arrive.

→ [Persona System](/engram/persona) for the full design.