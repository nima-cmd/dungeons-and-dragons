# The Adventurer's Table — Design Doc (North Star)

The single reference for *what we are building and what we are deliberately not*. When a feature
idea comes up mid-build, it gets measured against this doc — in scope, or parked for a future
iteration. Kept short on purpose.

## One-line pitch

A D&D tutorial app that teaches you both chairs at the table: first the computer is the Dungeon
Master and teaches you to *play* through a hand-written campaign; then it hands you a generator
that rolls up brand-new adventures forever; and finally you take the DM's chair yourself — running
your own campaign for a party played entirely by the computer.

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

### Guest heroes — the Work-Hub crew

The `nima-cmd/Work-Hub` repo's crew roster (`src/model/characters.js` — Rey, Din Djarin, Yor
Forger, Grogu, and friends) joins the game as **guest heroes**: the D&D app reads a published
`crew.json` from that repo over HTTP (never its code — same "shared data surface" philosophy as
Work-Hub's own Shared Data Protocol), and a **casting file** in this repo maps each crew member
to a D&D class template. Guests can stand in as party members in any mode and populate NPC seats
in DM Mode. Guest tokens follow the same original-art rule (drawn by us, or a generic guest
token until drawn).

## The rules we teach (5e-lite)

Built on the real D&D 5e core (the freely licensed SRD 5.1), simplified where it teaches better:

- **In:** the six ability scores & modifiers, d20 checks vs DC, advantage/disadvantage,
  initiative, the turn (move + one action), attack roll vs AC, damage dice, HP, simple skills
  with limited uses per battle (spell-slot flavored), monster stat blocks, levels 1→2.
- **Simplified:** no opportunity attacks or reactions; heroes at 0 HP are "down" rather than
  rolling death saves; skills use "uses per battle" instead of full spell slots. Each
  simplification gets a rule card noting what the full tabletop rule is.

## The three modes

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

**Stretch:** a capstone lesson swaps templated narration for a real LLM (the Claude API)
so the generated DM can truly improvise. Optional — the generator must be fully playable without it.

### Mode 3 — The DM's Chair (the second graduation)

The mirror of Mode 1: **you** are the Dungeon Master, and the computer plays **all four heroes**.
You write your own campaign file (the skill Mode 1's finale taught), then *run* it live from a
DM screen: ad-lib narration into the log, call for checks and set their DCs, spring or adjust
encounters, and make rulings. The CPU party makes its own story choices through per-hero
personality profiles, rolls its own checks, and fights its own battles. Finishing a full session
you wrote and ran yourself = you can DM for real people at a real table.

## How the "AI" works (the honest version)

Three small brains, all written by us, none requiring an internet AI:

1. **The DM engine** — a state machine that walks the campaign data: narrate → offer choices →
   resolve checks → trigger encounters → next scene.
2. **Ally AI** — computer-controlled party members pick actions with priority rules
   (*is an ally below half HP and I can heal? → heal. Else attack the weakest enemy in reach.*).
   This is real game AI, the same species used in shipped games.
3. **Enemy AI** — same idea from the monsters' side, flavored per stat block (goblins gang up,
   the boss targets whoever hurt it last).
4. **CPU players** (Mode 3) — the ally AI grown a personality: each hero gets a profile
   (brave / cautious / kind / curious weights) that steers which story choices they pick and how
   they talk at the table, so the party plays believably without a human steering.

## The dungeon, visually — and no game engine

2D top-down battle map: floors/walls/doors from hand-drawn tile art, hero and monster tokens on
the grid. Rooms are hidden until entered (simple room-based fog of war). Combat happens **on the
same map** — no separate battle screen.

**Built from the ground up in Python + Pygame — deliberately no game engine.** We hand-write
the game loop, the renderer, the buttons, the camera: the things an engine does silently. This
is the project's second thesis: by living without an engine once, you learn what an engine *is*.
(Godot learning continues separately in the Frieren RPG — two parallel tracks, no overlap.)
Dungeon maps are plain text files (`#` walls, `.` floors — the classic roguelike way), which
fits the everything-is-data design and makes the generator's output human-readable.

**Ships as a real app:** the final milestone packages the game into a standalone executable
(PyInstaller) with its own icon and desktop entry — no terminal, no "activate the venv first."
(Executables are per-OS: we build for this Linux machine; other OSes would need a build on
that OS. Fine for v1.)

## Iteration 1 — the vertical slice (this project)

**The loop:** pick your hero → the DM narrates and teaches → explore a gridded dungeon → make
checks, fight by real initiative-and-turns rules alongside AI allies → beat the boss, level up,
finish your first match → generate fresh adventures in Mode 2 → then take the DM's chair in
Mode 3 and run a campaign of your own for a CPU party.

## Out of scope — parked for iteration 2+

Not cut. Deliberately sequenced, each a motivating "next win" once this ships:

- **Character interaction, bonds & romance** — party banter between scenes, affinity that grows
  from choices and battles fought together, support-conversation arcs (Fire Emblem-style), and
  romance storylines. The headline of iteration 2 — and the engine is built ready for it: these
  are dialogue scenes and an affinity number, i.e. *campaign data + one new stat*, exactly the
  shapes the engine already speaks. Requested up front (2026-08-06); deliberately kept out of
  the tutorial to protect its focus.
- **Full spellcasting** — spell slots, spell levels, prepared spells.
- **Character creation** — rolling your own hero from scratch (race, class, background).
- **Saving throws & conditions** — poisoned, frightened, prone, etc.
- **A campaign of campaigns** — persistent party that carries loot and levels between generated
  adventures.
- **Sound & music**, **animated tokens**, **multiplayer at one keyboard**.

## Character likenesses & art (the standing rule, restated)

We love these characters and the game should carry their likeness — so **we draw them
ourselves**: original hand-drawn tokens, portraits, and tiles, in our own style, informed by
the characters but never traced or copied, and no copyrighted image file ever enters this repo
(including Work-Hub's character photos — its roster *names* travel, its images don't). Personal
fan art for a personal project. Portrait slots exist on the character sheet and in dialogue so
the likeness art has somewhere to live.

## Anchor references

- [D&D 5e SRD 5.1](https://www.dndbeyond.com/srd) (CC-BY-4.0) — the actual rules text we adapt.
- [D&D Basic Rules (free)](https://www.dndbeyond.com/sources/dnd/basic-rules-2014) — beginner-friendly phrasing of the same core.
- [Pygame docs](https://www.pygame.org/docs/) — our drawing/input library.
- [Program Arcade Games](https://arcade.academy/) & the classic Pygame game-loop pattern — the
  from-scratch fundamentals our early milestones adapt.
- Roguelike dungeon generation (rooms + corridors) — classic technique, adapted gently in M8.
- [PyInstaller docs](https://pyinstaller.org/) — how the game becomes a real app (M10).

## Cross-project notes

- The **grimoire + ledger** pattern continues from `tablet-tool` — this repo has its own.
- Python fundamentals deepen from `tablet-tool`; game-thinking (turns, state, UI) carries over
  from `first-game-frieren-rpg`. Godot itself continues in that repo — the two tracks stay
  parallel on purpose.
- Guest heroes arrive from the `Work-Hub` repo's published crew roster (read-only data surface).
- Hand-drawn tokens and tiles are a chance to use the tablet the `tablet-tool` project tamed.
