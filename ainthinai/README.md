# ஐந்திணை — தொண்ணூறு பொற்கோள்களின் ரகசியம்

A browser-playable 3D Tamil adventure prototype, built with Three.js.

## Run
Open `index.html` through a local static web server (ES modules require HTTP):
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000/ainthinai/` if serving from the repository root, or serve this folder directly.

## Controls
- **WASD / Arrow keys** — move
- **Mouse drag** — rotate camera
- **E** — interact with the elder, inscription, or nearby orb
- **Space** — jump
- **Shift** — run
- **M** — map
- Mobile: on-screen joystick and action buttons

## Current playable build
- Third-person 3D Kurinji mountain chapter
- Stylized protagonist, elder NPC, shrine, forest, river, mountain scenery
- 18 collectible golden orbs with saved progress (browser local storage)
- Tamil UI, quest prompt, NPC dialogue and inscription
- Browser Tamil speech synthesis when a Tamil voice is installed
- Desktop and touch controls

## Scope and limitations
This repository currently contains the first playable chapter prototype, not the complete five-world game. The remaining Mullai, Marutham, Neithal and Palai chapters, full quest chains, polished character animations, and guaranteed recorded Tamil voice acting are not implemented yet. Speech depends on the browser/device Tamil voice availability.

Three.js and the Tamil font are loaded from public CDNs; internet access is required.
