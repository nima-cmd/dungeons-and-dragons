# Lesson 7.1 — Rooms from nothing: procedural dungeon layout

> **Milestone 7 · Lesson 1 of 5**

## 🎯 Goal
Write `scripts/dungeon_generator.gd`: give it a number, get back a brand-new rooms-and-corridors
dungeon — and give it the *same* number twice, get the exact same dungeon twice.

## 🧠 New idea: procedural generation — code that makes content

Everything you've built so far runs content a *person* made: you painted the dungeon in 3.2, you
wrote the campaign in M6. Here's Mode 2's whole thesis, and it's worth saying out loud: **the
engine doesn't care who made the content.** `set_cell` paints a floor whether you clicked it or a
loop chose it; the fog code reveals whatever rooms are in its data. So if we write code that
*makes* the content, we get new dungeons forever. That's procedural generation, and it's how
roguelikes have conjured infinite dungeons since the 1980s.

The classic rooms-and-corridors recipe, four steps:

1. **Roll rooms.** Pick a random position and a random size (within a min/max range), inside the
   map bounds. That's a candidate room.
2. **Validate.** Does it overlap a room you already placed? Throw it back and roll again. This is
   the **generate-then-validate** mindset — don't try to *compute* a good placement, just roll
   candidates and reject the bad ones. One trap: if the map is too full to fit another room, the
   reroll loop never ends — the classic procgen bug. The fix is a **retry budget**: cap the
   attempts (say 100) and settle for fewer rooms if you run out.
3. **Connect.** Draw a corridor from each room's center to the next room's center. An **L-shape**
   is all you need: walk horizontally to the target column, then vertically to the target row.
   Coin-flip which leg goes first — that alone adds pleasing variety.
4. **Paint.** Start with the whole map as solid wall, then **carve** the floors out (rooms +
   corridors). Carving is much cleaner than placing floors and then computing which cells need
   walls around them — the walls are simply everything you didn't carve.

Two new tools make this comfortable:

- **`Rect2i`** — a rectangle of whole numbers, perfect for rooms on a grid:
  ```gdscript
  var room = Rect2i(Vector2i(4, 3), Vector2i(8, 6))   # position, size
  room.get_center()          # → Vector2i — where corridors connect
  room.grow(1)               # → the same rect, expanded 1 cell on every side
  room.intersects(other)     # → true if the two rects overlap
  ```
  The `grow(1)` is the overlap-check trick: test the *grown* rect so rooms can't sit flush
  against each other — no kissing rooms, every room keeps its own walls.
- **`RandomNumberGenerator`** — your own private dice, with a **seed**:
  ```gdscript
  var rng = RandomNumberGenerator.new()
  rng.seed = 48291
  rng.randi_range(1, 6)      # same seed → same sequence of "random" numbers, forever
  ```
  A seed makes randomness *reproducible*: the same seed replays the exact same choices, so the
  whole dungeon collapses into one shareable number. Roguelike players trade dungeons this way —
  "try seed 48291!" This is also why the generator gets its own `rng` instead of using `Dice`:
  the *dungeon* should be reproducible, but the dice at the table should stay lucky.

## 👀 See it

Before any tilemap, we'll print dungeons as ASCII — `#` wall, `.` floor. Something like:

```
##############################
#######......################
#######......####........####
#######......####........####
#######...........#......####
######################.######
####......############.######
####......############.######
####..................#######
##############################
```

Squint: three rooms, two L-corridors. This is the whole algorithm made visible, and it's how
you'll verify — a printed map is far more precise than eyeballing tiles.

## ⌨️ Your turn

1. Create `scripts/dungeon_generator.gd` with `class_name DungeonGenerator extends RefCounted`.
   `RefCounted` is new: it's the base for pure-logic objects that need no scene tree and no
   file on disk — you just make one with `DungeonGenerator.new()`. Right for a worker like this.
2. Constants at the top: map size (match your 3.2 map, ~30×20), a target room count (5–7), min
   and max room size (3×3 up to maybe 9×7), and a retry cap. **Your call** on the exact numbers —
   you'll tune them once you can see maps.
3. Members: an `rng: RandomNumberGenerator`, an `Array[Rect2i]` of rooms, and a floor-cell
   collection — a `Dictionary` keyed by `Vector2i` (cell → `true`) works beautifully as a set.
4. Write `generate(seed_value: int)`: set `rng.seed`, clear everything, then the four steps.
   Rooms first: a `while` loop that keeps a *tries* counter, rolls a candidate `Rect2i`, checks
   `candidate.grow(1).intersects(...)` against every accepted room, and stops at either enough
   rooms or the retry cap.
5. Carve each accepted room's cells into the floor dictionary. Then corridors: for each
   consecutive pair of rooms, take both `get_center()`s and carve the L — one loop over the x
   span, one over the y span, coin flip (`rng.randi_range(0, 1)`) for which leg goes first.
6. Add `print_ascii()`: two nested loops build one `String` per row (`#` or `.` per cell) and
   print it.
7. Verify headless: a temporary `_ready()` in the main menu script that makes a generator and
   prints seeds 1 through 5, then **seed 42 twice**. Run with the usual
   `flatpak run org.godotengine.Godot --headless --path . --quit-after 5 scenes/main_menu.tscn`.
8. Now paint one for real: temporarily make `adventure.tscn` fill its TileMapLayer with wall
   tiles over the whole map rect, then `set_cell` a floor tile at every carved cell.
9. The payoff hiding in step 4: your rooms array is **already the fog-of-war data**. Add a
   `get_rooms_data()` that returns the rooms in the same shape as `data/rooms.json` from 3.4,
   feed it to your fog code, and watch generated rooms reveal themselves — for free.
10. Walk it. Your party, in a dungeon no one designed.

**Hints**
- Bounds: a room must leave at least 1 cell of wall at every map edge — position from 1, and
  position + size at most map-size − 1. Off-by-one here = rooms bleeding off the map.
- Corridor loops: the two centers can be in either order, so loop from `min(a, b)` to
  `max(a, b)` inclusive — a backwards `range` silently does nothing.
- If every seed prints the *same* map, you're probably reseeding somewhere or using the global
  `randi_range` instead of `rng.randi_range` — every roll must go through `rng`.
- Maps look like one giant blob? Your min/max sizes are too big for the map, or the grow-margin
  check isn't being applied. Shrink and reprint — tuning by eye is the workflow.

## ✅ Done when

Seeds 1–5 print five *different* ASCII dungeons, seed 42 twice prints two *identical* ones, and
you've walked a generated dungeon in-game with fog revealing its rooms.

Tell Claude **"done with 7.1"**.

---
**Next:** Lesson 7.2 — Rolling on tables: encounters & treasure.
