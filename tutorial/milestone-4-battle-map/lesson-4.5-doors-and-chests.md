# Lesson 4.5 — Doors & chests: things on the map you can interact with

> **Milestone 4 · Lesson 5 of 5**

## 🎯 Goal
Give the map things to *do*: an interact key that opens the doors you placed in 4.2 and
pops open chests from the sidecar — and a tidy way for the map to tell the rest of the game
what just happened.

## 🧠 New idea: the event queue — a plain list where things-that-happened wait

First, the easy half. **Chests live in the sidecar** — a new `interactables` section next to
`rooms`:

```json
"interactables": {
  "17,6":  {"type": "chest", "contents": "a healing potion"},
  "31,18": {"type": "chest", "contents": "50 gold pieces"}
}
```

You know this gotcha from tablet-tool: JSON keys must be strings, so a cell becomes
`"17,6"` — but your whole map speaks `(col, row)` tuples. Convert **once, at load time**:
split each key on the comma, `int()` the halves, and build a dict keyed by real tuples.
After that, lookup is `interactables.get(cell)` and the string format never appears again.
(Doors need no JSON entry at all — they're already *in the grid* as `+`.)

Now the idea that outlives this lesson. When the party opens a chest, `src/dungeon.py`
*could* just `print` it — but the DM engine (M5) wants to narrate it, the party (M7) wants
the potion, and the map should know about none of that. In Godot you'd emit a **signal**.
Pygame has no signals — so we build the from-scratch equivalent, and it's humbler than you'd
guess: **a list of dicts that the caller drains**.

```python
self.events = []                                             # born empty
self.events.append({"type": "chest", "cell": cell,
                    "contents": "a healing potion"})         # the map reports

while dungeon.events:                                        # the caller, each frame
    event = dungeon.events.pop(0)
    print(event)                                             # today: print. M5: narrate.
```

The map *announces*; whoever's listening *decides what it means*. That one-way arrow is the
same decoupling signals gave you — implemented in four lines of list. In M5 the DM engine
drains this exact queue and turns it into typewriter narration. (Your 4.4 room-name `print`
deserves the same treatment — make it a `{"type": "room", "name": ...}` event.)

## 👀 See it

The interact ritual, in words: on an interact keypress, look at the party's cell **and its
4 neighbors** (you can't stand *in* a closed door, so the door you're opening is always
beside you):

```
                 (col, row-1)
(col-1, row)     (col, row)      (col+1, row)         5 cells to check
                 (col, row+1)
```

For each: a `+` in the grid? Toggle it to `/`. A `/`? Toggle back to `+` (doors close too).
A chest in `interactables`? Pop it open. First hit wins.

And here is the payoff planted all the way back in 4.1. The door toggle is one line —
`self.grid[row][col] = "/"` — legal *only because* the grid is lists, not strings. And
because `walkable` answers **from the char**, an open door becomes walkable with **zero
extra code**. No `is_open` flags, no second bookkeeping structure to update, nothing to
forget. You made two design choices in 4.1 for a lesson you hadn't read yet; this is the
lesson.

## ⌨️ Your turn

1. Add `interactables` to `data/maps/tutorial_dungeon.json` — two or three chests on floor
   cells (treasure *in* rooms, ideally one guarding the boss chamber). Load them in the
   `Dungeon` loader, converting `"x,y"` keys to `(x, y)` tuples.
2. Add `self.events = []` to the loader, and an `interact(cell)` method: build the
   5-cell list, walk it, handle the first door or chest found. Doors toggle the grid char;
   both doors and chests append an event dict (give doors an `"open": True/False` so the DM
   can narrate creak vs. slam).
3. Make a chest visible — **your call**: a chest *tile* in the char→tile dict (give chests
   their own map char, and extend the legend), or a small chest *sprite* blitted over the
   floor tile at each chest's cell (sidecar stays the single source of truth). Art either
   way is yours: small, bright against the low-detail floor — treasure should wink at you.
   Draw the open-door `/` tile too (or placeholder-color it): players must *see* the way is
   clear.
4. In `run()`: bind an interact key (E or Space — your table, your ruling), call
   `dungeon.interact(party)`, and each frame drain `dungeon.events` with `print`. Convert
   the 4.4 room reveal into an event while you're in there.
5. Open the boss door, close it behind you (dramatic), loot every chest.

**Hints**
- Opened chests: `dict.pop(cell, None)` removes the chest as it opens — a second press on
  the same cell finds nothing, and (if you chose the sprite road) it stops drawing by
  itself. If you chose the tile road, you'll also flip the grid char back to `.`.
- The neighbor list is just `[(c, r), (c, r-1), (c, r+1), (c-1, r), (c+1, r)]` — party cell
  first, so standing *on* a chest beats a door beside it.
- `KEYDOWN`, again — one press, one interaction, or a held key machine-guns the door
  open-shut.
- Real 5e moment: opening a door is part of your movement, and some checks (a *stuck* door
  wants a STR check!) gate it. Our doors open free — that difference is rule-card material,
  and M7's campaign can still script a locked one.
- Drain with `while` + `pop(0)`, not `for` — if handling an event ever *adds* an event,
  the `for` loop would be iterating a list that's changing under it.

## ✅ Done when

Walking up to a door and pressing interact swings it `+` → `/`, the party can immediately
walk through (and can shut it again); chests print their contents through the event queue
exactly once each. The battle map is alive — it just needs a Dungeon Master.

Tell Claude **"done with 4.5"**.

---
**Next:** Lesson 5.1 — The DM's voice: a narration log with a typewriter effect.
