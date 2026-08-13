# AGENTS.md

This file is the nearest project instruction source for this subproject.
Operational corrections and recurring project-specific mistakes should be captured here,
not in chat.

Derived from: rungame/CLAUDE.md

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running locally

No build step. Serve the repo root over HTTP (required — ES modules don't load from `file://`):

```bash
python3 -m http.server 8181
# then open http://localhost:8181
```

Deploy = push to `main`. GitHub Pages serves from the repo root automatically.

## Architecture

**LoCoPro Championship Run** is a single-button auto-scroll platformer. Phaser 3.60 via CDN + ES modules, no bundler.

### Scene flow

```
BootScene → TitleScene → SelectScene → LevelSelectScene → GameScene (+ UIScene parallel) → LevelCompleteScene or GameOverScene
```

`LevelSelectScene` is the level picker between character select and the game; the
chosen `characterId` transits through it (`SelectScene.js` → `LevelSelectScene.js`
→ `GameScene`). Also registered: `EndingScene` (final-level payoff). Scene source
lives in `scenes/`; gameplay data modules in `src/`.

- `game.js` — Phaser config; registers all scenes and exposes the `render_game_to_text()` debug hook (live player texture/frame/state/position)
- `BootScene` — preloads ALL assets, including the player spritesheets from `Assets/players-web/spritesheets/<id>.png` (keyed `sheet_<id>`, sliced at `sheetW` x 96 from `src/characters.js`; walk animations keyed `walk_<id>`), and generates all programmatic textures (zone backgrounds, obstacle sprites, flag/checkpoint). Nothing is loaded after boot.
- `UIScene` — launched in parallel with `GameScene` via `scene.launch()`. Communicates via GameScene's event emitter (`heartsChanged`, `checkpointReached`, `scoreUpdate`). Must be explicitly stopped before `GameScene` transitions away (`this.scene.stop('UIScene')`).
- `GameScene.create()` is **async** (fetches level JSON). Phaser calls `update()` before `create()` resolves — the guard `if (!this._player || ...) return;` at the top of `update()` is load-bearing; don't remove it.

### Data flow

- **Characters** (`src/characters.js`) — each character has an `id`, `faction` (`rising`/`pillars`), `trait` (`balanced`/`floaty`/`heavy`/`quick`), color values, and `sheetW` (per-character spritesheet frame width; the PNG must be exactly `sheetW * 10` x 96). `getTraitPhysics(trait)` returns physics modifiers.
- **Levels** (`levels/level-NN.json`) — declare `zone` (1–5), `endX`, `gaps[]`, `platforms[]`, `obstacles[]`, `checkpoints[]`. Zone determines scroll speed (220–380 px/s) and visual theme.
- **Obstacles** (`src/obstacles.js`) — `DEFS` registry with `draw()`, dimensions, and `behavior`. `spawnObstacle()` reads config params from level JSON (e.g. `speed`, `amp`). `updateObstacle()` handles per-frame behavior (sine motion, pacing). Textures are generated on first spawn, cached by `obs_<type>` key.
- **Save** (`src/saveSystem.js`) — `localStorage` key `locopro_save`. Stores stars per character per level and `unlockedLevels`.

### Asset pipeline

**Player spritesheets** (gameplay-critical): `Assets/players-web/spritesheets/<id>.png`,
one per character, exactly `sheetW * 10` wide x 96 tall (`sheetW` from
`src/characters.js`). Frames 0-7 = walk cycle, 8 = jump pose, 9 = land pose.
Regenerate with `tools/build-spritesheets.py`; after any regen, update changed
`sheetW` values and run `node tools/verify-player-spritesheets.mjs` (must pass
for all 16). A sheet whose width disagrees with `sheetW * 10` slices at wrong
offsets and renders an invisible or garbled wrestler while everything else looks
fine.

Original artwork lives in `Assets/players/` and `Assets/logos/` (not committed — too large). Web-optimized copies are in `Assets/players-web/` and `Assets/logos-web/` with **lowercase filenames** (required for GitHub Pages / Linux). The `Assets/logos/LOGO-*` files are also a source the sibling `../newfightgame` (OpenBOR) project reads when building wrestler logos — keep their names stable. To regenerate after adding new artwork:

```bash
# Portraits → players-web (max 400px)
for f in Assets/players/*; do
  out=$(basename "$f" | tr '[:upper:]' '[:lower:]' | tr ' ' '-')
  sips -Z 400 "$f" --out "Assets/players-web/$out"
done

# Logos → logos-web (max 300px)
for f in Assets/logos/*; do
  out=$(basename "$f" | tr '[:upper:]' '[:lower:]' | tr ' ' '-')
  sips -Z 300 "$f" --out "Assets/logos-web/$out"
done
```

## Key constraints

- **No build step** — keep everything as plain ES modules. No npm, no bundler.
- **Texture keys** — player spritesheets use `sheet_<id>` (walk animations `walk_<id>`), portraits use `portrait_<id>`, logos use `logo_<id>`, obstacles cache as `obs_<type>`. All loaded/generated in BootScene; missing keys cause silent Phaser failures.
- **`window.__LCP__`** — `BootScene` sets this to `{ CHARACTERS }`. Nothing in the repo currently consumes it (a legacy hook; the `characterSprite.js` it was made for no longer exists).
- **Async create() error handling** — if any code after `await loadLevel()` throws, the async function silently stops. Uncaught errors here cause a permanent black screen with no console output. Wrap risky post-await code in try/catch when debugging.
- **Scene lifecycle** — always call `this.scene.stop('UIScene')` before using `this.scene.start()` to leave GameScene; otherwise UIScene leaks.
