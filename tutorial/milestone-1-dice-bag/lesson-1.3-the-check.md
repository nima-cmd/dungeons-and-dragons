# Lesson 1.3 — The check: roll vs DC, advantage & disadvantage in code

> **Milestone 1 · Lesson 3 of 4**

## 🎯 Goal
Turn lesson 0.2's universal rule into code: `check(modifier, dc, advantage=0)` rolls the d20
(or two), applies the modifier, and answers success or fail — the single function the whole DM
will lean on.

## 🧠 New idea: default parameter values (and the check, as code)

First, the tabletop rule you already know, restated as an algorithm:

1. Roll a d20 — **twice** if advantage or disadvantage applies, once otherwise.
2. Advantage keeps the **higher** die; disadvantage keeps the **lower**.
3. Add the modifier **once**, to the kept die.
4. Total **meets or beats** the DC → success.

We'll encode advantage as a number: `-1` disadvantage, `0` normal, `+1` advantage. Three states,
and the sign reads like the rule ("advantage is the plus one"). It also gives the DM engine an
easy default: most checks are plain.

Which brings us to the Python idea: **default parameter values.** Write

```python
def check(modifier, dc, advantage=0):
```

and the `=0` means callers may simply omit that argument: `check(3, 15)` is a plain check,
`check(3, 15, 1)` rolls with advantage. Defaults are how a function says "here's the common
case — only speak up when you differ." (You've been *using* this all along: `print()` has a
default `end="\n"`.) One rule: parameters with defaults come after the ones without.

Picking the kept die is a one-liner you already know from math class: `max()` of the two rolls
for advantage, `min()` for disadvantage.

And like 1.2, return the story, not a verdict — a dict with `success`, `roll` (the kept die),
`rolls` (all dice thrown, one or two), `total`, and `dc`. "Fern rolled 8 and 14, kept 14,
+2 makes 16 vs DC 15 — success!" needs every one of those keys.

**A rules line in the sand (important):** you might itch to make a natural 20 auto-succeed and
a natural 1 auto-fail here. **Resist.** In real 5e that specialness belongs to **attack rolls**,
not ability checks — a nat 20 on a climb check is just 20-plus-modifier, and if the DC is 30 you
still fall. It *feels* wrong (table folklore is strong) but it's the actual rule, and we're
teaching the actual rules. Attacks get their crit logic in M6, and this distinction gets a rule
card in M5.

## 👀 See it

Why two dice matter, in numbers: a plain d20 rolls 11-or-better **50%** of the time. Roll twice
and keep the higher, and at least one hits 11+ about **75%** of the time; keep the lower and it
drops to about **25%**. Advantage isn't a small nudge — it's the DM's heaviest lever. Your
self-test below will watch these numbers come out of *your own function*.

## ⌨️ Your turn

1. In `src/dice.py`, add `check(modifier, dc, advantage=0)`.
2. Inside: roll one d20 with your `roll(20)` — or two, when `advantage` isn't 0 — and collect
   whatever you rolled into a `rolls` list.
3. Pick the kept die: `max(rolls)` when advantage is positive, `min(rolls)` when negative,
   the lone roll otherwise.
4. Compute the total and the verdict — remember **meet or beat**: `>=`, not `>`.
5. Return the dict: `success`, `roll`, `rolls`, `total`, `dc`.
6. Extend the self-test — and this one verifies by **statistics**, because a single random result
   can't prove anything. For each of `advantage` in `-1, 0, 1`: run `check(0, 11, ...)` **1000
   times** in a loop, count the successes, print the count.
7. Run it a few times. The three counts should sit near **250 / 500 / 750** — watching the rate
   climb as advantage goes from −1 to +1 *is* the proof that your `max()`/`min()` logic works.

**Hints**
- `success` should be an honest `True`/`False` — the comparison `total >= dc` already *is* one;
  no `if/else` needed for that key.
- Counts wobble — 480 or 763 is fine; 100 runs would wobble too much, which is why we do 1000.
  If "normal" prints ~500 but advantage *also* prints ~500, two dice aren't actually being
  rolled; if advantage prints ~250, your `max`/`min` are swapped.
- Keep the 1.1 and 1.2 self-tests in the block above this one — the module's demo grows with it.

## ✅ Done when

The self-test's three counts land near 250 / 500 / 750 out of 1000, run after run. Your dice
bag now enforces the same universal rule you learned at the (paper) table in 0.2.

Tell Claude **"done with 1.3"**.

---
**Next:** Lesson 1.4 — The dice REPL: a tiny terminal dice tower, yours forever.
