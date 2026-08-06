# Lesson 1.1 — Roll a die: `randi_range` and the `Dice` singleton

> **Milestone 1 · Lesson 1 of 4**

## 🎯 Goal
Create the project's dice bag: a `Dice` script that *every* other script can reach by name, with
one function — `roll(sides)` — that rolls a die.

## 🧠 New idea: the autoload singleton

Think about who needs dice at a D&D table: the DM (for checks), combat (for attacks and damage),
the ally AI, the generator rolling on treasure tables. In code terms: *almost every script we'll
ever write* needs to roll dice.

You already know one way to share things between nodes — signals, or reaching through the scene
tree. But dice aren't part of any one scene. They're the table's shared equipment.

Godot's answer is the **autoload** (also called a **singleton**):

- It's a plain script you register in **Project Settings**.
- Godot loads it **once, automatically, at startup** — before any scene.
- It lives outside your scene tree, and every script in the whole project can call it **by
  name**, no paths, no signals: `Dice.roll(20)`.

"Singleton" just means *there is exactly one of it*. One dice bag, whole table shares it.

The rolling itself is nothing new — you used `randi_range(low, high)` in the Frieren project.
A d20 is `randi_range(1, 20)`; a die with `sides` sides is one small step from there.

One note on randomness: older Godot tutorials tell you to call `randomize()` first, or every run
would produce the *same* rolls. **Godot 4 seeds the random generator automatically** — you don't
need it. But remember that seeds exist: in Milestone 7 we'll *deliberately* set one, so a
generated dungeon can be re-rolled identically from its seed, like a share code.

## 👀 See it

What using the finished dice bag will look like, from *any* script in the project:

```gdscript
var result = Dice.roll(20)   # no node paths, no get_node — just the autoload's name
```

That one line working from anywhere is the whole point of this lesson.

## ⌨️ Your turn

1. Create `scripts/dice.gd`. First line: it should `extends Node` — no `class_name` needed,
   the autoload registration will give it its name.
2. Write `func roll(sides: int) -> int:` — one line inside, returning a `randi_range` result.
   Careful with the low end: dice start at 1, not 0.
3. Register it as an autoload: **Project → Project Settings → Globals → Autoload** tab. Point
   the Path at `scripts/dice.gd`, set the Node Name to exactly **`Dice`** (capital D — this is
   the name every script will use), and Add.
4. Verify it headless. Add a *temporary* `_ready()` to `dice.gd` that prints about 10 rolls of
   `roll(20)` (a small `for` loop), then run:
   ```bash
   flatpak run org.godotengine.Godot --headless --path . --quit-after 2 scenes/main_menu.tscn
   ```
5. Read the numbers like a playtester: all between 1 and 20? Not all identical? Run it twice —
   different rolls each time? Good. Delete the temporary `_ready()`.

**Hints**
- The `-> int` after the parentheses declares the *return type* — same idea as the parameter's
  `: int`. Godot will now warn you if the function ever returns the wrong kind of thing. We'll
  type everything in this project; future-you will be grateful.
- Autoload name is case-sensitive: `Dice`, not `dice`. If a later script says
  `Identifier "Dice" not declared`, the registration (step 3) is what's missing or misspelled.
- In `_ready()`, calling plain `roll(20)` is fine — you're *inside* dice.gd. The `Dice.` prefix
  is for everyone else.

## ✅ Done when

The headless run prints ~10 numbers, every one between 1 and 20, and two runs print different
numbers — and the temporary print loop is deleted again.

Tell Claude **"done with 1.1"**.

---
**Next:** Lesson 1.2 — Roll notation: parse `"2d6+3"` like the books write it.
