# Lesson 3.4 — Fog of war: rooms reveal themselves when entered

> **Milestone 3 · Lesson 4 of 5**

## 🎯 Goal
Cover the dungeon in fog on a second TileMapLayer, describe your rooms as data in
`data/rooms.json`, and reveal each room the first time the party steps into it.

## 🧠 New ideas: a fog layer, and rooms as data

**The tabletop rule first.** A DM never shows players the whole map. Classically the dungeon
is hidden — behind a screen, or under paper — and as the party enters each room, the DM reveals
just that room ("you push open the door… torchlight shows a long hall, benches overturned").
The not-knowing *is* the tension. Ours is the room-based version of what video games call
**fog of war**.

**Godot idea — layers stack.** Nothing stops you adding a *second* TileMapLayer above the
first: `Fog`, filled with an opaque dark tile everywhere, hiding the map like the DM's paper.
Revealing a square = **erasing that fog cell** (`fog.erase_cell(cell)`) so the dungeon shows
through. No shaders, no lighting — squares again, all the way down.

**Data idea — the map knows *where* rooms are; JSON says *what* they are.** Those rectangles
you noted in 3.2 become a file, `data/rooms.json`:

```json
[
  { "name": "Entrance Hall", "rect": [2, 2, 8, 6] }
]
```

`rect` is `[x, y, width, height]` in cells. You know JSON from the tablet-tool project — new
today is only *Godot's* way of reading it:

```gdscript
var file = FileAccess.open("res://data/rooms.json", FileAccess.READ)
var rooms = JSON.parse_string(file.get_as_text())
```

Out comes a plain GDScript Array of Dictionaries, ready to loop over — Python's `json.load`,
Godot-flavored. Remember these two lines: **M4 leans hard on this** (the entire campaign will be
a JSON file), and this is your gentle first pass. Why data instead of hardcoding? Same reason as
the tablet-tool config: in M4 these entries grow narration, in M7 a *generator writes this file*.
The engine shouldn't care whether a human or an algorithm authored the rooms.

## 👀 See it

Slide a sheet of paper over your 3.2 pencil sketch and drag it back one room at a time — that's
the whole feature, in paper. Then write `data/rooms.json` from your 3.2 notes (every room,
matching the painted map) and prove the *reading* half alone: temporary `_ready()` code that
loads the file and prints each room's name, run headless —

```bash
flatpak run org.godotengine.Godot --headless --path . --quit-after 2 scenes/adventure.tscn
```

All names printing, no red errors → the M4-critical skill already works, before any fog exists.

## ⌨️ Your turn

1. Add a plain near-black 64×64 tile to your atlas (one of 3.1's spare cells — this is why we
   left room). In the TileSet panel it appears as a new tile; it needs no `walkable` value.
2. Add a second **TileMapLayer** to `Adventure`, named `Fog`, *below* `Map` in the scene tree
   (2D draws tree-order: later siblings paint on top). It can reuse the same TileSet.
3. With the **Rect tool**, paint fog over the whole dungeon on the `Fog` layer — a couple of
   drags in the editor beats writing fill code for a one-time job. Make sure the correct layer
   is selected before painting!
4. In `adventure.gd`: an `@onready` for `Fog`, load `rooms.json` in `_ready()` into a `rooms`
   array, and give each loaded room a `"visited": false` entry.
5. Write `func reveal_room(room)`: two nested `for` loops over the rect's cells (x from `rect[0]`
   for `rect[2]` columns; same idea for y), calling `fog.erase_cell(...)` on each.
6. After every successful step, find which room (if any) contains `party_cell` — `Rect2i` (the
   `Vector2i` of rectangles) is made for this: build one from the four rect numbers and ask
   `.has_point(party_cell)`. First visit → mark visited, reveal the room, and
   `print("Entered: ", room.name)` — in M4, the DM's narration will hook exactly this moment.
7. Corridors aren't in any room, so give the party torchlight: each step, also erase a small
   square of fog around `party_cell` — two more nested loops over offsets. Radius **your call**
   (1 = a 3×3 glow, tight and moody; 2 = 5×5, more generous).
8. Run it. Walk the whole dungeon: rooms should bloom open as you enter, corridors glow around
   you, and unvisited rooms stay dark.

**Hints**
- Fog not covering the map when you run? Check it in the editor with `Map` temporarily hidden
  (eye icon) — and confirm you didn't paint the fog onto `Map` by accident (step 3's classic).
- Fog *under* the floor instead of over it? Scene-tree order: `Fog` must be the later sibling.
- `JSON.parse_string` returns `null` on malformed JSON — a missing comma, usually. Print the
  result while debugging; if it's `null`, the file is the suspect, not your code.
- Rect mismatch — a fog rim left inside a room, or a reveal spilling through a wall — means that
  room's numbers in the JSON don't match the painted map. Hover cells in the editor (the 3.3
  trick) and correct the *data*.
- The torchlight radius can double-erase cells a room reveal already cleared — harmless;
  `erase_cell` on an empty cell does nothing.

## ✅ Done when

Headless run prints every room name at load; playing, the dungeon starts dark, each room reveals
itself (with an `Entered:` print) the first time you step in, and torchlight follows you down
the corridors.

Tell Claude **"done with 3.4"**.

---
**Next:** Lesson 3.5 — Doors & chests: things on the map you can interact with.
