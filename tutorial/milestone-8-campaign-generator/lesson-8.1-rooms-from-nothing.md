# Lesson 8.1 — Rooms from nothing: procedural dungeon layout (in glorious ASCII)

> **Milestone 8 · Lesson 1 of 5**

## 🎯 Goal
Create `src/generator.py`: a function that invents a brand-new dungeon — rooms and corridors
carved out of solid rock — in the exact same ASCII text format your map loader already reads.

## 🧠 New ideas: procedural generation, generate-then-validate, and seeds

Milestone 8's whole thesis in one sentence: **your DM engine doesn't care who wrote the campaign
data.** It reads maps, tables, and scenes from files — it never asks whether a human typed them.
So a program that *writes* that data is, functionally, a DM who invents adventures. This
milestone builds that program, and it starts with the dungeon itself.

**Procedural generation** means creating content from rules + randomness instead of by hand.
The algorithm we'll use is the classic *rooms-and-corridors* method — the same one the earliest
roguelike games used, and they used ASCII maps too. Our maps are plain text (`#` and `.`), which
means our generator gets a delightful superpower: **it can literally print its dungeons to the
terminal.** No renderer needed to check your work — just look.

The recipe:

1. **Start with a grid that is all `#`.** Solid rock, wall to wall. We *carve* rooms out of it
   rather than building walls around open space — and that choice matters. With carving,
   everything you don't touch is automatically a wall: a bug gives you *too little dungeon*,
   never a hole leaking into the void. Validity is the default state. (Wall-building is the
   opposite: forget one wall segment and the party strolls off the map.)
2. **Roll rooms.** Pick a random width and height between size bounds, and a random position.
   If the new room overlaps an existing one (with a 1-tile margin, so rooms never share a wall),
   **reject it and roll again**. This roll → check → keep-or-toss rhythm is the
   **generate-then-validate** mindset, and it's the beating heart of most procedural generation:
   it's far easier to check whether a random thing is valid than to construct only valid things.
3. **Cap the attempts — a retry budget.** Here's the classic trap: `while len(rooms) < 6:` keeps
   rolling until it succeeds… and if the grid is too crowded to *ever* fit a sixth room, it rolls
   **forever**. The fix has a name — a **retry budget**: allow, say, 100 total attempts, and stop
   when you run out, keeping however many rooms fit. A dungeon with 5 rooms is fine; a frozen
   game is not.
4. **Carve, then connect.** Turn each accepted room's cells to `.`, then join each room's center
   to the *next* room's center with an **L-corridor**: walk horizontally, then vertically (one
   bend, like the letter L). Flip a coin for whether horizontal or vertical goes first — that one
   coin flip is surprisingly good at making layouts feel varied.

The second new idea is **seeds**. So far you've used `random.randint(...)` — the module-level
dice, which Python secretly seeds from the clock, different every run. But you can also make your
own private generator:

```python
rng = random.Random(seed)     # your own dice, seeded on purpose
rng.randint(1, 20)            # same methods you know
```

Same seed in → **exact same sequence of rolls out** → *exact same dungeon*. This is how
roguelikes let players share dungeons as a single number ("try seed 48291!"), and it's also your
best debugging friend: a broken dungeon you can regenerate at will is a dungeon you can fix.

## 👀 See it

What a generated dungeon looks like, printed straight from the terminal (small one, 3 rooms):

```
########################
#####..........#########
#####..........#########
#####.....@....#########
#####......#####...#####
###########....#...#####
#######......###...#####
#######.####.###...#####
#######.####.###########
#######......###########
########################
```

Rooms, corridors, a party start — invented by dice, readable by the map loader you wrote in
Milestone 4. Run it again with a different seed: a different dungeon. Same seed: the same one,
forever.

## ⌨️ Your turn

1. Create `src/generator.py`. Decide your dungeon dimensions and room-size bounds as constants
   at the top — grid size, min/max room width/height, target room count. **Your call** — start
   around 40×24 with rooms 4–8 wide and tune to taste later.
2. Write a small helper `rects_overlap(a, b)` where a rect is `(x, y, w, h)`. Two rects overlap
   unless one is entirely left of / right of / above / below the other — you can write it as one
   `return not (...)` expression. Grow each rect by 1 on every side (the margin) before testing,
   or bake the margin into the comparison.
3. Write `generate_dungeon(seed=None)`:
   - `rng = random.Random(seed)` — and from here on, **every** roll goes through `rng`, never
     the module-level `random` functions, or your seeds silently stop mattering.
   - Build the grid as a list of lists of `"#"` (lists are mutable; strings aren't — join later).
   - The room loop with a retry budget: keep a `rooms` list and an attempt counter; each attempt
     rolls a rect, checks it against every accepted room with your helper, and either keeps it
     or moves on. Stop at your target count *or* when the budget runs out.
   - Carve each room's cells to `"."`, then carve L-corridors between successive room centers
     (`rng.random() < 0.5` decides horizontal-first or vertical-first).
   - Put `@` at the first room's center — the party start, per the map legend.
   - Return a dict shaped like a map + its sidecar from lesson 4.2: the map rows (join each row
     list into a string), and a `rooms` list with a name and rect per room. **This shape is the
     payoff**: your fog of war reveals rooms by rect, so a generated dungeon gets working fog
     *instantly*, with zero new fog code.
4. Add the self-test block: generate dungeons for seeds 1–5 and print each one —
   `"\n".join("".join(row) for row in grid)` or a simple loop. Our map format IS printable;
   enjoy that.
5. Run `python3 -m src.generator` twice. Five dungeons, all different from each other — and
   identical between the two runs.
6. Temporary in-game hook: wherever the adventure screen loads its map, briefly swap in
   `generate_dungeon(seed=1)`'s output (mark it `# TEMP` — lesson 8.4 wires this in properly).
   Run the game and walk the dungeon: floors walkable, walls solid, rooms emerging from the fog.

**Hints**
- Rooms must fit *inside* the outer wall: roll `x` in `1 .. WIDTH - w - 1` (and likewise `y`),
  or your rooms eat the border. `rng.randint` is inclusive on both ends — the 1.1 lesson's
  off-by-one warning applies doubly here.
- Corridor carving is two straight lines: for the horizontal leg, step `x` from
  `min(x1, x2)` to `max(x1, x2)` (inclusive!) at a fixed `y`; the vertical leg mirrors it.
  The only difference between horizontal-first and vertical-first is *which end's* `y`/`x` the
  legs use — sketch it on paper before coding.
- Endless identical dungeons even with different seeds? Something is calling module-level
  `random.*` instead of `rng.*`. Zero rooms ever? Your overlap helper probably returns `True`
  for everything — test it on two rects you can draw by hand.

## ✅ Done when

`python3 -m src.generator` prints five distinct, connected dungeons; the same seed prints the
same dungeon every time; and you've walked a generated dungeon in-game with fog of war revealing
its rooms — using not one line of new rendering code.

Tell Claude **"done with 8.1"**.

---
**Next:** Lesson 8.2 — Rolling on tables: encounters & treasure, like the back of the book.
