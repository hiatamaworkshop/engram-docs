# Predictive Inference — Emotion-Driven Foresight

> A third kind of information delivery. Not search. Not recommendation. The receptor notices that an agent is stuck and looks for relevant knowledge before anyone asks.

## Overview

The receptor watches the agent's tool calls, maintains an emotion vector, and fires signals when it crosses adaptive thresholds. A spike in frustration or seeking, while the agent is exploring or stuck, triggers the **Future Probe**: a background search whose results appear in a later engram tool response. No LLM is involved at any step.

Detection is described in [Receptor Architecture](./receptor-architecture). This page covers what happens after a signal fires.

## Two-Stage Architecture

### Stage 1: Implicit Accumulation

```
Tool call hooks (all actions)
  → Normalize → detect turning points
  → Embed a short behavioral label → store in an action log
```

- Hooks fire on every tool call. Selection is the system's job, not the agent's
- The action log records *where the agent has been*, as vectors. Its labels describe behavior ("editing, deep work, …"), not content, so it is used as a position and never shown as a result

### Stage 2: Predictive Probe

```
frustration / seeking spike
  │
  ├─ [1] Failure recall      — what does the latest error look like?
  │       0 or 1 knowledge node about the same problem
  │
  ├─ [2] Centroid search     — where has the agent been working?
  │       local knowledge near the recent action centroid
  │
  └─ [3] Facade lookup       — optional, only when configured
          shared knowledge from Sphere
```

## Failure Recall

The centroid of recent actions carries almost no content, so it rarely lands near the knowledge that would help with a specific error. Failure recall goes at the error directly.

When a tool call fails, the receptor keeps the error text and the failed command in memory. If the probe fires within ten minutes, it looks for one stored node about the same problem:

1. **Gate by rare identifiers** — A node is a candidate only if it shares at least two rare words with the failure, at least one of them an identifier from the error itself (an exception name, an encoding, a parameter name). Words that appear in many nodes do not count.
2. **Order by similarity** — Embedding distance ranks the candidates. It does not select them: on its own, no similarity threshold separates relevant from irrelevant matches.
3. **Return one or nothing** — Candidates below a similarity floor are dropped.

Only knowledge is searched: auto-recorded commit subjects and system conventions are excluded.

**Privacy boundary**: error text can contain secrets. It stays in memory and is sent only to the local gateway's embedding endpoint. It is never written to a file, the action log, or Sphere.

## Centroid Search

```
recent action-log entries (newest first)
  │
  ▼ split into two windows (size adapts to emotion intensity)
centroid_new ─── centroid_old
  │
  └── Δv = new − old   (direction of movement, used for filtering)
  │
  ▼ search at centroid_new
  │     triggerStrength = emotion intensity × 0.6 + entropy × 0.4
  │     similarity threshold rises with triggerStrength: 0.45 → 0.55
  │
  ▼ adjust each score by a bounded amount (at most ±0.1)
  │     movement alignment · emotion proximity · tag hints
  │
  └── return up to 5 results, or only 1 under high frustration
```

Three choices matter here:

- **No linear extrapolation.** Embedding space is not linear, so a projected future position is unreliable. The probe searches where the agent *is* and uses the direction only to adjust ranking.
- **Stronger triggers search narrower.** A frustrated agent is the easiest to mislead with a loosely related hit, so a stronger trigger admits only closer candidates.
- **Adjustments add, never multiply.** A weak match cannot overtake a strong one on tags alone.

Each node is shown at most once per watch session.

## Trigger Design

A signal is not a single number. It carries the axis that fired, its intensity, and the agent's state, and an external rule file decides what to do with it:

```
Emotion Engine → FireSignal (kind, intensity, state)
                      ↓
              receptor-rules.json (interpretation rules)
                      ↓
              method + delivery mode
```

| Mode | What the agent sees |
|---|---|
| **auto** | The method runs immediately |
| **notify** | A short recommendation in the next engram response |
| **background** | Work runs silently; results are queued or logged |

The Future Probe runs in the background. Its results reach only the [priority project](./receptor-architecture#projects-and-priority).

### Fire-Through Design

**Signals fire through. Suppression happens in the interpretation layer.** The one exception is the flow gate, which silences everything while work is going well — and which does not apply while the agent is stuck or looping on failures, because a run of failures is not flow.

If neurons suppressed themselves by raising thresholds, the interpretation layer would never see the signal. Keeping detection and response separate mirrors the immune system: antigens are always recognized; "not responding" is a decision made after recognition.

## Designed, Not Built

The original design went further than the current probe: build a small simulation world from accumulated data, inject the current problem, run several rounds, and classify responses as already known, related but novel, or irrelevant. That stage is not implemented. It depended on a separate simulation engine that has since been removed from engram, and a single similarity search returns the same answer however often it is repeated.

## What This Is Not

- **Not RAG** — RAG retrieves on an explicit query. This retrieves on behavioral signals, before a query is made
- **Not recommendation** — Recommendations assume the agent knows what domain it is in. This starts from the observation *that something is wrong*
- **Not model improvement** — Better models make better decisions with the information they have. This is about which information is in front of them
