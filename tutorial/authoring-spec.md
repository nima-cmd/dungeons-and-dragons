# Authoring spec — the series bible for The Adventurer's Table lessons

The consistency contract for everyone (Claude sessions included) who writes or edits lessons.
Lessons and code MUST agree with the canonical names here and in `../CLAUDE.md`.

## The stack (decided 2026-08-06, after the Godot draft was retired)

**Python 3.12 + Pygame — no game engine.** We hand-write the game loop, renderer, and UI;
that's the point ("building a game from the ground up"). Pygame is a drawing/input library,
not an engine. The user's Godot learning continues separately in `~/first-game-frieren-rpg`.

- Virtualenv at `.venv/` (gitignored), created in lesson 0.5. Deps: `pygame`, `requests`
  (HTTP lessons), `pyinstaller` (M10, dev-only).
- Run the app: `python3 -m src.main`. Window 1280×720; 64 px = one map square.
- **Smoke test** (our "headless" equivalent, taught in 2.1): `python3 -m src.main --smoke`
  runs ~60 frames and quits — pair with temporary `print()`s.
- Pure-logic modules carry an `if __name__ == "__main__":` self-test block and run solo:
  `python3 -m src.dice` (taught in 1.1).
- Visual modules keep a standalone `run()` (their own small loop) so they can be tried solo —
  our equivalent of running a single Godot scene. Lesson 7.4 unifies everything behind the
  main menu and a simple screen-switcher in `src/main.py`.

## File format (every lesson, no deviation)

```
# Lesson N.M — <Title>

> **Milestone N · Lesson M of K**

## 🎯 Goal
<one or two sentences>

## 🧠 New idea(s): <short label>
<ONE new concept. For D&D rules: teach the TABLETOP rule first, then how it becomes code.
Small snippets to introduce brand-new syntax are fine.>

## 👀 See it
<something to run/look at/worked example — concrete before they code>

## ⌨️ Your turn
<numbered steps. HINTS, NOT SOLUTIONS — never a complete implementation of the lesson's goal.
A **Hints** sub-list for gotchas.>

## ✅ Done when
<observable success criterion>

Tell Claude **"done with N.M"**.

---
**Next:** Lesson <n> — <title>.   (last lesson of a milestone → first of the next)
```

## Voice & pedagogy

- Warm, plain language, second person, one idea per lesson, a few lines of code each.
- The learner knows: terminal, Python basics, dictionaries, JSON, config-vs-code (tablet-tool);
  programming concepts like signals/game state from the Frieren Godot project. Do NOT re-teach
  variables/functions/imports/dicts/JSON basics. DO fully teach from scratch: everything
  Pygame, the game loop, rendering, dataclasses, venvs/pip, state machines, game AI,
  procedural generation, HTTP, packaging.
- D&D experience: played ONCE. Every rule is teaching content. Where we simplify real 5e, say
  so and name the full tabletop rule (rule cards exist for this).
- Art is the user's own hand-drawn work (tablet + drawing training). Likeness-style fan art of
  characters they love is fine — **copyrighted images never enter the repo**. Art lessons give
  craft guidance (size, readability, transparent PNG); the drawing is theirs.
