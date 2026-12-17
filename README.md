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
