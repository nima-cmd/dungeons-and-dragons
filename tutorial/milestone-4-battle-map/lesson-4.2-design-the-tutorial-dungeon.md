# Lesson 4.2 — Design the tutorial dungeon: rooms, corridors, a boss chamber

> **Milestone 4 · Lesson 2 of 5**

## 🎯 Goal
Author the real thing: `data/maps/tutorial_dungeon.txt`, the dungeon the whole tutorial
campaign (M7) happens in — plus a sidecar JSON that names its rooms. No new Python today;
today you're the DM at the drafting table.

## 🧠 New idea: dungeon design is DM craft

Before a session, a real DM sits down with graph paper and *designs* the dungeon — and there
are craft rules for what makes one fun to explore rather than a chore:

- **Rooms are where things happen; corridors are the suspense between them.** Vary the room
  sizes and shapes — a dungeon of identical boxes feels like a spreadsheet.
- **At least one loop or branch.** A straight corridor of rooms gives the party no choices —
  and choices are the whole game. Even one alternate route ("do we take the left passage or
  the right?") changes how exploration *feels*.
- **The boss lives far from the front door**, behind a door, in the biggest chamber — the
  dungeon should build toward it.
- **Doors create drama.** A closed door is a question: what's behind it? Ours are `+` in the
  legend — and note your 4.1 `walkable` already treats them as solid. Until 4.5 teaches the
  party to open doors, they're walls with foreshadowing.

The second half of the idea: the text map knows *where* everything is, but not what anything
*is called*. That lives in a **sidecar JSON** — `data/maps/tutorial_dungeon.json` next to the
`.txt`, same name, different suffix (the pattern every map in this project follows). Today it
holds `rooms`: each room's name plus its rectangle as `[x, y, w, h]` in cell coordinates.
Those named rects are load-bearing: 4.4's fog of war reveals a *room* at a time, and the M7
campaign will say things like "when the party enters the Broken Shrine…".

## 👀 See it

Paper first — really. Sketch the dungeon on grid/graph paper (or a quick tablet sketch):
rooms as rectangles, corridors as lines, `@` at the entrance, a star on the boss chamber.
Play-test it with your eyes: trace the party's walk from `@` to the boss. Where do they
choose? Where would *you* put a chest? Ten minutes of paper saves an hour of retyping.

A sidecar's shape (fragment, not your data):

```json
{
  "rooms": [
    {"name": "Entrance Hall", "rect": [2, 2, 8, 6]},
    {"name": "Broken Shrine", "rect": [14, 3, 7, 7]}
  ]
}
```

## ⌨️ Your turn

1. Sketch on paper: an entrance hall, 3–4 more rooms of *varied* sizes, corridors 1–2 cells
   wide, at least one loop or branch, and a big boss chamber far from the entrance behind a
   `+` door. (One or two more `+` doors elsewhere if they add drama — your dungeon.)
2. Type it: `data/maps/tutorial_dungeon.txt`, about **40 wide × 24 tall**, in your text
   editor — which is the whole point of the format. Walls `#`, floors `.`, doors `+`, one
   `@`, spaces for the void outside the walls.
3. Give the tile dict a `+` entry so doors draw (a placeholder color or a quick door tile —
   the open-door `/` art waits for 4.5).
4. Write the sidecar `data/maps/tutorial_dungeon.json` with a `rooms` list: every room gets
   a `name` (flavorful! M7 will speak these aloud) and its `[x, y, w, h]` rect, counted in
   cells — the *floor area*, not the walls around it.
5. Extend the `__main__` block in `src/dungeon.py` into your first tiny **validation tool**:
   load the map *and* its sidecar, print the room count, and for every room `assert` the
   rect lies inside the map bounds. Data you wrote by hand deserves a robot that checks it.
6. Point `run()` at the new map and look at it.

**Hints**
- Counting cells for rects is fiddly. Your editor's column indicator (bottom bar) is the
  tool: put the cursor on a room's top-left floor cell — but editors count from 1 and grids
  from 0, so subtract one. Off-by-one here shows up in 4.4 as fog revealing a room minus its
  edge.
- The bounds assert is four comparisons per room: `x` and `y` at least 0, `x + w` within
  `width`, `y + h` within `height`. `assert` takes a message too:
  `assert x + w <= d.width, f"{name} sticks out"` — future-you says thanks.
- When you run it, the window shows only the top-left ~20×11 cells of your 40×24 dungeon —
  a 1280-px window can't show a 2560-px map. **That's correct**, not a bug: it's exactly the
  problem the camera solves next lesson.
- Verify by eye in the *editor* too: trace the walk from `@` to the boss door once more in
  the final text. Typos love corridors.

## ✅ Done when

The validator prints your room count with no assertion failures, the window shows the
dungeon's top-left corner in tiles, and you can trace a path from `@` to the boss chamber —
with at least one fork where a party would have to choose.

Tell Claude **"done with 4.2"**.

---
**Next:** Lesson 4.3 — Grid movement & the camera: the party walks, the view follows.
