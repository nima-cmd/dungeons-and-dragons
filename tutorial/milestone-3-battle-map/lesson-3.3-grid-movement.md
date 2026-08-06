# Lesson 3.3 — Grid movement: the party token walks square by square

> **Milestone 3 · Lesson 3 of 5**

## 🎯 Goal
Put one token on the map as *the party* and move it one square per key press — floors welcome
it, walls refuse it.

## 🧠 New idea: two coordinate worlds, and a bridge between them

On the tabletop, nobody says "Stark is 830 millimeters from the table edge." They say "Stark is
on *that square*, three squares from the goblin." Squares are the truth; where the miniature
physically sits is just presentation.

Your game has the same two worlds:

- **World pixels** — `Vector2`, like `(832.0, 320.0)`. Where nodes *draw*.
- **Grid cells** — `Vector2i` (the integer Vector2 — no halves, because there's no half-square),
  like `(13, 5)`. Where things *are*, in map squares.

The TileMapLayer is the bridge between them:

```gdscript
map.local_to_map(pixel_pos)   # pixels -> which cell is that? e.g. (832, 320) -> (13, 5)
map.map_to_local(cell)        # cell -> pixel CENTER of that square: (13, 5) -> (864, 352)
```

The design rule that keeps grid games sane: **store the cell; derive the pixels.** The party's
position is one `Vector2i`. To move: change the cell, then place the token at
`map_to_local(cell)`. Never the other way around — if pixels were the truth, one drift of 0.1 px
and "which square am I on?" gets fuzzy. Cells can't be fuzzy.

And the payoff of 3.1's custom data — asking the map "may I stand here?":

```gdscript
var data = map.get_cell_tile_data(cell)   # null if NO tile is painted there
```

A `TileData` object for the tile in that cell — and `data.get_custom_data("walkable")` is your
bool. Note the `null` case: an unpainted cell is off the map, and off the map is *not walkable*.

One party note: in exploration mode the whole party moves as **one token** — like a marching-order
miniature pushed along the map between encounters at a real table. In M5, combat will place all
four heroes as separate tokens on this same grid.

## 👀 See it

In the editor, hover the painted map in the 2D viewport with the TileMap panel open — the status
bar shows the cell under your cursor. Slide along one row: x climbs one per square while y holds.
That pair is a `Vector2i` cell, the exact value your code will store.

## ⌨️ Your turn

1. Instance `scenes/token.tscn` as a child of `Adventure`, named `PartyToken`. Pick whichever
   hero's art leads the march — **your call**.
2. Add four actions in the **Input Map** (you know this from the Frieren project):
   `move_up`, `move_down`, `move_left`, `move_right` — arrow keys and/or WASD.
3. Attach a script to the `Adventure` root: `scripts/adventure.gd`. Give it `@onready`
   references to `Map` and `PartyToken`, and a `var party_cell: Vector2i` — the source of truth.
4. In `_ready()`, set `party_cell` to a floor square in your entrance hall (read its coords off
   the editor hover) and snap the token's `position` to it via the bridge.
5. In `_process()`, check each action with `is_action_just_pressed` (the `just` matters — one
   square per press, not per frame). Each maps to a direction: up is `Vector2i(0, -1)` — y grows
   *downward* in 2D, same as it did in Control-node land.
6. Write `func is_walkable(cell: Vector2i) -> bool` using the two calls from the New idea —
   remember the `null` rule. Only move `party_cell` to the target square if it passes; either
   way, derive the token's `position` from `party_cell`.
7. Make the camera follow: the simplest long-term-honest way is dragging `Camera2D` to be a
   *child of* `PartyToken` (position `(0,0)`, keep a zoomed-in dungeon-crawl zoom ~1). If you
   chose the fixed camera in 3.2, skip this.
8. Run it. Walk everywhere. Try hard to break out — walk into every wall, into a closed door,
   off any map edge you can find.

**Hints**
- Token floating off-square-center? `map_to_local` returns the square's *center* — if the token
  scene's art isn't centered on its own origin, that offset shows here. Fix the token scene, not
  the movement code.
- Moving four squares on one tap = `is_action_pressed` (fires every frame) instead of
  `is_action_just_pressed`.
- `get_custom_data("walkable")` — spelling and case must match the 3.1 layer name exactly.
- Crash reading data on `null`? That's the off-map case — your function must check for null
  *before* asking for custom data.
- **Optional polish (your call):** instead of teleporting the token, tween its `position` toward
  `map_to_local(party_cell)` — `create_tween().tween_property(...)` over ~0.15s. Pure
  presentation: `party_cell` snaps instantly either way; only the drawing glides.

## ✅ Done when

The party token walks square by square across every floor, and walls, closed doors, and map
edges all refuse it — the token never leaves the dungeon.

Tell Claude **"done with 3.3"**.

---
**Next:** Lesson 3.4 — Fog of war: rooms reveal themselves when entered.
