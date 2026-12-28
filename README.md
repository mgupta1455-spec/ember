# EMBERCLASH: Tournament of Realms

EMBERCLASH is an original **real-time 3D** fighting game that runs in the browser. It has elemental champions, cinematic finishing moves called **Annihilations**, a story mode with eight trials, and procedural music, voices and sound effects. It works on laptops and phones and can be installed as an app (PWA).

> The game has **no build step and loads nothing from the internet.** The 3D engine ([Three.js](https://threejs.org), MIT licence) is bundled in `vendor/`. Every model, arena and effect is built in code, and all audio, including fighter voices and the crowd, is generated live with the Web Audio API. Upload the folder anywhere that serves static files and it runs. If a device has no WebGL, the game falls back to the classic 2D renderer automatically.

---

## Features

| | |
|---|---|
| **Real 3D** | Lit 3D arenas with shadows, fog, sky panoramas and depth props; 3D human models with faces, eyes, brows, mouths, hair, armour and capes; expressions (fierce, pain, crying, smiling, knocked out); a cinematic camera that sweeps, orbits and zooms; and 3D sidesteps that rotate the fight axis |
| **Blood and damage** | Blood sprays on hits and pools on the floor, faces and bodies show wounds as health drops, and non-human fighters spill dust or ichor instead. You can turn blood off in Settings. |
| **Voices** | Synthesized grunts, "hah!" efforts, "ooh/aah" pain cries, screams, weeping and sobbing at the finish, victory laughs and smirks, plus crowd "ooh", "aah", gasps and cheers |
| **9 fighters** | 8 playable champions, plus the boss **The Hollow King** (unlocks after you clear Story Mode) |
| **Combat** | Punch and kick chains, launchers, sweeps, overheads, blocking (high/low), juggles, special cancels, chip damage, projectile clashes |
| **Specials** | 3 elemental specials per fighter: projectiles, teleports, rising anti-airs, dashes, ground slams, command grabs, spins, slides, point-blank blasts, ground snares, arcing throws, delayed eruptions, aura fields and travelling spikes |
| **Fighting systems** | Throws and back throws, dash and backdash, 3D sidestep, Combo Breaker, juggles, chains and special cancels |
| **Realm Burst** | Fill your meter, then unleash a cinematic super with slow motion, camera zoom and a screen-wide beam |
| **Annihilations** | Each fighter has a unique cinematic finisher: burn to ash, void collapse, stone shatter, ice shatter, lightning, bone pit, blade cuts, water bubble |
| **Story Mode** | 8 hard trials that ramp up the CPU's skill, reactions and damage (up to +30%), with an armoured boss that has double health. Trials also have rule twists with modifiers (Endurance, Storm hazards, Glass, Mirror match, Gauntlet, Boss), a typewriter narrative and an ending for each character. Progress saves automatically. |
| **Modes** | Story · Quick Fight (vs CPU, Easy to Nightmare) · Versus (2 players on one keyboard or 2 gamepads) · Training (stand/block/fight dummy, infinite health) |
| **3D effects** | True-perspective floor grid, parallax layers, 3D-placed props, floor reflections, dynamic camera zoom, flip and spin rotation, shaded volumetric limbs, cloth physics, particles and debris |
| **Audio** | Synthesized hits, blocks and elemental SFX with reverb, a sequenced soundtrack per mode and stage, and announcer voice using speech synthesis |
| **Controls** | Keyboard, multi-touch (virtual stick and buttons) and gamepad, with an input buffer for easy combos |
| **PWA** | Installable on Android, iOS and desktop. Runs full-screen in landscape and works offline after the first load. |

---

## Controls

**Keyboard, Player 1**

| Action | Key |
|---|---|
| Move / Jump / Crouch | `A` `D` `W` `S` (or arrow keys in single-player) |
| Punch / Kick / Block (hold) | `J` / `K` / `L` |
| Special 1 / 2 / 3 | `U` / `I` / `H` |
| Throw / Back throw | `L` + `J` / `←` + `L` + `J` |
| Sidestep in / out (3D) | `L` + `W` / `L` + `S` |
| Dash / Backdash | `→ →` / `← ←` |
| Combo Breaker (50% meter) | `L` + `→` while being comboed |
| Realm Burst (super) | `O` (or `U` + `I`) |
| Annihilation (finisher) | `F` (or `↓ ↓ →` + Kick) |
| Pause | `Esc` / `Enter` |

**Keyboard, Player 2 (Versus):** arrow keys to move, `Numpad 1-6` for Punch, Kick, Block, Sp1, Sp2 and Burst, `Numpad 7` for Sp3 and `Numpad 0` for the finisher. If you have no numpad, use `, . / ; ' [ ]` and `\` instead.

**Motion inputs:** `↓ →` + Punch = Special 1 · `← →` + Kick = Special 2 · `↓ ←` + Punch = Special 3

**Universal moves:** `→+P` Power Strike · `↓+P` Uppercut launcher · `→+K` Roundhouse · `↓+K` Sweep (low) · air `P`/`K` overhead jump attacks · `P P P` and `K K` chains · cancel any hit into a special.

**Touch:** drag on the left half of the screen to move, jump and crouch. The buttons on the right are Punch, Kick, Block, Sp1, Sp2, Sp3 and Burst. Hold Block and tap Punch to throw, or hold Block and flick up or down to sidestep. and **☠ FINISH** appears when it's time to seal their fate.

**Gamepad:** D-pad or stick to move · X/□ Punch · A/✕ Kick · Y/△ Sp1 · B/○ Sp2 · LT Sp3 · RB/RT Block · LB Burst · Select Finish · Start Pause.

**Demo mode:** open the game with `#demo` at the end of the address (for example `https://your-game.vercel.app/#demo`) to watch endless CPU-vs-CPU fights.

---

## Run locally

Open `index.html` directly in a browser to play. To test the installable/offline features, serve the folder over HTTP:

```bash
npx serve .
# or
python -m http.server 8080
```

Then open http://localhost:8080 (or the port shown).

---

## Push to GitHub

The zip already has the right layout: `index.html`, `vercel.json` and the `css`, `js`, `vendor` and `icons` folders sit at the top level. Upload exactly that layout and nothing else.

**Option A: GitHub website (no tools needed)**

1. Unzip `emberclash.zip` (right-click → **Extract All** on Windows, or double-click on Mac).
2. On github.com click **New repository**, name it (for example `emberclash`), leave it empty and click **Create repository**.
3. On the empty repo page click **uploading an existing file**.
4. Open the extracted folder, select **everything inside it** (Ctrl+A / Cmd+A), and drag it all onto the GitHub upload box. Use Chrome or Edge so the folders keep their structure. Do not drag the outer folder itself, or `index.html` ends up one level too deep.
5. Click **Commit changes**. Your repo's front page should list `index.html`, `vercel.json`, `css/`, `js/`, `vendor/` and `icons/`.

**Option B: Git command line**

```bash
cd emberclash          # the extracted folder that contains index.html
git init
git add .
git commit -m "EMBERCLASH"
git branch -M main
git remote add origin https://github.com/<your-user>/emberclash.git
git push -u origin main
```

## Deploy on Vercel

1. Go to [vercel.com/new](https://vercel.com/new) and **Import** your GitHub repository.
2. Leave the defaults as they are: **Framework Preset: Other**, no build command, and the output directory is the repository root.
3. Click **Deploy**. If Vercel asks for a Root Directory, leave it as `./`. Your game will be live at `https://<project>.vercel.app`.

`vercel.json` already sets the headers the service worker and manifest need, so you don't have to configure anything else. The game also works on GitHub Pages, Netlify and Cloudflare Pages without changes.

**Update the game:** push new commits and Vercel redeploys automatically. Bump `VERSION` in `sw.js` so installed copies download the new files.

---

## Install on your phone

* **Android (Chrome):** open your Vercel URL, then tap **Install app** in the game menu or **⋮ → Install app**.
* **iPhone/iPad (Safari):** open the URL, tap **Share → Add to Home Screen**.
* **Desktop (Chrome/Edge):** click the install icon in the address bar.

The installed app launches full-screen in landscape and works offline.

---

## Project structure

```
emberclash/
├── index.html            # page shell, screens, touch controls
├── manifest.webmanifest  # PWA manifest
├── sw.js                 # service worker (offline cache)
├── vercel.json           # Vercel headers
├── css/style.css         # UI styling (3D logo, menus, touch buttons)
├── icons/                # app icons (192, 512, maskable, apple-touch)
├── vendor/three.min.js   # Three.js r149 3D engine (MIT, licence in vendor/)
└── js/
    ├── util.js           # math, colours, storage helpers
    ├── audio.js          # synthesized SFX, music sequencer, announcer
    ├── input.js          # keyboard, touch stick/buttons, gamepads
    ├── characters.js     # roster, stages, story text, modifiers
    ├── render.js         # IK skeleton renderer, poses, cloth physics
    ├── fx.js             # particles, sparks, debris, shockwaves
    ├── stages.js         # 2D arenas, silhouettes, weather particles
    ├── human3d.js        # 3D human models: faces, expressions, hair, armour, capes, blood marks
    ├── world3d.js        # 3D arenas, lighting, shadows, cinematic camera, blood stains, portraits
    ├── ai.js             # CPU opponent behaviour
    ├── fighter.js        # fighter state machine, moves, specials, projectiles
    ├── finishers.js      # Annihilation cinematics
    ├── game.js           # match flow, camera, HUD, rendering
    ├── ui.js             # menus, character select, story mode, settings
    └── main.js           # boot, game loop, scaling, SW registration
```

## Make it your own

* **Add a fighter:** add an entry to `EC.ROSTER` in `js/characters.js`. Pick colours, a `head` style, specials (`projectile`, `rising`, `dash`, `teleport`, `slam`, `grab`, `spin`, `slide`) and a finisher style.
* **Tune balance:** edit damage and frame data in `MOVES` (`js/fighter.js`) and each fighter's `power`/`speed` values.
* **New arena:** add a stage to `EC.STAGES` and `EC.STAGE_ORDER`. Set the sky colours, silhouette type, props and weather.

## License

MIT. See `LICENSE`. Three.js is © three.js authors under the MIT licence (`vendor/THREE-LICENSE.txt`). EMBERCLASH and all of its characters, names, moves and lore are original to this project.
