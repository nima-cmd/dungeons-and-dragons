# Lesson 3.5 — Doors & chests: things on the map you can interact with

> **Milestone 3 · Lesson 5 of 5**

## 🎯 Goal
Give the map things to *do*: an interact key that opens doors (which become walkable for free)
and opens chests — announced through a signal the future DM will listen to.

## 🧠 New idea: the interactables registry

At the table, this is the loop D&D runs on: the DM describes ("a stout oak door… an ironbound
chest in the corner"), a player says **"I open it"**, the DM resolves what happens. The map
isn't scenery — it's a menu of things to try. Today we build the "I open it" verb.

How does the code know what's where? The same grid-not-physics philosophy as `walkable`: a
**registry** — one Dictionary mapping *cell → what's there*:

```gdscript
var interactables = {
    Vector2i(14, 3): {"type": "door", "open": false},
    Vector2i(6, 9): {"type": "chest", "contents": "potion"},
}
```

Dictionaries you know from the tablet-tool project; the news is that GDScript happily uses a
`Vector2i` as a *key*. Answering "is there something here?" is one lookup — no collision areas,
no groups, just data you can print.

Two payoffs to savor:

- **Doors open by swapping the painted tile.** `set_cell` writes a tile into a cell by its
  atlas coordinates — the code version of the editor's paint tool. And because `walkable` lives
  *on the tile* (3.1), the swapped-in open door is walkable with **zero movement-code changes**.
  That's 3.1's deliberate choice paying out: change what's painted, and the rules of the square
  change with it. This is the moment the milestone was building toward.
- **The map announces, someone else narrates.** Your map script emits a signal
  `interacted(info)` — it doesn't print flavor text or decide what a potion does. In M4 the DM
  engine connects to that signal and does the talking. Signals as *seams between systems* — the
  same pattern as your Frieren battle UI, now between whole layers of the game.

## 👀 See it

Walk into one of your closed doors in the running game. 3.3's movement refuses — correct, and a
little unsatisfying. Now say it like a player at the table: *"I open the door."* There's no key
on the keyboard that means that. Yet. (While you're there, note the door's cell with the editor
hover trick — you're about to need it.)

## ⌨️ Your turn

1. Add an **`interact`** action to the Input Map (E or Space are the classics).
2. **Chest art — your call:** a chest tile in a spare atlas cell (mark it `walkable` so the
   party can stand on it), or a small hand-drawn sprite placed on the map. The tile route is
   less new machinery; the sprite pops more.
3. In `adventure.gd`, declare `signal interacted(info)` and build the `interactables`
   Dictionary: every closed door you painted, plus one or two chests — cells read straight off
   the editor hover. Paint/place the chest visuals to match.
4. On `interact` pressed: gather the party's own cell plus its four neighbors (a small array of
   offsets), and check each against the registry — first hit wins. Chests get opened from their
   own square or beside it; doors, always from beside (you can't stand *in* a closed one).
5. Doors: flip `info.open`, then `set_cell` the open-door tile into that cell. Find the tile's
   **atlas coordinates** by clicking it in the TileSet panel (its cell in your atlas grid —
   e.g. `Vector2i(3, 0)`); `set_cell` also wants a source id — with one atlas it's `0`. Then
   emit `interacted(info)`.
6. Chests: only if not yet opened — mark `info["opened"] = true`, emit the signal, and (for
   now) `print("The chest contains: ", info.contents)`. The real reward and the DM's voice for
   it are M4–M6 work.
7. Run it. Open a door — then *walk through it*, savoring that you changed no movement code.
   Open a chest; open it again (silence — it's already looted). Try interacting at a blank wall
   (nothing, no crash).

**Hints**
- Interact does nothing at a door? Print the party's cell and the registry keys — off-by-one
  cells are near-certain, and `Vector2i(14, 3)` only matches exactly `(14, 3)`.
- Door swaps to the *wrong tile* — recount your atlas grid; atlas coords are `(column, row)` of
  64-px cells, starting at `(0, 0)` top-left.
- Walking through a still-closed-looking door (or bouncing off an open-looking one) means the
  tile swap and the `open` flag disagree — decide which happened and check the other's code.
- For the signal, emit now, listen later: `emit` with the info Dictionary is today's whole job.
  You can prove it fires by temporarily connecting it to a one-line print function in `_ready()`.
- Doors that should *stay* shut (the boss chamber, until the story allows)? A `"locked": true`
  entry in that door's info and an early return — **your call** whether to add it now or when
  the campaign needs it in M6.

## ✅ Done when

E (or your key) opens adjacent doors — which the party can then walk through — and standing at
a chest prints its contents once, with `interacted` firing for both.

Tell Claude **"done with 3.5"**.

---
**Next:** Lesson 4.1 — The DM's voice: a narration log with a typewriter effect.
