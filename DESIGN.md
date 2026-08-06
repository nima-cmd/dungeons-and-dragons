# The Adventurer's Table — Design Doc (North Star)

The single reference for *what we are building and what we are deliberately not*. When a feature
idea comes up mid-build, it gets measured against this doc — in scope, or parked for a future
iteration. Kept short on purpose.

## One-line pitch

A D&D tutorial app where the computer is the Dungeon Master: it teaches you the real rules of
Dungeons & Dragons by running you through a hand-written first campaign — then hands you a
generator that rolls up brand-new adventures forever.

## Why this project exists

We've played D&D once and are still learning. Building the app **is** the D&D tutorial: to code a
dice check you must understand a dice check; to code initiative you must understand initiative.
By the time the app works, we know how to play — and we've built the DM who can teach anyone else.

## The feeling we're going for

A cozy table. Parchment, dice you can *see* roll, a DM voice that narrates in a warm typewriter
scrawl. The dungeon looks like a battle map on a real table — top-down, gridded, tokens for the
heroes. Rules appear as little "rule cards" exactly when they matter, never as a manual to read
up front.

## The party (our favorite characters)

Four heroes inspired by *Frieren: Beyond Journey's End*, mapped onto a classic D&D party:

| Hero | Class | Role |
|---|---|---|
| **Stark** | Fighter | Front line, big axe, big HP |
| **Frieren** | Wizard | Offensive magic (Zoltraan!) |
| **Fern** | Wizard (apprentice) | Fast, precise magic |
| **Sein** | Cleric | Healing and support |

The player controls **one** hero (their choice at the start); the computer plays the other three.
**All art is original and hand-drawn by us** (tablet + our drawing skills) — inspired by the
characters, never copied from the show. Same standing rule as the grimoire art.

## The rules we teach (5e-lite)

Built on the real D&D 5e core (the freely licensed SRD 5.1), simplified where it teaches better:

- **In:** the six ability scores & modifiers, d20 checks vs DC, advantage/disadvantage,
  initiative, the turn (move + one action), attack roll vs AC, damage dice, HP, simple skills
  with limited uses per battle (spell-slot flavored), monster stat blocks, levels 1→2.
- **Simplified:** no opportunity attacks or reactions; heroes at 0 HP are "down" rather than
  rolling death saves; skills use "uses per battle" instead of full spell slots. Each
  simplification gets a rule card noting what the full tabletop rule is.

## The two modes

### Mode 1 — The Tutorial Campaign (the teaching run)

A hand-written three-act mini-adventure. The DM is a **scripted engine we write ourselves**: it
reads the campaign from a data file (scenes, choices, checks, encounters) and runs the table —
narrating, asking for rolls, springing fights. Deterministic and inspectable: you can open the
campaign file and see the adventure's skeleton. **Rule cards** pop up the first time each rule
appears. Finishing Act III = you have played your first full match of D&D.

### Mode 2 — The Campaign Generator (the forever mode)

New adventures from nothing: a procedural dungeon (rooms + corridors), encounter and treasure
tables the generator rolls on (exactly like a real DM rolling on tables in the back of the book),
quest templates for the hook, and templated narration to tie it together. Same engine as Mode 1 —
the generator just *writes the campaign data* instead of us.

**Stretch:** a final capstone lesson swaps templated narration for a real LLM (the Claude API)
so the generated DM can truly improvise. Optional — the generator must be fully playable without it.

## How the "AI" works (the honest version)

Three small brains, all written by us, none requiring an internet AI:

1. **The DM engine** — a state machine that walks the campaign data: narrate → offer choices →
   resolve checks → trigger encounters → next scene.
2. **Ally AI** — computer-controlled party members pick actions with priority rules
   (*is an ally below half HP and I can heal? → heal. Else attack the weakest enemy in reach.*).
   This is real game AI, the same species used in shipped games.
3. **Enemy AI** — same idea from the monsters' side, flavored per stat block (goblins gang up,
   the boss targets whoever hurt it last).

## The dungeon, visually

2D top-down battle map in Godot: a TileMap of floors/walls/doors, hand-drawn tile art, hero and
monster tokens on the grid. Rooms are hidden until entered (simple room-based fog of war).
Combat happens **on the same map** — no separate battle screen. This is deliberately different
from the Frieren RPG (3D, separate battle scene): same engine, new muscles.

## Iteration 1 — the vertical slice (this project)

**The loop:** pick your hero → the DM narrates and teaches → explore a gridded dungeon → make
checks, fight by real initiative-and-turns rules alongside AI allies → beat the boss, level up,
finish your first match → then generate a fresh adventure in Mode 2.

## Out of scope — parked for iteration 2+

Not cut. Deliberately sequenced, each a motivating "next win" once this ships:

- **Full spellcasting** — spell slots, spell levels, prepared spells.
- **Character creation** — rolling your own hero from scratch (race, class, background).
- **Saving throws & conditions** — poisoned, frightened, prone, etc.
- **A campaign of campaigns** — persistent party that carries loot and levels between generated
  adventures.
- **Sound & music**, **animated tokens**, **multiplayer at one keyboard**.

## Anchor references

- [D&D 5e SRD 5.1](https://www.dndbeyond.com/srd) (CC-BY-4.0) — the actual rules text we adapt.
- [D&D Basic Rules (free)](https://www.dndbeyond.com/sources/dnd/basic-rules-2014) — beginner-friendly phrasing of the same core.
- [Godot official — Your first 2D game](https://docs.godotengine.org/en/stable/getting_started/first_2d_game/index.html) — 2D nodes, our new ground.
- [Godot — Using TileMaps](https://docs.godotengine.org/en/stable/tutorials/2d/using_tilemaps.html) — the battle map's backbone.
- Roguelike dungeon generation (rooms + corridors) — classic technique, adapted gently in M7.

## Cross-project notes

- The **grimoire + ledger** pattern continues from `tablet-tool` — this repo has its own.
- GDScript fundamentals carry over from `first-game-frieren-rpg` (tracks 1–4); this project goes
  2D where that one went 3D, on purpose — breadth in the same engine.
- Hand-drawn tokens and tiles are a chance to use the tablet the `tablet-tool` project tamed.
