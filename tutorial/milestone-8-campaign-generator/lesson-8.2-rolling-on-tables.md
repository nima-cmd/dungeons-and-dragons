# Lesson 8.2 — Rolling on tables: encounters & treasure, like the back of the book

> **Milestone 8 · Lesson 2 of 5**

## 🎯 Goal
Give the generated dungeon its *contents*: encounter and treasure tables in `data/tables/`,
a `roll_on_table()` function that rolls on them with your own dice module, and a generator that
fills every room the way a DM stocking a dungeon would.

## 🧠 New idea: random tables — dice-range weights

Tabletop first. Open the back of any real DM book and you'll find pages of **random tables**:

> *Roll 1d12 — 1–3: a goblin ambush · 4–5: two hungry wolves · 6–9: the room is empty ·
> 10–12: an abandoned campsite…*

The DM rolls one die and reads the row the number lands in. Notice how the weighting works:
there's no percentage column — **an entry's weight is simply how wide its slice of the die is.**
"1–3" on a d12 is a 3-in-12 chance; "6–9" is 4-in-12. Want goblins more often? Widen their
range. It's probability you can *read*, which is exactly why the books do it this way.

Mode 2 makes this literal. A table becomes a JSON file:

```json
{
  "die": 12,
  "entries": [
    { "range": [1, 3], "monsters": ["goblin", "goblin"] },
    { "range": [4, 5], "monsters": ["wolf", "wolf"] },
    { "range": [6, 9], "monsters": [] }
  ]
}
```

…and rolling on it is your own `dice.roll(table["die"])` — the same function the party rolls
checks with, now sitting on the DM's side of the screen. Then it's just: find the entry whose
range contains the roll.

Note that `"monsters": []` entry — **an empty room, on purpose.** Real published adventures
deliberately include empty rooms: they're pacing. A dungeon where every door hides a fight is
exhausting and, weirdly, less scary — the quiet rooms are what make the loud ones land. Your
table should have them too.

How the generator stocks the dungeon, room by room:

- **First room** — the party start. Always safe; nobody ambushes you in the doorway.
- **Last room** — *reserved for the boss.* Don't roll; the boss is placed, not random.
  (Lesson 8.3 decides who the boss actually is.)
- **Every room between** — roll on the encounter table. Some get monsters, some get silence.
- **Treasure** — some rooms (rolled, or every Nth — your call) also roll on the treasure table
  and get a chest.

And here's the part that is genuinely *DM craft*, not programming: **you author the table
contents.** Which monsters appear together, how often the empty rooms come up, what's inside the
chests — potions, gold, a rusted locket with a story in it. Writing a good random table is
writing; the code just rolls on it.

## 👀 See it

The self-test you're about to write, narrating a stocked dungeon:

```
Dungeon (seed 3): 6 rooms
  room_0: party start
  room_1: goblin, goblin
  room_2: (empty)
  room_3: wolf, wolf  + chest: healing potion
  room_4: (empty)
  room_5: BOSS (reserved)
```

Generate five of these and read them like a DM flipping through their prep notes: does the mix
*feel* right? Too many fights? Not enough loot? That feel-check is the verification.

## ⌨️ Your turn

1. Create `data/tables/encounters.json` and `data/tables/treasure.json` in the shape above
   (a treasure entry might carry `"contents"` instead of `"monsters"`). Author them yourself:
   use your monsters from `data/monsters.json`, include at least one empty-room slice in the
   encounter table, and give the treasure some flavor that sounds like your world.
2. In `src/generator.py`, add a loader for a table file (you've done `json.load` since
   tablet-tool) and `roll_on_table(table)`: roll `dice.roll(table["die"])`, loop the entries,
   return the one whose `range` contains the roll.
3. Also in the self-test: **validate your tables** (generate-then-validate, again — but this
   time validating *your authoring*). Check every table's ranges tile the die exactly — starts
   at 1, no gaps, no overlaps, ends at `die`. A gap means some rolls match nothing and return
   `None` at the worst possible moment.
4. Extend `generate_dungeon()`: for each middle room, roll an encounter; skip empties; give
   monsters cells inside the room's rect and record them in the sidecar's `encounters` shape
   (id → monster list + cells). Roll treasure for some rooms and record chests in the
   `interactables` shape (cell → type/contents). Reserve the last room untouched.
5. Extend the self-test to print each generated dungeon's room-by-room contents like the 👀
   example, for several seeds.
6. Run it. Read the output. Tune your tables — widen, narrow, add entries — until the
   distribution feels like a dungeon you'd want to run.

**Hints**
- Range containment reads best exactly as math: `entry["range"][0] <= roll <= entry["range"][1]`
  — Python lets you chain comparisons like that.
- Monster cells: pick random floor cells inside the room rect (through `rng`!), and don't stack
  two monsters on one cell — a `while cell in used:` reroll with a small retry budget, the 8.1
  pattern again already paying rent.
- Chest cells go in `interactables` keyed by cell, matching whatever key format your 4.5 code
  reads — open your tutorial dungeon's sidecar JSON and copy its shape exactly. Same-shape data
  is the whole trick of this milestone.
- Rolling the *same* encounters every run? The table roll must use your seeded `rng` too —
  which means `dice.roll` (module-level random) versus `rng` is a real design wrinkle. Simplest
  fix: roll with `rng.randint(1, table["die"])` inside the generator and keep `dice.roll` for
  the table-side demo in the self-test. Say what you chose and why in a comment.

## ✅ Done when

Table validation passes, and `python3 -m src.generator` prints several dungeons with room-by-room
contents — some rooms fierce, some empty, some sparkling with a chest, first room safe, last room
reserved — and after a round or two of tuning, the mix feels right *to you, the DM*.

Tell Claude **"done with 8.2"**.

---
**Next:** Lesson 8.3 — Quest madlibs: generated adventure hooks.
