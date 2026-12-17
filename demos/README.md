# Clavigr Demos

Autonomous browser demos. No installation, no backend, no network.

They are NOT the game. They are visual proofs of the concept: event flow → world update, OPSEC, gates, darknet.

## `demo_darknet_v2.html`
~9 min 20 (560 s), 22 visual shots:
contract → OSINT → passive recon → active recon → fingerprint → pretext → street FPV approach → Gate 1 → pivot → Gate 2 exploit → Gate 3 install PSTools → Gate 4 screen capture (masked) → capped exfiltration → Android target (daylight) → darknet descent (3 relays) → market → archives → honeypot → detection (4 phases) → retreat → report → outro.

### What it shows
- Iso city with fog of war, reveal point-cloud particles, ports green/amber/grey.
- Magenta OPSEC trail, heat gauge.
- Inferred detection rings, 4-phase response (suspicion → investigation → hunt → confinement).
- 8-field approval gates, approval/rejection, deferred actions.
- Darknet tunnel with 3 relays lighting green, market, archives, honeypot.
- Screen capture feed masked by default, policy FPS reduction, cut.
- Capped exfiltration with orange particle stream.
- Android mobile target in daylight with masked capture and cleanup.
- Supervisor / Director cameras, FPV/bodycam style in tense moments.
- Bilingual HUD (EN/FR button).
- Record button (`● REC`, `● REC 30s`) downloads `.webm`/`.mp4`.

### What it does not show yet
- UE5 3D rendering (Phase 4).
- Real orchestrator: the demo replays a hard-coded event script.
- Persistent backend, tamper-proof journal.

> No real network request. 100% local.

## How to open
- Android: save file in Spck Editor / Acode / QuickEdit, open with Chrome.
- Desktop: open in Chrome/Edge/Firefox.
- If blocked: `python3 -m http.server`.

## How to record
- Android: tap `● REC` — file downloads automatically.
- Desktop: ScreenToGif / Kap / Peek; export GIF 640px/15fps or MP4.
- GitHub reads `.mp4`/`.webm` dropped into issues/README. Check EXIF before upload.

## 22 shots
1 Safehouse stand-by · 2 Satellite contract · 3 OSINT tour · 4 Passive recon · 5 Active recon h_017 · 6 Fingerprint · 7 Safehouse pretext · 8 Street FPV approach · 9 Service door Gate 1 · 10 Internal pivot · 11 Exploit SMB Gate 2 · 12 Arsenal Gate 3 install · 13 Screen capture Gate 4 · 13b Masked feed · 14 Capped exfiltration · 15 Android target (day) · 16 Darknet descent 3 relays · 17 Darknet market · 18 Archives + honeypot · 19 Detection 4 phases · 20 FPV retreat · 21 Safehouse report · 22 End.

## Modify / extend
Structure: constants, scenes (`drawCity`, `drawPlanque`, `drawStreet`, `drawAndroid`, `drawTunnel`, `drawMarket`, `drawArchives`, `drawFeed`, `drawOutro`), `EVENTS`, HUD, loop.
To add a shot: write `drawX()`, add to `drawScene()`, push events with `sc('x', 'EN', 'FR')`.
Do not add network calls, personal data, or real tool calls.

## Upcoming demos
Installation, capture, exfil, Android, darknet focused.

## License
AGPL-3.0.
