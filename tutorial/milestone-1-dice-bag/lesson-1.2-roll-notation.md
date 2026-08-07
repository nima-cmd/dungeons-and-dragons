# Lesson 1.2 — Roll notation: parse `"2d6+3"` like the books write it

> **Milestone 1 · Lesson 2 of 4**

## 🎯 Goal
Teach the dice bag to read the books' own language: `roll_notation("2d6+3")` parses the text,
rolls the dice, and returns the whole story of the roll — not just the total.

## 🧠 New idea: parsing a tiny language with string methods

You learned to *read* `2d6+3` in lesson 0.2: two six-sided dice, summed, plus 3. Every stat
block and campaign file in this project will speak that notation — `data/monsters.json` will say
a goblin's blade deals `1d6+2`. So the dice bag must speak it too.

**Parsing** means taking text apart into meaning, and Python's string methods are the knife:

- `"2d6+3".split("d")` → `["2", "6+3"]` — cut at the `d`; left side is the dice **count**.
- The right side *might* contain a `+`: split on that too, and you have the die's **sides** and
  an optional **modifier**.
- Each piece is still a string; `int("6")` turns it into a number you can roll with.

One edge case the books love: `"d20"` means "one d20" — the count before the `d` is optional.
After the first split, that just means the left piece is an empty string `""`, and empty means 1.

**Return a dict, not a number.** The obvious design is `roll_notation("2d6+3") → 10` — total
only. But at a real table nobody says "10"; they say *"I rolled a 4 and a 3, plus 3 — 10!"* The
individual dice are the drama. So we return the whole story:

```python
{"total": 10, "rolls": [4, 3], "modifier": 3, "notation": "2d6+3"}
```

The caller that only wants the number takes `result["total"]` and moves on — but when the
narration log arrives in M5 and the attack rolls in M6, they'll want to *show* the dice, and the
story will already be traveling with the number. Designing return values for your future callers
is a habit worth building early.

## 👀 See it

The parse of `"2d6+3"`, step by step:

```
"2d6+3"  --split("d")-->  ["2", "6+3"]           count part: "2"
"6+3"    --split("+")-->  ["6", "3"]             sides: "6", modifier: "3"
int()s   -->  count=2, sides=6, modifier=3
roll twice --> rolls=[4, 3]   total = 4 + 3 + 3 = 10
```

And `"d20"`: split gives `["", "20"]` — empty count, so count is 1, sides 20, modifier 0.

## ⌨️ Your turn

1. In `src/dice.py`, add `roll_notation(text)`. Parse in this order: split on `"d"`, then check
   whether the right-hand piece contains a `"+"` and split again if so.
2. Handle the two optional parts: empty count → `1`; no `+` at all → modifier `0`.
3. Roll `count` times **using your own `roll(sides)`** — collect the rolls in a list (a loop and
   `.append()`, or a list comprehension if you're feeling fancy).
4. Return the four-key dict: `total`, `rolls`, `modifier`, `notation` (echo back the input text —
   callers will want to display it).
5. Extend the self-test block: feed it several notations — at least `"d20"`, `"2d6+3"`,
   `"3d8"` — printing the full dict for each. Check each total lands in its possible range
   (`2d6+3` can only be 5–15; `d20` only 1–20).

**Hints**
- `split("d")` on `"d20"` gives `["", "20"]` — and `int("")` **crashes**. Check for the empty
  string *before* converting.
- An easy way to check for the modifier: `"+" in right_part`.
- The total is `sum(rolls) + modifier` — resist adding the modifier per-die; it's added **once**
  (same rule as advantage in 0.2: the modifier never multiplies).
- **Your call:** should `"2d6-1"` work too? Negative modifiers are rarer in the books but real.
  Supporting `-` is a small extra split-and-think — add it now or leave a `# TODO`. Your dice
  bag, your ruling.

## ✅ Done when

The self-test prints a sensible dict for `"d20"`, `"2d6+3"`, and `"3d8"`, every total sits
inside its possible range across several runs, and `rolls` shows the individual dice.

Tell Claude **"done with 1.2"**.

---
**Next:** Lesson 1.3 — The check: roll vs DC, advantage & disadvantage in code.
