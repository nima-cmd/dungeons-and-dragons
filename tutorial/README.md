# The Tutorial — building The Adventurer's Table from scratch

This folder holds the **lessons**. You read them while Claude guides you live in chat. You type
the code; Claude explains, hints, and reviews — but does **not** hand you finished programs.
That's the whole point: you're learning by building.

This project teaches three things at once, on purpose:

1. **How to play D&D** — every rule the app teaches, *you* learn first (you can't code
   initiative without understanding initiative).
2. **How to build a 2D game in Godot** — new ground (TileMaps, Resources, state machines,
   procedural generation) on top of what the Frieren RPG already taught you.
3. **How to run D&D as a Dungeon Master** — the final milestone puts you in the DM's chair,
   running your own campaign for a party played entirely by the computer.

## How a lesson works

Every lesson file follows the same shape so you always know where you are:

1. **🎯 Goal** — the one small thing this lesson achieves.
2. **🧠 New idea** — the single new concept (a D&D rule, a Godot tool, or both), in plain language.
3. **👀 See it** — something to run or look at, so the idea is concrete before you code.
4. **⌨️ Your turn** — the tiny bit *you* type. Hints, not solutions.
5. **✅ Done when** — how you know it worked. When it does, tell Claude and the ledger updates.

Each lesson teaches **one** idea and produces just a few lines of code. Small on purpose.

## The map

### M0 — Session Zero (learn the game, set the table)
No code until you've *played*. Ends with the Godot project existing.
- **0.1** What D&D actually is — the DM, the players, the loop of play
- **0.2** The d20 core — checks, DCs, advantage & disadvantage
- **0.3** Reading a character sheet — the six abilities, modifiers, HP, AC
- **0.4** Play a scene on paper — Claude DMs, you play, no code at all
- **0.5** Create the Godot project — 2D this time

### M1 — The Dice Bag
The heart of D&D as an autoload everybody can reach.
- **1.1** Roll a die — `randi_range` and the `Dice` singleton
- **1.2** Roll notation — parse `"2d6+3"` like the books write it
- **1.3** The check — roll vs DC, advantage & disadvantage in code
- **1.4** The dice tray — a button, a roll, a result on screen

### M2 — The Party
Your favorite characters become game data.
- **2.1** A hero as data — your first custom Resource
- **2.2** The party of four — Stark, Frieren, Fern, Sein as `.tres` files
- **2.3** The character sheet panel — a hero rendered as UI
- **2.4** Tokens — hand-drawn top-down art for each hero

### M3 — The Battle Map
The dungeon you can *see*.
- **3.1** Tiles & the TileMap — floors, walls, and a tileset of your own art
- **3.2** Paint the tutorial dungeon — rooms, corridors, a boss chamber
- **3.3** Grid movement — the party token walks square by square
- **3.4** Fog of war — rooms reveal themselves when entered
- **3.5** Doors & chests — things on the map you can interact with

### M4 — The Dungeon Master
The scripted brain that runs the table.
- **4.1** The DM's voice — a narration log with a typewriter effect
- **4.2** The adventure as data — scenes in a campaign JSON file
- **4.3** Choices — the DM offers options, the player picks
- **4.4** "Give me a Perception check" — checks wired into scenes, results branch the story
- **4.5** Rule cards — the teaching layer that pops up when a new rule appears

### M5 — Combat, by the Book
Real 5e-lite combat on the battle map, with AI on both sides.
- **5.1** Initiative — everyone rolls, an order forms
- **5.2** The turn — move up to your speed, take one action
- **5.3** The attack roll — d20 + modifier vs AC, then damage dice
- **5.4** Monsters — stat blocks for goblins & friends
- **5.5** Allies think for themselves — priority-rule AI for your party
- **5.6** The enemy fights back — enemy AI, victory & defeat

### M6 — The Tutorial Campaign
Writing the adventure itself — content, not engine.
- **6.1** Act I — arrival, roleplay, and the hook
- **6.2** Act II — into the dungeon (exploration meets combat)
- **6.3** Act III — the boss, the treasure, level 2
- **6.4** Your first match — main menu, then play it start to finish 🎉

### M7 — The Campaign Generator (Mode 2)
A DM that rolls up new adventures forever.
- **7.1** Rooms from nothing — procedural dungeon layout
- **7.2** Rolling on tables — encounters & treasure, like the back of the book
- **7.3** Quest madlibs — generated adventure hooks
- **7.4** The generated DM — templated narration ties it all together
- **7.5** *(Stretch)* A DM that truly improvises — plugging in the Claude API

### M8 — The DM's Chair (Mode 3)
The second graduation: you run the table, the computer plays the party.
- **8.1** What a DM actually does — rulings, pacing, and DMing a scene for Claude
- **8.2** The crew arrives — guest heroes from your Work-Hub repo, over HTTP
- **8.3** CPU players — personality profiles make the party play itself
- **8.4** The DM screen — your live controls: narrate, call checks, spring encounters
- **8.5** Write your own campaign — a fresh adventure, entirely yours
- **8.6** Run the table — a full session with you in the DM's chair 🎓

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

The repo root **is** the Godot project (created in lesson 0.5). Scenes, scripts, data, and your
art are created lesson by lesson — it starts empty on purpose.