- Mark small self-directed design decisions ("your call") — at least one per milestone.
- **Derivation before instruction** (the user's standing rule): never a bare number, setting, or
  step — show the arithmetic/chain that produced it, then name exactly where objective reasoning
  stops and taste takes over. A method he can re-run beats a correct answer.
- **Label epistemic status**: real 5e rules are canonical and citable (SRD 5.1); our "5e-lite"
  simplifications, skill designs, and stat numbers are OUR coinages — lessons must say which is
  which. Never imply a source that wasn't consulted.
- **Don't contaminate diagnostics**: before any baseline or playtest whose result we'll measure
  (balance checks, "how hard did that fight feel"), give the task and motivation but never the
  expected number — the rule gets taught in the review, after the evidence exists.
- **Reviews follow LEDGER-PATTERN.md** (`~/Projects/drawing-tutorial/LEDGER-PATTERN.md`):
  evidence first, exactly one fix, one genuine improvement, issues carried forward to a named
  lesson id — written into the ledger's per-lesson `review` object, never left in chat.

## Canonical architecture (mirror of CLAUDE.md — keep in sync)

```
src/main.py          entry point: pygame init, the game loop, --smoke flag, screen switching (M7+)
src/dice.py          roll(sides) · roll_notation("2d6+3")->dict · check(modifier, dc, advantage=0)->dict
src/hero.py          @dataclass Hero (name, character_class, scores{STR..CHA}, max_hp, hp, ac,
                     speed, skills[], personality{}, is_player_controlled, token, portrait)
                     + modifier(score) + load_party()          data/party/*.json
src/ui.py            draw_text() · Button · NarrationLog (typewriter via pygame.time.get_ticks)
src/dungeon.py       ASCII map loader/renderer, walkability, fog, camera   data/maps/*.txt + *.json
src/adventure.py     the adventure screen (born in 5.1): assembles map + narration + play state
src/menu.py          title screen; src/main.py's screen-switcher mounts both (7.4)
src/dm.py            campaign engine (scene state machine)     data/campaign/*.json · data/rule_cards.json
src/combat.py        initiative + turn loop on the map grid    data/monsters.json
src/ally_ai.py · src/enemy_ai.py · src/player_ai.py            priority rules / personalities
src/generator.py     Mode 2: rooms+corridors, tables, quests   data/tables/*
src/crew.py          Work-Hub guest heroes over HTTP           data/crew.json (cache) ·
                                                               data/crew_casting.json · data/class_templates.json
src/dm_screen.py     Mode 3 live DM controls
assets/tokens/ · assets/tiles/ · assets/portraits/             the user's original art (64px tiles/tokens)
```

Map text legend (canonical): `#` wall · `.` floor · `+` closed door · `/` open door ·
`@` party start · space = void. Each map `data/maps/<name>.txt` has a sidecar
`data/maps/<name>.json`: `rooms` (name + rect), `interactables` (cell → type/contents),
`encounters` (id → monster list + cells).

## Canonical party (level 1 — starting point; final balancing happens at the table)

| Hero | Class | STR | DEX | CON | INT | WIS | CHA | HP | AC | Speed |
|---|---|---|---|---|---|---|---|---|---|---|
| Stark | Fighter | 16 | 12 | 15 | 8 | 10 | 11 | 13 | 15 | 6 |
| Frieren | Wizard | 8 | 12 | 12 | 17 | 14 | 10 | 8 | 12 | 6 |
| Fern | Wizard (apprentice) | 8 | 14 | 10 | 15 | 12 | 10 | 7 | 12 | 6 |
| Sein | Cleric | 12 | 10 | 14 | 10 | 16 | 12 | 10 | 14 | 6 |

Modifier = `(score − 10) // 2` **but floor-divide toward −∞ is exactly what Python's `//` does —
a happy contrast to GDScript; still worth a negative-score test.** Speed in map squares.

Skills (fully introduced in M6): Stark — Axe (melee, 1d12+STR), Power Strike (2/battle,
2d12+STR) · Frieren — Zoltraan (ranged 6, 1d10+INT), Judradjim (1/battle, 3d6+INT) ·
Fern — Zoltraan (ranged 6, 1d8+INT), Twin Bolt (2/battle, two 1d8+INT) · Sein — Mace (melee,
1d6+STR), Healing Word (3/battle, ranged 6, heals 1d8+WIS).

Monsters: goblin (HP 7, AC 13, +4, 1d6+2, DEX 14, speed 6) · wolf (HP 11, AC 12, +4, 2d4+2) ·
boss "the Ruin's Master" (HP 30, AC 14, +5, 1d10+3, + 2 goblin minions).

## 5e-lite combat rules (fixed decisions)

Initiative d20+DEX once per battle · turn = move up to speed + one action · attack = d20 + mod
vs AC (meet-or-beat), then damage dice + mod · nat 20 = crit (damage dice doubled, mod once),
nat 1 = auto-miss · skills have uses-per-battle · 0 HP = "down", not dead (real rule: death
saves — rule card) · no opportunity attacks/reactions in v1 · combat happens ON the dungeon map.
