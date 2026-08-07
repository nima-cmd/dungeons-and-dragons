# CLAUDE.md — context for any Claude session in this repo

Auto-loaded by Claude Code. A fresh session here starts fully caught up.

## What this project is

**The Adventurer's Table** — a D&D tutorial app where the computer is the Dungeon Master. Two
modes: a hand-scripted tutorial campaign that teaches the real 5e core rules while you play, and
a procedural campaign generator for endless new adventures. Full scope contract: `DESIGN.md`.
Built in **Godot 4 (2D, top-down battle map)**.

## How to work on this (IMPORTANT — working agreement)

- **The user writes the code. Claude guides, teaches, and reviews — do NOT hand over finished
  programs.** Explain concepts, scaffold, give hints, let them type it. Deliberate learning project.
- This project doubles as the user's **D&D rules education** — they've played once. When a lesson
  touches a rule, teach the *tabletop* rule first, then code it. Never assume rules knowledge.
- Favor **long-term, maintainable solutions over quick hacks** (standing user preference).
- **Grimoire pattern** (from `tablet-tool`): `ledger/index.html` has a Progress tab (the `LEDGER`
  JS block — edit ONLY that block to update progress) and a parchment Grimoire tab. **Update the
  Grimoire continuously** — not just per lesson, but whenever the user asks a clarifying question.
  Decorative art is hand-drawn inline SVG only — never real copyrighted character art.
- **Original art only** for game assets too: tokens/tiles are the user's own drawings, inspired by
  (never copied from) *Frieren: Beyond Journey's End*.
- When the user says **"done with X.Y"**, flip that lesson to `done` and the next to `current` in
  the ledger's `LEDGER` block, update `now`/`updated`, and add anything newly taught to the Grimoire.

## Audience calibration (confirmed across projects)

- New to programming overall, but has **completed Frieren RPG tracks 1–4** (Godot editor, nodes &
  scenes, GDScript basics, signals, Control-node UI, turn-based battle logic, Blender→glb) and the
  **tablet-tool tutorial** (terminal, Python basics, dictionaries, JSON, config-vs-code).
- So: don't re-teach variables or "what is a node" — do fully teach everything new (2D nodes,
  TileMap, Resources, state machines, procedural generation, HTTP/APIs) from scratch.
- **Bite-sized micro-lessons**: one idea each, a few lines of code, same 🎯🧠👀⌨️✅ shape as
  tablet-tool. Small code snippets to introduce brand-new syntax are fine; complete solutions are not.
- D&D experience: **one game played, still learning.** Rules are teaching content, not background.

## Environment (verified facts — from the Frieren project, same machine)

- Pop!_OS 24.04, RTX 3070. **Godot 4.7 via Flatpak**; run headless with
  `flatpak run org.godotengine.Godot --headless --path . --quit-after N <scene>` for cheap
  verification (pair with temporary `print()`s).
- Blender via Flatpak, Industry Compatible keymap (Maya-trained user) — see
  `~/first-game-frieren-rpg/curriculum/quick-reference.md` for the full verified-quirks table.
- Godot's built-in script editor is the editor of choice (VS Code external editing parked).
- XP-Pen tablet fully working under the XFCE/X11 session (the tablet-tool project's whole story).

## Architecture contract (canonical names — lessons and code must agree)

- **This repo is the Godot project root** (`project.godot` created in lesson 0.5, like the
  Frieren repo). Folders: `scenes/`, `scripts/`, `data/`, `assets/tokens/`, `assets/tiles/`,
  plus `tutorial/` and `ledger/` for the curriculum itself.
- `scripts/dice.gd` — **autoload singleton `Dice`**: `roll(sides)`, `roll_notation(text)`
  (parses `"2d6+3"`), `check(modifier, dc, advantage)` returning success + the rolls.
- `scripts/hero.gd` — `class_name Hero extends Resource`: hero name, character class, the six
  ability scores, `max_hp`/`hp`, `ac`, `speed` (squares), `skills`, `is_player_controlled`.
  The four party members live as `.tres` files in `data/party/`.
- `data/monsters.json` — monster stat blocks (SRD-derived, simplified).
- `data/campaign/tutorial_campaign.json` — the scripted adventure: an array of scenes
  `{id, narration, choices, check, encounter, next}`.
- `data/rule_cards.json` — the teaching layer: rule id → title + explanation (+ "full tabletop
  rule" note where we simplified).
- `scenes/main_menu.tscn` (mode select) · `scenes/adventure.tscn` (TileMap dungeon + UI:
  narration log, party panel, dice tray) · `scenes/token.tscn` (one hero/monster on the grid).
- `scripts/dm.gd` — the DM engine: loads campaign data, walks scenes, emits signals the UI
  listens to. `scripts/combat.gd` — initiative queue + turn loop, on the dungeon grid.
- `scripts/ally_ai.gd` / `scripts/enemy_ai.gd` — priority-rule action pickers.
- `scripts/dungeon_generator.gd` + `data/tables/` (encounter/treasure/quest tables) — Mode 2.
- **Mode 3 (DM's Chair, M8):** `scripts/player_ai.gd` (CPU players pick story choices via
  personality weights added to Hero), `scenes/dm_screen.tscn` + `scripts/dm_screen.gd` (live DM
  controls: ad-lib narration, call checks with chosen DC, spring encounters).
- **Work-Hub crew integration (lesson 8.2):** guest heroes come from the user's
  `nima-cmd/Work-Hub` GitHub repo. Contract: that repo publishes `docs/crew.json` (derived from
  its `src/model/characters.js` — id/name/universe; the lesson has the user add that export);
  this game fetches it via HTTPRequest from raw.githubusercontent.com, caches to
  `data/crew.json`, and casts members via `data/crew_casting.json` (crew id → class template) +
  `data/class_templates.json` (baseline stats per class). Read-only, never Work-Hub's code —
  same philosophy as Work-Hub's own `docs/SHARED_DATA_PROTOCOL.md`. Guest tokens: original
  hand-drawn art or a generic guest token — NEVER the copyrighted images in Work-Hub's assets.
- Grid combat rules (5e-lite): move up to speed then one action; attack = `d20 + mod vs AC` then
  damage dice; skills have uses-per-battle; 0 HP = down (no death saves in v1). Simplifications
  are documented in `DESIGN.md` and get rule cards in-game.

## Tutorial system (how this repo is organized)

- `tutorial/` — 9 milestones, 44 bite-sized lessons. Map in `tutorial/README.md`.
- `ledger/index.html` — two-tab progress ledger + grimoire (see working agreement above).
- Game code lives at the repo root (it IS the Godot project). Starts empty on purpose; files are
  created lesson by lesson, by the user.

## Working rhythm

The user works lessons with Claude live (VS Code extension or Claude Code CLI): concept explained
first, user types everything, verified together (headless runs + file reads preferred; screenshots
for what's genuinely visual), check-in before moving on. This originating session set up the
scaffolding. Current lesson: **0.1**.

## Status

Scaffolding session (2026-08-06): `DESIGN.md`, this file, `tutorial/README.md`, all lessons, and
the two-tab ledger authored; committed as the root commit. Same day: added M8 (The DM's Chair —
Mode 3, user as DM, CPU party) and the Work-Hub crew integration. No game code exists yet —
lesson 0.5 creates the Godot project.

**Open question (user is deciding):** whether to build this WITHOUT a game engine (Python +
Pygame, from-the-ground-up game loop) instead of Godot — assessment was given in the scaffolding
session; the curriculum is Godot-shaped until the user chooses. If they choose Pygame, lessons
get ported (concepts/structure survive; code specifics change).
