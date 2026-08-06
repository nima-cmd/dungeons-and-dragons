# Lesson 2.1 — A hero as data: your first custom Resource

> **Milestone 2 · Lesson 1 of 4**

## 🎯 Goal
Create `scripts/hero.gd` — a **Hero** data type holding everything a D&D character sheet holds,
plus one function that turns an ability score into its modifier.

## 🧠 New idea: custom Resources — data-shaped classes

At the table, a character *is* their sheet: a piece of paper with a name, a class, six ability
scores, HP, AC, and speed. The paper isn't the miniature standing on the battle map — the mini
just *represents* the sheet.

Godot has the same split:

- A **Node** is a thing *in the scene tree* — it's on screen, it updates, it has a position.
  Everything you built in the Frieren RPG was nodes. The hero's *token* on the map will be a node.
- A **Resource** is pure **data**. No place in the tree, no position — just fields. Godot can
  save one as a `.tres` file and let you edit it in the Inspector. The hero's *sheet* is a
  resource.

This is the config-vs-code idea from tablet-tool wearing Godot clothes: the numbers live in data
files, the behavior lives in scripts. You make your own resource type with a tiny script:

```gdscript
class_name Potion
extends Resource

@export var potion_name: String = ""
@export var heals: int = 0
```

Two new keywords:

- **`class_name Potion`** registers a global type — from now on the whole project can say
  `Potion`, and it appears in Godot's "New Resource" menu.
- **`@export`** puts a variable in the Inspector, so you can fill it in by clicking, not coding.

Note this script never gets attached to a node. It *defines a shape of data*, nothing more.

**The D&D rule you're coding:** every ability score has a **modifier** — the number you actually
add to rolls. The rule: `(score − 10) ÷ 2, rounded down`. So 16 → +3, 10 → +0, 8 → −1, 7 → −2.
The score is trivia; the modifier is what the game runs on.

## 👀 See it

There's a trap in that "rounded down." GDScript's integer division **truncates toward zero**, but
D&D rounds **down** (toward negative infinity) — same thing for positive numbers, *different* for
negative ones:

```gdscript
print((7 - 10) / 2)            # -1  ← truncated. D&D says -2!
print(floori((7 - 10) / 2.0))  # -2  ← divide as floats, then floor. Correct.
```

Sneakier still: `(8 - 10) / 2` prints `-1`, which is *correct* — for the wrong reason. A bug that
passes some tests is the worst kind, which is why you'll test several scores.

## ⌨️ Your turn

1. Create `scripts/hero.gd`. Start it with `class_name Hero extends Resource` (two lines).
2. Add `@export` variables matching the sheet — these exact names are our project's contract:
   `hero_name`, `character_class`, `strength`, `dexterity`, `constitution`, `intelligence`,
   `wisdom`, `charisma`, `max_hp`, `hp`, `ac`, `speed`, `skills`, `is_player_controlled`.
3. Pick sensible types: `String` for the first two, `int` for all the numbers, `Array` for
   `skills` (an empty placeholder until M5), `bool` for `is_player_controlled`.
4. Add `func modifier(score: int) -> int` implementing the D&D rule — remember the floor trap.
5. Test it: in the dice tray script from 1.4, temporarily add to `_ready()` a
   `var h := Hero.new()` and print `h.modifier(...)` for scores **7, 8, 10, 16**.
6. Run the dice tray scene headless and read the four numbers.

**Hints**
- `floori(...)` floors *and* returns an `int` in one step — but only if you divide by `2.0`
  (a float), not `2`. Divide two ints and the damage is already done before `floori` sees it.
- `Hero.new()` works with no setup because `class_name` made `Hero` global — no `load()` needed.
- If Godot complains it doesn't know `Hero`, save the script first; `class_name` registers on save.
- Expected output, in order: `-2`, `-1`, `0`, `3`.

## ✅ Done when

The headless run prints `-2  -1  0  3` for scores 7, 8, 10, 16 — including the two negative
scores that trip up truncation. Leave the test prints in for now; 2.2 replaces them.

Tell Claude **"done with 2.1"**.

---
**Next:** Lesson 2.2 — The party of four — Stark, Frieren, Fern, Sein as `.tres` files.
