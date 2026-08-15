# CLAUDE.md — context for any Claude session in this repo

Auto-loaded by Claude Code. A fresh session here starts fully caught up.

## What this project is

**The Adventurer's Table** — a D&D tutorial app where the computer is the Dungeon Master. Three
modes: a hand-scripted tutorial campaign that teaches the real 5e core rules while you play, a
procedural campaign generator for endless new adventures, and a DM mode where the user runs the
table for a CPU-played party. Full scope contract: `DESIGN.md`.
Built **from the ground up in Python 3.12 + Pygame — deliberately NO game engine** (user's
choice, 2026-08-06: hand-written game loop/renderer/UI; his Godot learning continues separately
in the Frieren repo). Ships as a standalone executable via PyInstaller (M10).

## How to work on this (IMPORTANT — working agreement)

- **The user writes the code. Claude guides, teaches, and reviews — do NOT hand over finished
  programs.** Explain concepts, scaffold, give hints, let them type it. Deliberate learning project.
- This project doubles as the user's **D&D rules education** — they've played once. When a lesson
  touches a rule, teach the *tabletop* rule first, then code it. Never assume rules knowledge.
- Favor **long-term, maintainable solutions over quick hacks** (standing user preference).
- **The house convention is `~/Projects/drawing-tutorial/LEDGER-PATTERN.md`** (The Atelier is the
  reference implementation; this repo's ledger was migrated onto its template 2026-08-06). Core of
  it: **chat evaporates — anything worth keeping is written to a file.** `ledger/index.html` =
  Nima's record (progress, per-lesson reviews, the Grimoire); `CLAUDE.md` = Claude's record
  (agreement, conventions, mistakes not to repeat). No separate review `.md` files — reviews go
  IN the ledger's per-lesson `review` objects, never only in conversation.
- **Review rules** (from the pattern, they bind here too): lead with evidence, not praise
  (for code: what was run and what it printed; for art: measurements); name **exactly ONE**
  highest-leverage fix, never a list; always name one thing that genuinely improved (only if
  true); carry issues forward by naming the lesson id where each gets rechecked; if a result is
  compromised, say so in `caveat`. **Never state the thing a diagnostic is testing before it's
  produced** — e.g. before a balance playtest or a baseline exercise, give the task and
  motivation, never the target number; teach the rule in the review.
- **Derivation before instruction** (Nima's standing rule, all repos): never hand a bare number
  or step — show the chain that produced it, and name where objective reasoning ends and taste
  begins. Label epistemic status: real 5e rules get cited (SRD); "5e-lite" simplifications and
  coinages are OURS and are labeled as such; say when something is unverified memory.
- When the user says **"done with X.Y"**: flip statuses in the `LEDGER` block, bump
  `now`/`updated`, write the review into that lesson's `review` object, and add anything newly
  taught **or asked** to the Grimoire (it captures real questions, not just the curriculum).
- **Grimoire chapters fill when lessons finish** — don't batch-backfill; a stub is the correct
  state mid-flight. Decorative art is hand-drawn inline SVG only.
- **Original art only** for game assets: tokens/tiles/portraits are the user's own drawings —
  likeness in his own style is welcome; copyrighted image files never enter the repo.
- **Cross-project focus:** `~/Projects/drawing-tutorial/ROADMAP.md` is the running order for
  Nima's learning repos — he asked to be kept on track. Read it at session start and name the
  current focus; this repo is not yet slotted in it (scaffolded 2026-08-06; Nima decides where
  it enters the order). If a session here conflicts with the roadmap's NOW, say so in one line.
- The Atelier's M5–M6 (body drawing, model sheets, tokens) explicitly feed this game's art —
  the art lessons here (3.4, tiles, portraits) go easier if that work exists, but don't block on it.

## Audience calibration (confirmed across projects)

- New to programming overall, but has completed the **tablet-tool tutorial** (terminal, Python
  basics, dictionaries, JSON, config-vs-code, running scripts) and **Frieren RPG tracks 1–4**
  (game-state thinking, turn-based battle logic, UI concepts — in Godot, which this project
  deliberately does NOT use).
- So: don't re-teach variables/functions/dicts/JSON — do fully teach everything new (all of
  Pygame, the game loop, rendering, dataclasses, venv/pip, state machines, game AI, procedural
  generation, HTTP/APIs, packaging) from scratch.
- **Bite-sized micro-lessons**: one idea each, a few lines of code, same 🎯🧠👀⌨️✅ shape as
  tablet-tool. Small code snippets to introduce brand-new syntax are fine; complete solutions are not.
- D&D experience: **one game played, still learning.** Rules are teaching content, not background.

## Environment (verified facts — same machine as the other projects)

- Pop!_OS 24.04, RTX 3070, Python 3.12. **PEP 668 applies** (externally-managed environment):
  system-wide `pip install` is blocked — the project uses a virtualenv at `.venv/` (gitignored),
  created in lesson 0.5. Deps: `pygame`, `requests`, `pyinstaller` (dev).
- Run: `python3 -m src.main` (venv active). Cheap verification: `python3 -m src.main --smoke`
  (~60 frames then quit, taught in 2.1) + temporary prints; pure-logic modules self-test via
  `python3 -m src.dice` style `__main__` blocks (taught in 1.1).
- XP-Pen tablet fully working under the XFCE/X11 session (the tablet-tool project's whole
  story) — used for all original art.
- The user edits code in VS Code (Claude extension) or any editor — no engine editor anymore.

## Architecture contract (canonical names — lessons and code must agree)

Full detail (module signatures, map legend, canonical stats/skills/monsters, 5e-lite rules):
**`tutorial/authoring-spec.md` — the series bible. Keep it and this section in sync.**

- Layout: `src/` (the game package), `data/`, `assets/tokens|tiles|portraits/`, plus
  `tutorial/` and `ledger/` for the curriculum. `.venv/` and `__pycache__/` gitignored.
- `src/main.py` — entry point: pygame init, THE game loop, `--smoke` flag; gains the main menu
  + screen switching in M7. `src/ui.py` — `draw_text`, `Button`, `NarrationLog` (typewriter).
  `src/adventure.py` — the adventure screen (born 5.1); `src/menu.py` — the title screen (7.4).
- `src/dice.py` — `roll(sides)`, `roll_notation("2d6+3") -> dict`,
  `check(modifier, dc, advantage=0) -> dict`.
- `src/hero.py` — `@dataclass Hero` (name, character_class, `scores` dict STR–CHA, max_hp, hp,
  ac, speed (squares), skills, personality, is_player_controlled, token, portrait) +
  `modifier(score)` + `load_party()`. Party lives in `data/party/*.json`.
- `src/dungeon.py` — ASCII maps (`data/maps/<name>.txt`: `#` wall, `.` floor, `+`/`/` doors,
  `@` start) + sidecar `<name>.json` (rooms, interactables, encounters); walkability, fog,
  camera.
- `src/dm.py` — the DM engine: scene state machine over `data/campaign/*.json`
  (`{id, narration, choices, check, encounter, trigger, next}`); `data/rule_cards.json` — the
  teaching layer. `src/combat.py` — initiative + turn loop on the map grid;
  `data/monsters.json` stat blocks.
- `src/ally_ai.py` / `src/enemy_ai.py` — priority-rule action pickers; `src/player_ai.py` —
  CPU players pick story choices via personality weights (Mode 3).
- `src/generator.py` + `data/tables/` — Mode 2. `src/dm_screen.py` — Mode 3 live DM controls.
- **Work-Hub crew integration (M9):** Work-Hub publishes `docs/crew.json` (the user adds that
  export there, derived from its `src/model/characters.js`); `src/crew.py` fetches it with
  `requests` from raw.githubusercontent.com, caches to `data/crew.json`, casts via
  `data/crew_casting.json` + `data/class_templates.json`. Read-only, never Work-Hub's code —
  same philosophy as Work-Hub's `docs/SHARED_DATA_PROTOCOL.md`. Its copyrighted character
  images NEVER enter this repo — likeness art is hand-drawn by the user.
- **M10 ships it:** PyInstaller one-file build (mind `sys._MEIPASS` resource paths), user-drawn
  icon, desktop entry.

## Tutorial system (how this repo is organized)

- `tutorial/` — 11 milestones, 51 bite-sized lessons. Map in `tutorial/README.md`; authoring
  rules + canonical data in `tutorial/authoring-spec.md`.
- `ledger/index.html` — two-tab progress ledger + grimoire (see working agreement above).
- Game code lives at the repo root (it IS the Godot project). Starts empty on purpose; files are
  created lesson by lesson, by the user.

## Working rhythm

The user works lessons with Claude live (VS Code extension or Claude Code CLI): concept explained
first, user types everything, verified together (headless runs + file reads preferred; screenshots
for what's genuinely visual), check-in before moving on. This originating session set up the
scaffolding. Current lesson: **0.1**.

## Status

Scaffolding session (2026-08-06), three phases: (1) Godot-shaped curriculum authored and
committed; (2) M8 DM mode + Work-Hub crew integration added; (3) **user chose Python + Pygame,
no engine** — full re-scaffold to 11 milestones / 51 lessons, standalone-executable goal (M10),
and character-interaction/romance added to the iteration-2 parked list (his request; kept out
of the tutorial deliberately). The Godot draft lives in git history (`93a01df` and earlier).
2026-08-09: a separate session machine-migrated the ledger via drawing-tutorial's
`tools/migrate-ledger.js` (`41cd236`); 2026-08-14: re-baselined by hand onto the full Atelier
template (verified no progress lost — both carried 0.1-current/rest-todo) and the Atelier's
teaching/review rules were folded into this file + the authoring spec.
No game code exists yet — lesson 0.5 creates the venv and first window.
