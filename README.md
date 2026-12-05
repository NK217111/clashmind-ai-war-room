# ClashMind — AI War Room

A player-controlled Clash of Clans strategy companion with reviewed attack blueprints, animated tactical markers, army checks and war-aware upgrade planning.

## Project files

- `index.html`: self-contained browser edition, published from `main` / repository root using GitHub Pages.
- `project-source.zip`: complete editable project, including frontend, Python backend, shared planning rules, tests and documentation. Extract this archive before running the commands below.
- `.nojekyll`: serves the prebuilt browser edition directly.

The previous custom deployment workflow is disabled after GitHub Pages reported deployment-service errors. Branch publishing is configured; the live URL is https://nk217111.github.io/clashmind-ai-war-room/ once the Pages build succeeds.

## Demo

Click **Launch demo** for a clearly labeled fictional base. Review the agent evidence and alternative plans, play the animated planning walkthrough, then inspect the upgrade schedule and war conflicts.

For your own game, use **Connect live screen** in Chrome/Edge and select an existing game or mirrored phone window. Freeze a clear frame, mark visible defenses and confirm your actual army before requesting an agent review. Screen sharing requires HTTPS or localhost. No scrcpy or ADB is required.

## Run locally

After extracting `project-source.zip`, install Node.js 22.13 or later and run:

```powershell
node scripts/preview.mjs
```

Open http://localhost:8787. Run the 24 automated checks with:

```powershell
npm test
```

Build the browser assets with `npm run build:static`. See the extracted README and `docs/` for architecture, APIs, game references and demo instructions.

## Optional Python backend

Use Python 3.11–3.13:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r backend\requirements.txt
Copy-Item .env.example .env
.\.venv\Scripts\python.exe -m uvicorn backend.api.main:app --host 127.0.0.1 --port 8000
```

Configure provider credentials only in the backend `.env`. Optional image-model, custom YOLO weights and OCR adapters require separate setup; no trained detector or credentials are included.

## Honest capabilities

The hosted browser edition executes deterministic specialized planning roles, critic checks and scheduling rules. It persists village state and analysis history in local IndexedDB. It does not host Python or call an external AI/vision provider. The local preview uses SQLite; optional backend model advisories are documented in the source archive.

Blue arrows are intended directions, not a combat simulator. Hidden traps, automatic troop tracking and tile-accurate pathfinding are not detected. Costs, durations, unlocks and account levels require player confirmation. Sample detections are labeled. No win probability or guaranteed stars are claimed.

This companion never taps, deploys troops, injects inputs, reads game memory or modifies the game client. The player performs all gameplay manually.
