# Lesson 5.1 — Initiative: everyone rolls, an order forms

> **Milestone 5 · Lesson 1 of 6**

## 🎯 Goal
When a campaign scene declares an encounter, combat begins: the party splits into four tokens,
everyone rolls initiative, and a turn order appears on screen — every roll narrated by the DM.

## 🧠 New ideas: initiative, and sorting with your own rule

The tabletop rule first. The moment a fight breaks out, the DM says the four most electric words
in D&D: **"roll for initiative."** Every creature at the table — heroes *and* monsters — rolls
**d20 + DEX modifier**, once. Highest result acts first, then the next highest, on down the line.
That order **holds for the whole battle**: when the last combatant has gone, a new round starts
back at the top, like a carousel. Quick reflexes (DEX) don't guarantee first — the d20 loves
chaos — they just tilt the odds. (Real 5e tie rule: tied creatures compare DEX, or the DM
decides. We'll let ties stand in whatever order the sort leaves them — refine it later if a tie
ever bothers you.)

Now the code. An order is just a **sorted array**, and Godot lets you sort by *your own rule*
with `sort_custom`:

```gdscript
combatants.sort_custom(func(a, b): return a.initiative > b.initiative)
```

That `func(a, b): return ...` written right inside the call is new syntax: a **lambda** — a tiny
unnamed function. `sort_custom` calls it with pairs of entries and asks one question: *should `a`
come before `b`?* Return `true` for yes. Using `>` puts big initiatives first — descending, just
like the table.

One deliberate design note before we build: combat happens **on the dungeon map you already
have** — no separate battle scene. Your Frieren RPG swapped to a dedicated battle screen; a real
D&D table doesn't swap tables. Same engine, opposite choice, on purpose.

## 👀 See it

Four rolls at an imaginary table (modifier = your M2 formula, `(score - 10) / 2` rounded down):

| Combatant | DEX | Mod | d20 | Initiative |
|---|---|---|---|---|
| Frieren | 12 | +1 | 16 | **17** |
| Goblin | 14 | +2 | 13 | **15** |
| Goblin | 14 | +2 | 8 | **10** |
| Stark | 12 | +1 | 9 | **10** |

Sorted: Frieren → Goblin → Goblin/Stark (a tie!). The DM would narrate: *"Frieren rolls 17 — she
acts first."* That's exactly what your log will say.

## ⌨️ Your turn

1. In `data/campaign/tutorial_campaign.json`, give one scene an encounter (positions are map
   cells):
   ```json
   "encounter": {"monsters": ["goblin", "goblin"], "positions": [[12, 4], [13, 6]]}
   ```
2. Add a plain **Node** named `Combat` to `scenes/adventure.tscn` with a new script
   `scripts/combat.gd`. When the DM engine hits a scene with an `encounter`, hand it over —
   a `start_battle(encounter)` function (a signal from `dm.gd`, or a direct call — your call).
3. Monsters don't have stat blocks yet (that's 5.4). For each id in `monsters`, make a
   **placeholder Dictionary**: `{"name": "Goblin", "dex_mod": 2}`. Keep those key names — 5.4
   swaps in real data without breaking anything.
4. **Split the party.** Hide the single exploration token; instance `scenes/token.tscn` once per
   hero from the `.tres` files in `data/party/`, placed on cells adjacent to where the party
   stood. Monsters get tokens on their `positions` (a tinted placeholder shape is fine until 5.4).
5. Roll initiative: build an Array of entries — `{"actor": ..., "name": ..., "initiative":
   Dice.roll(20) + dex_mod}` — then `sort_custom` it.
6. A simple **initiative tracker**: a `VBoxContainer` of Labels in the adventure UI, one name per
   entry in sorted order, the current (top, for now) one highlighted — a color, a `▶`, your call.
7. Narrate every roll through the DM's log, math visible: *"Frieren rolls 16 + 1 = 17 — she acts
   first."*
8. Add an `"initiative"` card to `data/rule_cards.json` and pop it the first time battle starts.

**Hints**
- You have two actor types now (Hero resources and Dictionaries). Don't make later code ask
  "which are you?" — compute what you need *into* the entry (`name`, `initiative`) at roll time,
  and let everything downstream read entries only.
- A Hero's DEX mod: reuse your modifier helper from M2 — don't re-derive the formula inline.
- Order comes out backwards? Your comparator answers "does `a` go first?" — flip the comparison.
- Print the sorted entries before building UI. Data first, pixels second.

## ✅ Done when

A headless run with temporary prints —
`flatpak run org.godotengine.Godot --headless --path . --quit-after 10 scenes/adventure.tscn` —
shows the sorted order; several runs differ (dice!), but every run is descending and the
high-DEX goblins land early more often than not. In the editor, the tracker matches what the DM
narrated.

Tell Claude **"done with 5.1"**.

---
**Next:** Lesson 5.2 — The turn: move up to your speed, take one action.
