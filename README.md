# Clavigr

> **Clavigr** — from Latin *Claviger*, "key-bearer". The agent carries the keys; the operator approves.

**Clavigr** is an LLM-driven operational cybersecurity platform with a **real-time 3D digital twin** in a modern tactical-game visual style. Targets are real. Tools are real. Impact is real. The 3D is not a game simulation: it is an **operational viewer**.

**Status**: design specification. Nothing is coded yet. This repository is a reference contract for contributors.

**License**: AGPL-3.0.

---

## What makes Clavigr unique

- **A real 3D world, not an abstract map.** A dense megacity representing the Internet: districts = subnets, towers = servers, doors = ports, roads = flows. Day and night. Fog of war. Cameras. Guards.
- **A dual visual language**: a solid tactical world (Delta Force-like) for clarity, overlaid with an organic **point-cloud / particle / bodycam / glitch VFX layer** for data, agent projection, scans, exfiltration, darknet, and detection. See [`docs/design/art-direction.md`](docs/design/art-direction.md).
- **Two postures**: *Supervisor* (drone view, journal, approval queue) and *Director* (ground level, direct action).
- **An autonomous, persistent agent**: lives in its safehouse, gears up, does OSINT in the city, maintains its evidence wall, manages its wallet. It keeps living when you are away.
- **The darknet as an underground layer**: tunnels, markets, archives, honeypots, 3-hop routing.
- **Gated post-exploitation**: observation → execution → installation → persistence → exfiltration (levels 0–7).
- **A living arsenal**: the agent receives, verifies (hash, signature, sandbox), stores, and uses software.
- **Visible OPSEC**: ground trail, heat gauge, pivoting cameras, patrols.
- **Detection is a measured deliverable**, not a game over.
- **Mobile targets (Android)**: personal nodes carried by NPCs, with gates and default blurring.

---

## What is real (and what is not)

| Real | Not real |
|---|---|
| Real pentest tools (nmap, nuclei, etc.) | Crypto transactions |
| Real targets within a signed scope | LLM-generated code or binaries |
| Real impact on targeted systems | Non-consenting targets |
| Tamper-proof, exportable journal | Ransomware, ransom demands |
| Hash and signature verification | Adding a tool to the arsenal without review |

**The signed scope is the only barrier** between the tool and a criminal offense. See [SECURITY.md](SECURITY.md).

---

## Architecture (four layers)
3D VIEWER (UE5) ← JSON events (WebSocket/gRPC)
ORCHESTRATOR ← tool calls (structured JSON)
LLM (local/trusted) ← decides, does not code
REAL TOOLS ← bounded to signed scope

- **The LLM decides; it does not act.** It chooses from a closed tool list; the skeleton validates, executes, logs.
- **The viewer never depends on the Core.** The event protocol is the contract.
- **Classic AI** handles routine behavior. The LLM is called at decision points.

Details: [`docs/protocol/`](docs/protocol/) and [`docs/design/art-direction.md`](docs/design/art-direction.md).

---

## Game modes

### Supervisor ↔ Director
- **Supervisor**: satellite/drone view (70–80°). The agent lives its life. Journal, approval queue, map pins.
- **Director**: camera drops to ground level (FPV/bodycam style). You take over.
- **Switch**: continuous zoom, permanent mode indicator, queue always visible.

### Speed vs Stealth
In Speed mode (high autonomy), real orchestrator parallelism and real-time human arbitration are incompatible:
- reversible actions run freely within the pre-approved policy;
- sensitive actions are **deferred** (queued, executed later in Director mode);
- detection response is automatic (pre-written policy);
- the UI is honest about the lag: "detected 3 min ago (inferred)".

### Autonomy: a slider
*Propose only* → *act on authorization* → *act alone within scope* → *high autonomy*.

---

## The world: cyber → physical objects

| Cyber | 3D world |
|---|---|
| Subnet / VLAN | District, block, campus |
| Server / machine | Building (datacenter tower, office, warehouse) |
| Open port | Green door with sign (HTTPS, SSH, SMB) |
| Filtered port | Amber padlocked shutter |
| Closed port | Solid grey wall |
| Active service | Light strips, visible bays |
| Firewall | Gate, barrier, checkpoint |
| Network flow | Roads, aerial cables, pipes |
| Credential / badge | Key, card, token in inventory |
| Vulnerability | Physical flaw (open box, ladder left behind) |
| IDS / EDR / SOC | Guards, cameras, patrol drones |
| OSINT | Town hall (registry), library (certificates), square (social), market (leaks) |
| OPSEC | Glowing ground trail, heat gauge |
| Android | Small glowing object carried by an NPC |
| Screen capture | Building window lit cyan + mini-feed |
| Exfiltration | Parcel, orange flow, crate convoy |
| Arsenal | Tool shelf in the workshop |

### The darknet
Underground network accessible via relay stations, 3-hop routing (entry, middle, exit). Markets, forums, archives, honeypots. In Supervisor mode, the satellite view disappears: only the journal and a partial tunnel map guide the operator.

