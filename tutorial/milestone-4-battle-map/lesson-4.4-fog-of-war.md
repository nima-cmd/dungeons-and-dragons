# Lesson 4.4 — Fog of war: rooms reveal themselves when entered

> **Milestone 4 · Lesson 4 of 5**

## 🎯 Goal
Start the dungeon in darkness. As the party walks, corridors reveal a few squares around
them — and stepping into a room lights up the *whole room* at once, by name.

## 🧠 New idea: the Python `set` — remembering which cells have been seen

At a real table, the DM doesn't unroll the whole battle map at session start — that would
spoil every surprise. Classic technique: cover the map with paper and slide it back as the
party explores, or draw rooms onto the mat only as they're entered. "You push open the door —
*this* is the Broken Shrine." The reveal is half the drama. That's fog of war, and ours works
the way DMs actually do it: **by room**.

The code question underneath is pure bookkeeping: *which cells has the party seen?* Python
has a collection built for exactly this — the **set**:

```python
visited = set()
visited.add((12, 7))       # a cell is revealed
(12, 7) in visited         # → True — membership test, and it's FAST
visited.add((12, 7))       # again? nothing happens — no duplicates, ever
```

A set is a bag of unique values: no order, no duplicates, and `in` checks are near-instant
no matter how big it grows (a list would rummage item by item — fine at 40 cells, sad at
40,000 when M8 generates big dungeons). Adding something already there is a harmless no-op,
which fits fog perfectly — walking back through a corridor "re-reveals" it for free. And
tuples like `(col, row)` slot straight in as members. Your `(col, row)`-as-truth choice from
4.3 keeps paying rent.

The reveal rule, run after every step:

- **In a room?** Check the party's cell against each room rect from the 4.2 sidecar. If
  it's inside a room you haven't revealed yet: add *every* cell of that rect to `visited`
  (two nested `range`s) and announce the name — a `print` today; in M5 the DM will narrate
  it in the log, which is why rooms have names at all.
- **In a corridor?** Reveal a small radius around the party — a little pool of torchlight
  moving with them.

## 👀 See it

The helper this lesson runs on — a rect and a cell, four comparisons:

```
rect_contains([14, 3, 7, 7], (16, 5))          rooms rect: x, y, w, h
  →  14 <= 16 < 14+7  and  3 <= 5 < 3+7   →  True
```

Note the asymmetry: `<=` on the left edge, `<` on the right — `x + w` is the first cell
*past* the room. Get this helper right once and both fog and M7's "party entered the room"
triggers stand on it.

Drawing is subtractive: draw tiles exactly as before, then for every *visible* cell **not**
in `visited`, draw a dark square over it. The map is always fully drawn underneath; the fog
is paint on top.

## ⌨️ Your turn

1. In `src/dungeon.py`, load the sidecar's `rooms` when the map loads (the validator from
   4.2 already knows how — promote that code into the loader).
2. Write `rect_contains(rect, cell)` — a small pure function. Give it a couple of `assert`s
   in the `__main__` block, including a cell exactly on the right edge (the `<` vs `<=`
   trap).
3. Create `visited = set()` and a second set for revealed room *names*. After every
   successful step: room check first (reveal all its cells + print the name, once per room),
   otherwise corridor-reveal a radius around the party. Also run the reveal once at spawn —
   the party arrives with eyes open.
4. **Your call — the torchlight radius.** Radius 1 (a 3×3 pool) is claustrophobic and tense;
   radius 2 (5×5) is a comfortable lantern. Try both, keep what feels like *your* dungeon.
5. In `draw`, after the tiles: for each visible cell not in `visited`, cover it with a dark
   square. The simple honest version is a solid near-black `pygame.Surface((TILE, TILE))`
   blitted over the cell (near-black `(15, 12, 18)` reads better than pure black — the void
   outside the map stays blacker than the fog). *Optional flourish:* make that surface
   `pygame.Surface((TILE, TILE), pygame.SRCALPHA)`, fill it with a color that has an alpha
   like `(10, 8, 12, 235)`, and unexplored cells become a translucent gloom you can barely
   see tiles through. Solid first, flourish after.
6. Walk it: darkness, a moving pool of light down the corridor, then a room *blooms* open.

**Hints**
- Two nested `range`s fill a room: columns `x .. x+w`, rows `y .. y+h` — half-open ranges,
  which is exactly why `rect_contains` uses `<` on the far edge. The same numbers appear in
  both places; if fog reveals a room minus one edge column, revisit the 4.2 rect first, the
  loop second.
- The corridor radius is the same nested-range shape around `(col, row)` — and it will poke
  past the map border at the edges. `visited` holding a few impossible cells like `(-1, 5)`
  hurts nothing (nothing draws there), so clamping is optional. Knowing *why* it's harmless
  is the lesson.
- Reveal-on-spawn matters: without it the game opens on a fully black screen and looks
  crashed.
- The party token draws *after* the fog — the heroes are never fogged.

## ✅ Done when

The dungeon starts dark; corridors reveal a pool of light that follows the party; entering
each room reveals the whole room at once and prints its name exactly once — and rooms you
leave *stay* revealed, like a map being filled in.

Tell Claude **"done with 4.4"**.

---
**Next:** Lesson 4.5 — Doors & chests: things on the map you can interact with.
