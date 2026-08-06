# Lesson 1.2 — Roll notation: parse `"2d6+3"` like the books write it

> **Milestone 1 · Lesson 2 of 4**

## 🎯 Goal
Teach `Dice` to read the language D&D books are written in: `roll_notation("2d6+3")` rolls two
six-sided dice, adds 3, and reports back everything that happened.

## 🧠 New ideas: string parsing, and returning a Dictionary

**The tabletop side first.** Open any D&D book and damage is written like `2d6+3`: roll **2**
dice with **6** sides, add **3**. The number before the `d` is *how many*, after the `d` is
*what kind*, and the `+3` is a flat **modifier** (usually from an ability score). One quirk of
the notation: `d20` with no leading number means *one* d20 — the 1 is implied.

**Turning text into numbers.** `"2d6+3"` arrives as a String, and GDScript has small tools to
take it apart:

```gdscript
var parts = "2d6".split("d")     # → ["2", "6"] — an array of the pieces around each "d"
var n = "6".to_int()             # → 6 — a String becomes an int
"2d6+3".contains("+")            # → true — is that character in there at all?
```

**Reporting the whole story.** At a real table nobody says just "9." They say *"I rolled a 4 and
a 2, plus 3 — that's 9!"* The individual dice are half the fun (and later, the UI will want to
show them). A bare `int` can't carry all that — so `roll_notation` returns a **Dictionary**. You
know dictionaries from Python; GDScript's look almost identical:

```gdscript
return {
    "total": total,          # the number that matters: 9
    "rolls": rolls,          # each die as it landed: [4, 2]
    "modifier": modifier,    # the flat bonus: 3
    "notation": notation,    # what was asked: "2d6+3"
}
```

Callers grab what they need: `result["total"]` to resolve damage, `result["rolls"]` to animate
dice. This exact shape — *return the story, not just the answer* — repeats in the next lesson.

## 👀 See it

Trace `"2d6+3"` through the plan by hand before coding it:

1. Is there a `+`? Yes → split on it: dice part `"2d6"`, modifier `3`.
2. Split `"2d6"` on `"d"` → count `2`, sides `6`.
3. Roll `Dice.roll(6)` twice (there's your 1.1 function again), collecting into an array.
4. Total = the rolls added up + the modifier. Package the Dictionary.

Now trace `"d20"` through the same steps and watch step 2 misbehave — that's your edge case.

## ⌨️ Your turn

1. In `scripts/dice.gd`, add `func roll_notation(notation: String) -> Dictionary:`.
2. Handle the modifier first: if the notation `contains("+")`, split on it — dice part on the
   left, modifier on the right (`to_int()` it). No `+`? Modifier is 0.
3. Split the dice part on `"d"` to get the count and the sides.
4. **Edge case:** for `"d20"`, the piece before the `d` is the *empty string* `""` — and
   `"".to_int()` gives `0`, which would roll zero dice. Catch that and make the count 1.
5. Loop `count` times, calling your own `roll(sides)`, appending each result to an array.
6. Return the Dictionary with the four keys from 🧠 — exact key names matter, later code will
   rely on them: `total`, `rolls`, `modifier`, `notation`.
7. Verify headless, same trick as 1.1 — a temporary `_ready()` printing a few different calls:
   ```gdscript
   print(roll_notation("2d6+3"))
   print(roll_notation("d20"))
   print(roll_notation("1d4"))
   ```
8. Check each printed Dictionary like a rules lawyer: is `total` inside the possible range?
   (`2d6+3` can only be 5–15. `d20` is 1–20. `1d4` is 1–4.) Does `rolls` have the right *number*
   of dice in it? Do the rolls plus modifier actually add up to the total? Run a few times, then
   delete the temporary `_ready()`.

**Hints**
- `split()` returns an array of Strings — even `"2"` needs `to_int()` before you can count with it.
- `append()` adds to an array; you already used it in the Frieren project.
- Declare the rolls array with a type: `var rolls: Array[int] = []` — an array that only holds
  ints. New syntax, same spirit as `-> int`.
- **Your call — one small self-directed design decision:** support `"-"` too (`"1d20-2"`), or
  leave it until a monster actually needs it? Both are defensible; if you skip it, leave a
  one-line `# TODO` so future-you isn't surprised.

## ✅ Done when

`roll_notation("2d6+3")`, `roll_notation("d20")`, and `roll_notation("1d4")` each print a
Dictionary whose rolls are in range, whose rolls + modifier equal its total — and `"d20"` rolls
exactly one die.

Tell Claude **"done with 1.2"**.

---
**Next:** Lesson 1.3 — The check: roll vs DC, advantage & disadvantage in code.
