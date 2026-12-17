# Roadmap — Clavigr

> Living document. Each milestone is validated or adjusted before moving on.
> Guiding principle: each phase produces a **testable proof** the next phase can consume.

## Two paths
- **Community path**: $0, volunteers + AI. Long duration, high uncertainty.
- **Accelerated path**: freelancers/studio paid for schedule. Indicative costs.

## Overview
| Phase | Name | Community | Accelerated | Team |
|---|---|---|---|---|
| 0 | Foundations | $0 · 2–4 wk | $0 · 2–4 wk | Clavigr + AI |
| 1 | Greybox | $0 · 2–6 mo | $2–6k · 2–6 wk | 1 backend dev |
| 2 | 2D MVP | $0 · 3–6 mo | $10–30k · 1–2 mo | 1–2 devs |
| 3 | Arsenal & post-exploit | $0 · 3–6 mo | $10–30k · 1–2 mo | + 1 security dev |
| 4 | 3D lookdev UE5 | rare without budget | $15–40k · 2–3 mo | 2–3 seniors |
| 5 | Vertical slice | — | $150–800k · 6–12 mo | Studio 5–8 |
| 6 | Streamed megacity | — | years | Studio |

## Phase 0 — Foundations (2–4 weeks)
Goal: public infrastructure to attract first contributors.
- 0.1 Public GitHub repo
- 0.2 Visual demo (`demo_darknet_v2.html` + GIF/video)
- 0.3 Protocol spec (`docs/protocol/*.schema.json`)
- 0.4 Published roadmap
- 0.5 Security charter
- 0.6 Community (Discord + pinned message)
Exit: a developer understands the project in 10 minutes and knows the first issue to take.

## Phase 1 — Greybox (prove the loop)
Goal: prove `state → LLM → action → validation → journal` before any asset.
- 1.1 Test scan JSON
- 1.2 Minimal orchestrator
- 1.3 Minimal tool list (8 tools)
- 1.4 Test 2D viewer
- 1.5 Approval queue
- 1.6 Structured journal
Exit: 2 min demo, 20 recon actions + 1 gated action on a simulated target.
Go/no-go: if the loop does not work, revise tools/model/architecture.

## Phase 2 — 2D MVP
- 2.1 WebSocket/gRPC protocol
- 2.2 Full 2D viewer (iso city, districts, doors, cables, fog, day/night)
- 2.3 Supervisor/Director
- 2.4 Public OSINT
- 2.5 2D evidence wall
- 2.6 OPSEC profile
- 2.7 Basic darknet
- 2.8 Inferred detection
Exit: public demo runs 7+ min with real events from the backend.
Go/no-go: if 2D does not make you want to play, revise game design.

## Phase 3 — Arsenal & post-exploitation
- 3.1 Arsenal base (20 tools)
- 3.2 Hash/signature verification
- 3.3 Installation gate (8 fields)
- 3.4 Post-exploit levels 0–5
- 3.5 Screen capture (level 6)
- 3.6 Exfiltration (4 modes)
- 3.7 Android targets
- 3.8 Cleanup
Exit: install with gate, screen capture, exfil 500 MB, cleanup — logged and exportable.
Go/no-go: if gates/arsenal are not safe, do not start 3D.

## Phase 4 — UE5 3D lookdev
- 4.1 UE5 greybox
- 4.2 PCG pipeline
- 4.3 5 building templates
- 4.4 Lumen + Nanite + cyber VFX layer (point-cloud/particles per art-direction)
- 4.5 Protocol → UE5
- 4.6 30 s scene (district + FPV ground)
- 4.7 Supervisor/Director camera
Exit: a 30 s scene combining a solid tactical district with a readable cyber VFX moment.
Go/no-go: if rendering does not reach the level, iterate lighting or adjust art direction.

## Phase 5 — Vertical slice
- 5.1 District generator
- 5.2 Autonomous 3D agent
- 5.3 Safehouse state 1
- 5.4 Full contract
- 5.5 3D darknet
- 5.6 Wallet
- 5.7 3D arsenal
- 5.8 3D detection/response
Exit: 20 min demo playable by a third party with full contract + exported report.

## Phase 6 — Streamed megacity
6.1 Full PCG · 6.2 Red team multiplayer · 6.3 Blue team mode · 6.4 Campaigns · 6.5 Community arsenal · 6.6 Sovereign range mode.

## Dependencies
Phase 0 → 1 → 2 → 3 → 4 → 5 → 6.

## Out of roadmap
Multiplayer after Phase 5; blue team after Phase 6.1; real blockchain never; real transactions never; non-consenting targets never; LLM code/binary generation never.

## Immediate next action
Phase 0: create repo, publish docs/schemas/demo, create Discord.
