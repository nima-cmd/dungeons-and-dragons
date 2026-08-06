# Lesson 2.4 — Tokens: hand-drawn top-down art for each hero

> **Milestone 2 · Lesson 4 of 4**

## 🎯 Goal
Draw four original hero tokens, get them into Godot, and build `scenes/token.tscn` — the piece
that will stand on the battle map.

## 🧠 New idea: the token — a mini for the battle map

At a real table, each hero is a **miniature** (or a cardboard disc) standing on the gridded map.
It doesn't carry the character sheet — it just shows *who* is standing *where*. Our version:
a small **`Node2D` scene** with a `Sprite2D` showing your art. Sheet = Resource (2.1); mini =
Node. Today the two halves meet: the token scene gets an exported `hero: Hero` slot, so every
mini on the map knows which sheet it represents.

`Node2D` is your first 2D node — the 2D sibling of the `Node3D` you used in the Frieren RPG:
a position/rotation/scale in 2D space, for things that *live in the world* rather than in the UI
layer. `Sprite2D` is a Node2D that draws a texture. That's the whole scene.

First, the art. Craft notes for tokens that *read* on a busy map:

- **Work big, export small.** Draw at 512×512, export/scale to **64×64**. Detail that vanishes
  at 64px was never needed; drawing big keeps your linework comfortable.
- **Circular, miniature-style portrait** — top-down or three-quarter head-and-shoulders inside a
  circle, like a board-game piece.
- **Bold silhouette + strong rim.** A thick outline or bright ring around the circle is what
  separates a token from a dungeon floor. Squint test: at actual size, can you still tell who's who?
- **Distinct palette per hero** — your call (one small self-directed design decision). Maybe
  Stark warm red, Frieren white-and-silver… whatever reads instantly as four different people.
- **Transparent PNG background** — only the circle is opaque, so tokens sit cleanly on any tile.
- Original art, as always: *inspired by* the characters, drawn by you, never copied from the show.

## 👀 See it

Before drawing all four, do one quick Stark and test it: scale your canvas view down to actual
64px size (or export once and open the file small). If the silhouette and rim survive, your
style works — draw the other three in it. Cheaper than discovering it after four finished tokens.

## ⌨️ Your turn

1. Draw the four tokens (tablet time!). Export as 64×64 transparent PNGs into `assets/tokens/`:
   `stark.png`, `frieren.png`, `fern.png`, `sein.png`.
2. Back in Godot, the FileSystem dock picks them up and imports them — default 2D settings are
   fine, nothing to change.
3. Create `scenes/token.tscn`: a `Node2D` root named `Token` with a `Sprite2D` child.
4. Attach `scripts/token.gd` with two `@export` vars: `hero: Hero` and `texture: Texture2D`.
   In `_ready()`, push the exported texture into the Sprite2D. (Per-instance texture is the
   simple v1 — when monsters arrive in M5 we'll revisit.)
5. Add `func setup(new_hero: Hero) -> void` that stores the hero — one line for now. Combat will
   call it in M5 when it places tokens by code instead of by hand.
6. Verify visually: make a throwaway scene, instance `token.tscn` four times, and for each
   instance set its `texture` to one PNG and its `hero` to the matching `.tres` — both in the
   Inspector, no code. Spread them out and F6.

**Hints**
- Instancing a scene inside another: the chain-link "Instantiate Child Scene" button above the
  scene tree, or drag the `.tscn` from the FileSystem dock into the viewport.
- Four tokens stacked at (0,0)? Node2Ds spawn at the origin — drag them apart, and drag them
  toward the viewport's center if F6 shows empty space (the visible area starts at the top-left).
- If a sprite is blank, check that `_ready()` actually assigns to the *Sprite2D's* texture —
  the exported var on the script and the sprite's own property are two different slots.
- Exported `Resource` vars are picky: the `hero` slot only accepts `Hero` resources, which is
  `class_name` quietly protecting you.
- The throwaway test scene can be deleted afterward — or keep it; a token lineup is a handy
  test bench for M3.

## ✅ Done when

F6 shows all four hand-drawn tokens side by side, each readable at a glance, and clicking a token
instance in the editor shows its matching hero `.tres` in the `hero` slot. The party has sheets,
a sheet-viewer, and minis — M3 builds them a dungeon to stand in.

Tell Claude **"done with 2.4"**.

---
**Next:** Lesson 3.1 — Tiles & the TileMap — floors, walls, and a tileset of your own art.
