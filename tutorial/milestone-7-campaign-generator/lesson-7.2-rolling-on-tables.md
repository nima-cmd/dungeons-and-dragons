# Lesson 7.2 — Rolling on tables: encounters & treasure

> **Milestone 7 · Lesson 2 of 5**

## 🎯 Goal
Fill the generated rooms with life: encounter and treasure tables in `data/tables/`, a
`roll_on_table()` helper, and a generator that stocks every dungeon differently.

## 🧠 New idea: weighted random tables — the DM's back-of-the-book trick

**The tabletop side first.** Flip to the back of any real DM book and you'll find pages of
**random tables**: *"Roll 1d12 — 1–3: empty; 4–8: 2 goblins; 9–11: a wolf; 12: goblin ambush!"*
A DM improvising a dungeon literally rolls dice on these. Mode 2 makes that literal: our
generator is a DM, and it rolls on tables we write.

Notice the ranges aren't equal — and that's the design tool. An entry's **weight is how wide its
slice of the die is**: on a d12, `1–3` fires a quarter of the time, `12–12` once in twelve rolls.
Common things get wide slices, rare treats get a single number. As JSON:

```json
{
  "die": 12,
  "entries": [
    { "range": [1, 3],  "monsters": [] },
    { "range": [4, 8],  "monsters": ["goblin", "goblin"] },
    { "range": [12, 12], "monsters": ["goblin", "goblin", "wolf"] }
  ]
}
```

That `"monsters": []` entry matters more than it looks: **empty rooms are pacing.** Real
published modules are full of them — a quiet room lets tension breathe, makes the next fight
land harder, and gives the party a place to regroup. A dungeon where every door hides a fight is
exhausting, not exciting. Write your empty entries proudly.

And the code that rolls on a table is one honest reuse of Milestone 1: `Dice.roll(table["die"])`,
then find the entry whose range contains the result. The dice bag you built in your first week
of this project is now the engine of an infinite DM.

## 👀 See it

Play DM by hand once: roll a real d12 (or `Dice.roll(12)` in a temporary print) three times
against the table above and stock three imaginary rooms. Feel how the wide slices dominate and
the `12` almost never shows? That's you *tuning probability by drawing rectangles on a die* — no
percentages, no math library, just ranges. It's a genuinely great piece of game-design UX from
the 1970s and we're keeping it.

## ⌨️ Your turn

1. Create `data/tables/encounters.json` and `data/tables/treasure.json`. The shape above for
   encounters; treasure entries carry whatever a chest holds (gold amounts, item names — match
   whatever your 3.5 chests / M6 campaign used for loot).
2. **Author the contents yourself — this is the DM-craft half of the lesson.** Your monster mix
   (goblins, wolves, combos), your empty-room slice (aim for roughly a third), your treasure
   flavor. 5–8 entries per table. Writing tables *is* adventure design; a generator is only ever
   as good as its tables.
3. In `dungeon_generator.gd`, add `roll_on_table(table: Dictionary) -> Dictionary`: roll
   `Dice.roll(table["die"])`, loop the entries, return the one whose `range` brackets the roll.
   Load both JSON files the same `FileAccess` + `JSON.parse_string` way as always.
4. Stock the dungeon after layout, room by room:
   - **First room:** always safe — the party arrives here; same "entrance hall" logic as 3.2.
   - **Last room:** the **boss** — place the Ruin's Master (plus minions) there, no roll. Every
     adventure needs a finale, so the finale is the one thing we don't leave to chance.
   - **Every room between:** roll on the encounter table; some rooms also get a chest — roll on
     treasure, and register the chest through your 3.5 interactables registry so it opens like
     any hand-placed one.
5. **Your call — one small self-directed design decision:** does *every* middle room roll for a
   chest, or only empty rooms (loot as the reward for the quiet room)? Both appear in real
   modules. Pick one and note why in a comment.
6. Verify headless: extend your 7.1 test `_ready()` to print, under each ASCII map, one line per
   room — index, monsters (or "empty"), chest contents (or "—"). Generate several dungeons and
   read the printouts like a skeptical editor: too many fights in a row? Boss always last?
   Empty rooms actually showing up about as often as your ranges promise?
7. Tune the tables — widen and narrow ranges until a typical dungeon *feels* right, not just
   runs right.

**Hints**
- Range check: `roll >= entry["range"][0] and roll <= entry["range"][1]`. Gaps or overlaps in
  your ranges are the classic table-authoring bug — check that your entries tile the die exactly,
  1 through `die`, no holes.
- JSON has no comments, so keep design notes ("12 = jackpot room") in a `"note"` key — the
  generator ignores keys it doesn't read.
- One honest wrinkle: `Dice.roll` uses the global RNG, so two runs of *seed 42* now stock rooms
  differently even though the layout matches. If that bugs you, route table rolls through the
  generator's seeded `rng` instead — **your call**, both are defensible (layout-only seeds are
  common in real roguelikes).

## ✅ Done when

Several headless-generated dungeons each print a room-by-room contents list — first room safe,
boss in the last room, a believable mix of fights, chests, and honest empty rooms in between.

Tell Claude **"done with 7.2"**.

---
**Next:** Lesson 7.3 — Quest madlibs: generated adventure hooks.
