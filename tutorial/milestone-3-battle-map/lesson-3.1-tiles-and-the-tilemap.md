# Lesson 3.1 — Tiles & the TileMap: floors, walls, and a tileset of your own art

> **Milestone 3 · Lesson 1 of 5**

## 🎯 Goal
Draw a small original tileset, then get it rendering in a brand-new `scenes/adventure.tscn`
through a **TileMapLayer** — with a `walkable` flag baked into every tile.

## 🧠 New idea: the battle map is a grid of stamps

At a real D&D table, the dungeon is a **battle map**: a gridded mat where one square is five
feet of the world, and the DM draws rooms right on the grid. Our whole milestone is that mat,
digital. The rule of the mat: *everything lives on squares*. Where you can stand, how far you
can move, what you can reach — all counted in squares. Keep that in mind; it shapes every lesson
from here.

In Godot, a grid of repeating art is a **tilemap**. Three pieces, easy to confuse at first:

- A **tile** — one small square image (a patch of stone floor, a slab of wall). Ours are
  **64×64 px**, matching your tokens: one tile = one map square = one token's footprint.
- A **TileSet** — a *resource* (like your `Hero` `.tres` files: data, not a node) that says
  "here is my art and what each tile means." Your tiles all live in **one PNG** called an
  **atlas** — a sprite sheet the TileSet slices into 64×64 cells.
- A **TileMapLayer** — the *node* that paints tiles from a TileSet onto a grid in the world.
  ⚠️ Godot used to have a node just called `TileMap` that held many layers inside itself — it's
  **deprecated** in Godot 4.7. We use one `TileMapLayer` node per layer (old tutorials will show
  the old node; now you know why yours looks different).

And one power feature: a TileSet can carry **custom data layers** — your own named values stored
*on each tile*. We'll add a bool called `walkable`. Floor: true. Wall: false. Later, movement
code just asks the tile "can I stand on you?" — no physics, no colliders. For a turn-based game
this is the long-term-maintainable choice: the map's rules live in the map's data, where you can
see and change them, instead of in invisible collision shapes.

## 👀 See it

Open one of your token PNGs from 2.4 next to any dungeon-crawler screenshot (or the battle-map
photo from session zero). Notice the floor is *quiet* — low contrast, repetitive — while
characters *pop*. That's deliberate stagecraft, and it's your art brief for today: **tiles are
the stage, tokens are the actors.** If a floor tile would look great framed on a wall, it's too
detailed.

## ⌨️ Your turn

**Part A — draw the tileset** (tablet time):

1. Work big (512×512 per tile is comfortable), export small. You need at least **five tiles**:
   stone floor, wall, closed door, open door, and one flavor variant — cracked floor? moss?
   rubble? **Your call** — one small self-directed design decision.
2. Arrange them in **one atlas image** on a 64-px grid — a 4×2 layout (256×128 px) leaves three
   empty cells for later (we'll want one in 3.4). Export as PNG to `assets/tiles/` (a good name:
   `dungeon_tileset.png`).
3. Craft notes: floors should **tile** — test by placing two copies side by side and checking the
   seam. Keep floor edges quiet (detail in the middle, calm at the borders). Walls read best
   clearly darker or lighter than floors. The two door tiles should be obviously the *same door*,
   shut vs. ajar.

**Part B — the scene and the TileSet** (editor time):

4. New scene: **Node2D** root named `Adventure`, saved as `scenes/adventure.tscn`. Add a child
   **TileMapLayer** node named `Map`.
5. With `Map` selected, in the Inspector create a new **TileSet** in its Tile Set property. Open
   it and set **tile size to 64×64** *before* adding art — it slices the atlas at that size.
6. In the **TileSet panel** (bottom of the editor), drag `dungeon_tileset.png` in. Godot offers
   to auto-create tiles from the atlas — accept, then remove any tiles it made from empty cells.
7. Still in the TileSet panel, find **Custom Data Layers** (Inspector side of the TileSet) and
   add one: name `walkable`, type `bool`. Then use the **Select** tool on each tile and set it:
   floor and flavor floor and *open* door → `walkable` on; wall and *closed* door → off.
8. Switch to the **TileMap panel**, pick your floor tile, and paint a rough patch of floor with
   a wall or two — just a doodle, the real dungeon is next lesson. Run the scene (F6).

**Hints**
- If tiles slice wrong (quarter-tiles, offsets), the tile size was set after import — fix the
  TileSet's tile size to 64 and re-check the atlas.
- TileSet *panel* edits the resource (what tiles exist, their data); TileMap *panel* paints them
  into the world. Same bottom dock, two tabs — most early confusion is being in the wrong one.
- Blurry tiles? Pixel art wants **filtering off**: Project Settings → Rendering → Textures →
  Default Texture Filter → Nearest.
- Left-click paints, right-click erases. Ctrl+Z works on painting, too.

## ✅ Done when

Running `scenes/adventure.tscn` shows your hand-drawn floor and wall tiles on the grid, and in
the TileSet panel each tile shows the correct `walkable` value when selected.

Tell Claude **"done with 3.1"**.

---
**Next:** Lesson 3.2 — Paint the tutorial dungeon: rooms, corridors, a boss chamber.
