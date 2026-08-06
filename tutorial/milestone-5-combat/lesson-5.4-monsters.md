# Lesson 5.4 — Monsters: stat blocks for goblins & friends

> **Milestone 5 · Lesson 4 of 6**

## 🎯 Goal
Replace the placeholder goblins with real **stat blocks** loaded from `data/monsters.json` —
and build monsters as `Hero` resources at runtime, so every combatant in the game is one type.

## 🧠 New ideas: the stat block, and building a Resource in code

Tabletop first. Open any D&D monster book and you'll find hundreds of **stat blocks** — a
monster is just a *tiny character sheet*: everything the DM needs to run it, in a few lines.
Here's ours for the goblin, in table-speak:

> **Goblin.** HP 7 · AC 13 · attacks at +4 to hit for 1d6+2 (rusty scimitar) · DEX +2 · speed 6.

That's it. The DM doesn't track a goblin's favorite food — a stat block is a character sheet
with everything non-essential deleted. (Real 5e blocks carry all six abilities, senses,
languages, challenge rating... ours are SRD-flavored and trimmed to what our combat actually
uses.)

Now the code idea. You *could* keep monsters as Dictionaries. But here's the better long-term
move: **Resources can be constructed in code**, not just saved as `.tres` files.

```gdscript
var m := Hero.new()
m.max_hp = int(block["hp"])
```

`Hero.new()` makes a fresh, blank Hero that never touches the disk — you fill its fields from
the JSON block. The payoff is big: **one combatant type everywhere.** Your 5.3 attack code reads
`hp` and `ac` off a target — it will hurt monsters with **zero changes**. That's what a good
data design buys you.

## 👀 See it

Our bestiary — three blocks, canonical for the whole project (a starting point; final balancing
happens with Claude at the table):

| id | Name | HP | AC | To hit | Damage | DEX mod | Speed |
|---|---|---|---|---|---|---|---|
| `goblin` | Goblin | 7 | 13 | +4 | 1d6+2 | +2 | 6 |
| `wolf` | Wolf | 11 | 12 | +4 | 2d4+2 | +2 | 8 |
| `boss` | the Ruin's Master | 30 | 14 | +5 | 1d10+3 | +1 | 5 |

## ⌨️ Your turn

1. Create `data/monsters.json`: an object keyed by id, each block carrying `name`, `hp`, `ac`,
   `attack_bonus`, `damage` (dice notation), `dex_mod`, `speed`, and `token` (an image path).
   Same JSON discipline as the campaign file.
2. In `combat.gd`, load it once at battle start — `FileAccess.open` + `JSON.parse_string`, the
   exact moves from 4.2.
3. Replace the 5.1 placeholders: for each id in the encounter's `monsters`, look up its block
   and build a `Hero.new()` — fill name, HP (both `hp` and `max_hp`), AC, speed, and set
   `is_player_controlled = false`.
4. Two fields don't map cleanly — that's a real data-shape moment, not a mistake:
   - Hero stores *ability scores*; the block stores just the *modifier*. Run your M2 formula in
     reverse: `score = 10 + 2 * mod`.
   - `attack_bonus` and `damage` have no Hero field yet. Park them on the monster's combat
     *entry* (the Dictionary from 5.1) — they take their proper, skills-shaped home in 5.5–5.6.
5. Initiative now uses the real `dex_mod` — placeholder guesswork gone.
6. **Tokens** (your call, art catch-up allowed): draw one or two small monster tokens — same
   craft rules as 2.4: 64 px, transparent PNG, reads at a glance, original and yours — into
   `assets/tokens/`, and point `token` at them. Or keep a tinted placeholder shape for now and
   draw later. The boss deserves the real treatment eventually.
7. Point your test scene's encounter at real ids and run it.

**Hints**
- JSON numbers arrive in GDScript as **floats** — `7.0` HP works until it embarrassingly
  doesn't. `int()` them as you fill fields.
- `["goblin", "goblin"]` must become **two separate `Hero.new()` instances**. Build a fresh one
  per entry — if both entries share one Hero, they share one HP pool, and stabbing the first
  goblin wounds the second. (The same sharing trap as `.tres` files, now in code.)
- Keys you typo in JSON just return `null` in GDScript — if a stat comes through empty, check
  spelling in the file first.

## ✅ Done when

A headless run prints each spawned monster's loaded stats — two goblins with correct,
*independent* HP — and in the editor your 5.3 attack, unchanged, drops a real goblin. That
zero-changes moment is the lesson.

Tell Claude **"done with 5.4"**.

---
**Next:** Lesson 5.5 — Allies think for themselves: priority-rule AI for your party.