---

## The agent and its safehouse

| Profile | Temperament | Affinity |
|---|---|---|
| **Ghost** | discreet, patient | stealth, OPSEC |
| **Tinkerer** | hands-on builder | exploitation, custom tooling |
| **Scholar** | curious, methodical | OSINT, analysis |
| **Broker** | social | social engineering, access |

**Safehouse**: Workshop · Office (evidence wall, catalog terminal) · Sleeping corner · Threshold.
Tiers: cramped → a few missions → mezzanine/rooftop → organized HQ.

**Wallet**: simulated economy. Online purchases even outside contracts. Payment method choice = OPSEC choice. **No real crypto transactions.**

---

## Mission loop
Contract → OSINT → passive recon → active recon → fingerprint → pretext → approach → gate 1 → exploit/pivot → gate 2 → post-exploitation → darknet (optional) → possible detection → retreat → report → payment.

**Outside contract**: the world remains fully open. Ethics is the player's choice, not a coded wall.

---

## Post-exploitation (levels 0–7)

| Level | Capability | Gate |
|---|---|---|
| 0 | Presence | Free |
| 1 | Observation | Free within scope |
| 2 | Extended reading | Simple gate |
| 3 | Execution | **Approval gate** |
| 4 | Modification | **Reinforced gate** |
| 5 | Installation | **Gate + justification** |
| 6 | Persistence | **Critical gate (supervisor)** |
| 7 | Exfiltration | **Critical gate + cap** |

Each gate carries **8 mandatory fields**: target, action, justification, risk, reversibility, alternative, window, approver. See [`gate.schema.json`](docs/protocol/gate.schema.json).

**Absolute rule**: installation and persistence are **never** executed in Speed mode without prior approval.

---

## Arsenal
The skeleton maintains a versioned **arsenal** (hash, signature, risk, unlocked capabilities, usage conditions). The LLM only receives a `software_id` — **the binary never goes through the model**.

Channels: platform arsenal (vetted) · client-supplied (whitelisted) · purchase/procurement (wallet + sandbox) · crafting (sandbox + review) · recovered on target (verification + sandbox).

**Mandatory verification before any execution**: hash · signature · provenance · sandbox (if custom/purchased) · compatibility. Automatic rejection otherwise. See [`arsenal.schema.json`](docs/protocol/arsenal.schema.json).

---

## Security (non-negotiable)
Full rules in [SECURITY.md](SECURITY.md). Summary:
- **Dry-run by default.** No real tool without explicit configuration.
- **Mandatory scope**, technically enforced.
- **Mandatory Guard**: rules + LLM judge + human approval.
- **Tamper-proof journal**, timestamped, exportable.
- **Local LLM by default** for real data.
- **Strict separation** between exercise/range and real operation.
- **Kill switch, rate limiting, revocation**.
- **Read-only arsenal** for agents; additions only via human review.
- **No LLM code/binary generation.**
- **No real crypto transactions.**

---

## Roadmap
See [ROADMAP.md](ROADMAP.md). Summary:

| Phase | Name | Community cost | Accelerated cost |
|---|---|---|---|
| 0 | Foundations | $0 | $0 |
| 1 | Greybox | $0 | ~$2–6k |
| 2 | 2D MVP | $0 | ~$10–30k |
| 3 | Arsenal & post-exploit | $0 | ~$10–30k |
| 4 | 3D lookdev UE5 | rare without budget | $15–40k |
| 5 | Vertical slice | — | $150–800k |
| 6 | Streamed megacity | — | years |

**No phase transition without an explicit go decision.**

---

## Out of roadmap (and why)
- **Multiplayer**: after Phase 5.
- **Blue team mode**: after Phase 6.
- **Real blockchain**: never. Crypto is an investigative object.
- **Real transactions**: never in the game.
- **Non-consenting targets**: never.
- **LLM code/binary generation**: never.

---

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md). Absolute rule: **no PR may weaken the Guard, the scope, the journal, or the arsenal verification.**
Code of conduct: [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

---

## Demos
[`demos/demo_darknet_v2.html`](demos/demo_darknet_v2.html) — ~9 min 20, 22 visual shots, full attack with darknet, honeypot, Android target, install gate, screen capture, capped exfiltration.
See [`demos/README.md`](demos/README.md).

<p align="center">
  <a href="demos/demo_darknet_v2.html">
    <b>▶ Open the live interactive demo (local HTML — no network calls)</b>
  </a>
</p>
[clavigr_demo_v2_30s.webm](https://github.com/user-attachments/assets/6e7a8121-0f66-4ea2-9daa-d91763a85eac)
---

## License
AGPL-3.0. See [LICENSE](LICENSE). Compatible with ARTEX (AGPL-3.0).

---

## Contact
**Clavigr** — [GitHub Issues](../../issues) · [Discord](https://discord.gg/WC8Er56d) · [GitHub Sponsors](#)
No direct email contact. Everything goes through public issues or Discord.

---

*This README is a living document. Any design decision must be reflected here before being coded.*
