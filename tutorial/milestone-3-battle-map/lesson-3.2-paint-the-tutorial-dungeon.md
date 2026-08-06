# Lesson 3.2 — Paint the tutorial dungeon: rooms, corridors, a boss chamber

> **Milestone 3 · Lesson 2 of 5**

## 🎯 Goal
Design a real dungeon on paper the way a DM does, then paint it onto your TileMapLayer — the
actual map the tutorial campaign will play out on.

## 🧠 New idea: dungeon design is a DM skill

Before a session, a tabletop DM sketches the dungeon on graph paper: rooms as rectangles,
corridors as lines, notes in the margins ("goblins here", "locked!"). The map *is* adventure
design — it decides pacing (corridors build tension, rooms release it), difficulty (a narrow
corridor protects your wizards; an open hall doesn't), and choice (a branch means the players
decide, and player choice is the heart of D&D).

The craft rules for a good first dungeon, straight from the DM playbook:

- **An entrance hall** — a safe-ish first room to arrive in and learn the controls.
- **3–4 rooms of different sizes** — variety makes a map feel like a place, not a diagram.
- **Corridors 1–2 squares wide** connecting them — narrow on purpose; chokepoints matter once
  combat arrives in M5.
- **A larger boss chamber at the far end** — the finale needs room to maneuver.
- **At least one loop or branch** — never a single straight line. A fork the player chooses at
  is worth three rooms they merely walk through.

About **~30×20 squares** total. Small is right: this one map hosts the whole M6 tutorial
campaign — Act II will hang its story on these exact rooms.

There's no new code today — the new Godot skill is fluency with the **TileMap painting tools**
(and a first **Camera2D**, so you can actually see your creation when it runs).

## 👀 See it

Grab real paper (graph paper if you have it) and sketch the dungeon first — every DM does, and
it's ten times faster to iterate in pencil than in tiles. Rectangles for rooms, single lines for
corridors, a star on the boss chamber, a door mark at each room mouth. When a layout feels good,
**label each room and jot its rough rectangle in grid squares** — "Entrance Hall: starts about
(2,2), roughly 8×6". Keep that note safe: in 3.4 those rectangles become data in a JSON file.

## ⌨️ Your turn

1. Sketch on paper until the layout satisfies the checklist above. **Your call** on the whole
   shape — this is *your* dungeon, the biggest design decision in the milestone.
2. In `scenes/adventure.tscn`, clear the 3.1 doodle and paint for real. Learn the toolbar in the
   TileMap panel as you go:
   - **Paint** for corridors and touch-ups; hold **Shift** while dragging for straight lines.
   - **Rect** tool for room floors — drag a rectangle, done. Fastest way to rough in every room.
   - Right-click (or the eraser toggle) to remove; **picker** (eyedropper) to grab a tile already
     on the map instead of hunting the atlas.
3. Suggested order: all floor rectangles first → corridor floors → then walls *around* every
   floor edge (one solid ring — no gaps, or the party will stroll into the void in 3.3).
4. Place a **closed door tile** at doorways — at least the boss chamber's mouth, more if you like.
   Sprinkle your flavor tile where it tells a story (cracks near the boss? moss by the entrance?).
5. Keep floors near the map origin (positive coordinates, roughly x 0→30, y 0→20) — cell
   coordinates stay simple for the data work coming in 3.4.
6. Add a **Camera2D** node to `Adventure`. A world through a camera is new in 2D but works like
   you'd guess: its **Position** is where it looks, **Zoom** is how close (below 1.0 = further
   out, more map on screen). Set position around the map's middle and zoom so you can survey your
   work, and run the scene.
7. **Your call:** fixed whole-map camera vs. a camera that follows the party. Following is the
   classic dungeon-crawl feel and pairs beautifully with fog of war — we recommend it, and 3.3
   sets it up. Today's survey camera is scaffolding either way.

**Hints**
- The map center in pixels ≈ (squares_wide × 64 / 2, squares_tall × 64 / 2) — for 30×20 that's
  around (960, 640).
- A 30×20-square map won't fit a 1152×648 window at zoom 1 — that's ~18×10 squares. Zoom around
  0.5 to survey it all.
- Don't gold-plate the paint job. Rooms will gain their *meaning* (names, story, monsters) as
  data and narration in later lessons — today is geometry.

## ✅ Done when

Running the scene shows a complete walled dungeon — entrance hall, 3–4 rooms, connecting
corridors, boss chamber, at least one branch or loop — and you have a written note of each
room's name and rough rectangle.

Tell Claude **"done with 3.2"**.

---
**Next:** Lesson 3.3 — Grid movement: the party token walks square by square.
