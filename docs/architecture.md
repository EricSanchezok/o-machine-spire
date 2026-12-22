# Architecture

This document is the ordered map of the repository: composition, modules, seams, and extension points. Read it before changing structure. Per-module detail lives in the owning module's own documentation; durable decision rationale lives in [docs/decisions/](../docs/decisions/).

## Overview

`o-machine-spire` pairs a cloud-authoritative O-Machine extension (`om-ext/1`) with a thin, cross-platform Slay the Spire 2 game mod (Godot 4.5 / C# .NET 9) designed specifically for turn-based deep reasoning, co-op companionship, and cross-device play.

Unlike high-frequency real-time embodiment (which optimizes for continuous motor control and video streams), Slay the Spire 2 has a compact, exact, fully observable discrete state space and a small discrete action space. The architecture optimizes for deep System-2 decision quality, clean turn-boundary context projection, deterministic micro-batch action execution, and zero-friction player installation.

## Repository layout

Current governance and documentation roots:

```text
o-machine-spire/
├── AGENTS.md           # Standing repository rules and governance skill router
├── CLAUDE.md           # Agent entry import (`@AGENTS.md`)
├── docs/               # Architecture, development workflow, testing policy, specs, ADRs, postmortems
├── scripts/            # Deterministic governance verification gates (`run-gates.mjs`)
├── .agents/skills/     # Resident `repo-review`, `repo-decisions`, and `repo-governance` skills
└── .github/            # CI workflow and PR/issue templates
```

Planned implementation zones (created on demand from Approved specs in [docs/specs/](../docs/specs/), never as empty placeholder directories):

- `protocol/` — language-agnostic `om-spire/1` reverse-WebSocket wire contract, JSON Schemas, and recorded game-state golden fixtures shared by the Rust extension and C# mod.
- `extension/` — standalone `om-ext/1` Rust extension (`oms-ext-spire` daemon + `om-spire` companion CLI) running on `oms`: reverse-WebSocket host + Bearer token authentication, compact full-state `BeforeInfer` (`Zone 3A`) projector, event-driven `bot.talk` wakeup coordinator, Agent-Native Bot capability group with deterministic micro-batch interruption on information reveal, `SignalTopic::Stream` thinking-activity sideband, gameplay mode switching (`coop`, `advisor`, `autopilot`), and run trace recorder/replayer.
- `mod/` — thin cross-platform Slay the Spire 2 C# (.NET 9) mod: reads exact in-game state, executes atomic/micro-batch actions, pushes decision-point events, renders live in-game thinking bubbles, and connects outbound over WSS with a pairing token (no secondary desktop executable required).

## Architectural seams and boundaries

1. **Thin Mod / Cloud-Authoritative Extension (`om-spire/1` Reverse WebSocket)**: The game mod owns only engine hooks, local action execution, visual status indicators, and outbound WSS transport. All O-Machine `om-ext/1` wiring, prompt/tool surface design, `Zone 3A` state formatting, wakeup policy, operator CLI, and run replay live in `extension/` so AI behavior upgrades without reinstalling the game mod.
2. **Ephemeral `Zone 3A` Turn Projection + Intra-Turn Action Deltas**: At each decision wakeup, `BeforeInfer` injects the compact full game state into O-Machine's ephemeral `Zone 3A` dynamic slot (preventing stale board states from accumulating across a 50-floor run). Within a turn, action tools execute deterministic sequences, pause immediately on newly revealed information (draw, discovery, selection prompts), and return fresh state deltas for KV-cache-friendly continuation.
3. **Proprietary Binary and Release Isolation**: Copyrighted Slay the Spire 2 assemblies (such as `sts2.dll`) are never committed to this repository. The Rust extension builds and packages independently via O-Machine's `om-ext/1` bundle workflow; the C# mod compiles against local game assemblies or minimal reference stubs and ships on its own cadence (e.g. Steam Workshop and GitHub Release assets) to track Early Access patches without blocking core extension releases.

## Conventions

- New behavior goes on documented extension points; a decision record is required when a core-flow change chooses among meaningful alternatives.
- Explicit > implicit at boundaries: defaulting is an explicit step in the owning implementation, never a hidden fallback.
- Registrations are effects: every contribution goes through the owning registry and returns a disposer.
- Opaque cross-boundary identifiers are branded types, never bare strings.

## Change procedure

1. Trace the current owners of the flow you change.
2. For a risk-boundary change, obtain an Approved spec in [docs/specs/](../docs/specs/).
3. Record durable design choices in [docs/decisions/](../docs/decisions/) when genuine alternatives exist.
4. Update this document and the owning module docs in the same change.
5. Run the gates; add the smallest sufficient evidence for the behavior and risk, not tests for line count.
