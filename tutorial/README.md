# The Tutorial — building The Adventurer's Table from scratch

This folder holds the **lessons**. You read them while Claude guides you live in chat. You type
the code; Claude explains, hints, and reviews — but does **not** hand you finished programs.
That's the whole point: you're learning by building.

This project teaches three things at once, on purpose:

1. **How to play D&D** — every rule the app teaches, *you* learn first (you can't code
   initiative without understanding initiative).
2. **How to build a game from the ground up — no game engine.** Python + Pygame, which means
   *you* write the game loop, the renderer, the buttons, the camera: the things an engine does
   silently. By the end you'll know what an engine actually is, by having been one.
3. **How to run D&D as a Dungeon Master** — near the end you take the DM's chair, running your
   own campaign for a party played entirely by the computer.

And it ends as a **real app**: the final milestone packages the game into a standalone
executable with its own icon — double-click and play.

## How a lesson works

Every lesson file follows the same shape so you always know where you are:

1. **🎯 Goal** — the one small thing this lesson achieves.
2. **🧠 New idea** — the single new concept (a D&D rule, a Python/Pygame tool, or both).
3. **👀 See it** — something to run or look at, so the idea is concrete before you code.
4. **⌨️ Your turn** — the tiny bit *you* type. Hints, not solutions.
5. **✅ Done when** — how you know it worked. When it does, tell Claude and the ledger updates.

Each lesson teaches **one** idea and produces just a few lines of code. Small on purpose.
(Authoring rules and canonical data live in [`authoring-spec.md`](authoring-spec.md) — the
series bible.)

## The map

### M0 — Session Zero (learn the game, set the table)
No code until you've *played*. Ends with Python ready and a window on screen.
- **0.1** What D&D actually is — the DM, the players, the loop of play
- **0.2** The d20 core — checks, DCs, advantage & disadvantage
- **0.3** Reading a character sheet — the six abilities, modifiers, HP, AC
- **0.4** Play a scene on paper — Claude DMs, you play, no code at all
- **0.5** Set the table — a virtualenv, Pygame, and your first window

### M1 — The Dice Bag
The heart of D&D as a pure-Python module, tested in the terminal you know.
- **1.1** Roll a die — `src/dice.py` and the self-test block
- **1.2** Roll notation — parse `"2d6+3"` like the books write it
- **1.3** The check — roll vs DC, advantage & disadvantage in code
- **1.4** The dice REPL — a tiny terminal dice tower, yours forever

### M2 — The Game Loop & the Screen
What every engine hides, hand-written: the heartbeat of all games.
- **2.1** The heartbeat — events, update, draw, and the clock (+ the `--smoke` flag)
- **2.2** Drawing — surfaces, rects, blit, and the coordinate system
- **2.3** Words on screen — fonts and text rendering
- **2.4** The mouse — clicks, hover, and a Button of your own making
- **2.5** The dice tray — your first real UI: a button, a d20, a result

### M3 — The Party
Your favorite characters become game data.
- **3.1** A hero as data — dataclasses and hero JSON files
- **3.2** The party of four — Stark, Frieren, Fern, Sein
- **3.3** The character sheet panel — a hero rendered on screen (portrait slot included)
- **3.4** Tokens — hand-drawn top-down art, loaded and blitted

### M4 — The Battle Map
The dungeon you can *see* — from a plain text file.
- **4.1** The map as text — `#` walls, `.` floors, loaded to a grid, drawn as tiles
- **4.2** Design the tutorial dungeon — rooms, corridors, a boss chamber
- **4.3** Grid movement & the camera — the party walks, the view follows
- **4.4** Fog of war — rooms reveal themselves when entered
- **4.5** Doors & chests — things on the map you can interact with

### M5 — The Dungeon Master
The scripted brain that runs the table.
- **5.1** The DM's voice — a narration log with a typewriter effect
- **5.2** The adventure as data — scenes in a campaign JSON file
- **5.3** Choices — the DM offers options, the player picks
- **5.4** "Give me a Perception check" — checks wired into scenes, results branch the story
- **5.5** Rule cards — the teaching layer that pops up when a new rule appears

### M6 — Combat, by the Book
Real 5e-lite combat on the battle map, with AI on both sides.
- **6.1** Initiative — everyone rolls, an order forms
- **6.2** The turn — move up to your speed, take one action
- **6.3** The attack roll — d20 + modifier vs AC, then damage dice
- **6.4** Monsters — stat blocks for goblins & friends
- **6.5** Allies think for themselves — priority-rule AI for your party
- **6.6** The enemy fights back — enemy AI, victory & defeat

### M7 — The Tutorial Campaign
Writing the adventure itself — content, not engine.
- **7.1** Act I — arrival, roleplay, and the hook
- **7.2** Act II — into the dungeon (exploration meets combat)
- **7.3** Act III — the boss, the treasure, level 2
- **7.4** Your first match — main menu, then play it start to finish 🎉

### M8 — The Campaign Generator (Mode 2)
A DM that rolls up new adventures forever.
- **8.1** Rooms from nothing — procedural dungeon layout (in glorious ASCII)
- **8.2** Rolling on tables — encounters & treasure, like the back of the book
- **8.3** Quest madlibs — generated adventure hooks
- **8.4** The generated DM — templated narration ties it all together
- **8.5** *(Stretch)* A DM that truly improvises — plugging in the Claude API

### M9 — The DM's Chair (Mode 3)
The second graduation: you run the table, the computer plays the party.
- **9.1** What a DM actually does — rulings, pacing, and DMing a scene for Claude
- **9.2** The crew arrives — guest heroes from your Work-Hub repo, over HTTP
- **9.3** CPU players — personality profiles make the party play itself
- **9.4** The DM screen — your live controls: narrate, call checks, spring encounters
- **9.5** Write your own campaign — a fresh adventure, entirely yours
- **9.6** Run the table — a full session with you in the DM's chair 🎓

### M10 — Ship It
From "a thing that runs in a terminal" to a real app.
- **10.1** One file to run — PyInstaller and the art of bundling data
- **10.2** A real app — your own icon, a desktop entry, and something to show people

## Studying what you've learned

The **Grimoire** tab in `../ledger/index.html` is a running, parchment-themed reference of every
rule, command, and concept from every lesson so far (and every question you've asked along the
way), organized by milestone and explained in terms of this project's actual code. Look things up
anytime, or ask Claude to quiz you on a chapter.

## Tracking progress

The **ledger** (`../ledger/index.html`) is your dashboard. Open it in a browser to see every
lesson, what's done, and what's next. Claude keeps it up to date by editing a small data block
inside that file.

## Where your code lives

`src/` — created in lesson 0.5 along with the virtualenv. Scenes, maps, data, and your art are
created lesson by lesson — the repo starts empty on purpose.
