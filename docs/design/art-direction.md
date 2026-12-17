# Art Direction — Clavigr

> Reference for 3D artists, tech artists, VFX artists, UE5 developers.
> Goal: a readable tactical world (Delta Force-like) overlaid with an organic, point-cloud/data-driven cyber layer.

## Core visual duality
| Layer | Look | Role |
|---|---|---|
| 1. Solid tactical world | Dense, realistic, gritty city (UE5 Nanite/Lumen). Concrete, steel, wet asphalt, neon signs, cameras, guards, readable doors/ports. | Operational clarity. |
| 2. Data / cyber VFX layer | Point clouds, voxel fragmentation, luminous particles, glitch/dissolution, chromatic aberration, FPV/bodycam distortion. | Data, AI agent, network flows, darknet, scans, intrusion, detection. |

Rule: never let the particle/glitch layer destroy readability. The solid world stays readable; the cyber layer highlights moments.

## Cyber VFX language
- Characters/faces made of millions of points/voxels that scatter and reassemble.
- Floating luminous dust / data particles in front of the camera.
- Gritty photogrammetry-like urban alleys (shutters, crates, wet ground, harsh neons).
- FPV / handheld bodycam: tilted, organic, slightly broken, close to the ground.
- Sickly yellow / toxic green vs deep black, with red/violet neon accents.

## How to use it
| Moment | VFX translation |
|---|---|
| Agent projection / shard | Point-cloud/voxel silhouette that condenses or scatters. |
| Scan / fingerprint | Wave of fine luminous particles sweeps a facade; ports highlight in point-cloud before settling green/amber/grey. |
| Exfiltration | Stream of particles flowing along cables/roads to safehouse or down to darknet. |
| Darknet descent | Solid city dissolves into point-cloud/photogrammetry glitch; broken FPV/bodycam; tunnels built from fragmented scans. |
| Detection / alert | Chromatic aberration, voxel jitter, red/green scan bleed, particles pulled toward drones/cameras. |
| Screen capture / backdoor | Victim window turns cyan; scanlines, floating data dust, slight FPV distortion. |

## Camera
- Supervisor: satellite/drone 70–80°, mostly solid world, VFX only as overlay pulses/streams.
- Director: ground level, FPV/handheld bodycam in tense moments; organic movement, tilt, DOF, grain; dust in air; partial point-cloud dissolve in darknet/compromised host.

## Color & lighting
- Solid world: cold blue-grey steel, wet asphalt, warm interior lamps, functional neon (cyan, amber, red).
- Cyber VFX: toxic yellow-green, magenta OPSEC trails, violet/red darknet, cyan capture feed, white data particles.
- Alerts: red pulses, chromatic aberration, voxel tearing.
- Day/Night: day = harsh realistic light, dust, readable concrete; night = deep shadows, neon, visible particle trails and heat.

## Do / Don't
Do: keep doors/ports/signs/HUD readable; use VFX for meaning; make FPV feel physical and tense; use particle density for volume/sensitivity.
Don't: turn the whole city into unreadable particles; use cartoon/low-poly for the base world; use glitch as pure decoration; hide gates/alerts under heavy VFX.

## Technical notes (UE5)
Base: Nanite, Lumen, World Partition, PCG kits, Quixel/Fab.
Point-cloud/particles: Niagara; optional Houdini point caches; vertex animation textures for voxel fragmentation.
Post-process: film grain, bloom, chromatic aberration, DOF, subtle scanlines in darknet/capture.
Camera: spring-arm + handheld noise for Director; orthographic/high-angle rig for Supervisor.

## References
- Tactical density & realism: Delta Force (Team Jade / TiMi / Tencent).
- Organic point-cloud / bodycam / cyber-glitch: visual references in `docs/design/references/`.
- Darknet/underground: neon-noir tunnels, wet concrete, volumetric haze.

Any 3D/VFX contribution must align with this document. When in doubt, readability wins over spectacle.
