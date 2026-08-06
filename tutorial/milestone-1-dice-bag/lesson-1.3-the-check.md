# Lesson 1.3 — The check: roll vs DC, advantage & disadvantage in code

> **Milestone 1 · Lesson 3 of 4**

## 🎯 Goal
Code the single most important move in D&D — the ability check — as `Dice.check(...)`, including
advantage and disadvantage.

## 🧠 New idea: the d20 check becomes one function

**The tabletop rule, from lesson 0.2, now heading into code.** When the outcome of something is
uncertain — picking a lock, spotting an ambush, persuading a guard — the DM calls for a check:

> Roll a d20, add your ability **modifier**, and compare against the **DC** (Difficulty Class)
> the DM set. **Meet or beat** the DC and you succeed. A DC 12 with a +3 modifier: rolling 9 or
> higher on the die wins.

And when circumstances tilt the odds, the dice themselves show it:

- **Advantage** (something's helping you): roll **two** d20s, keep the **higher**.
- **Disadvantage** (something's against you): roll two, keep the **lower**.

Every ingredient maps straight onto a parameter:

```gdscript
func check(modifier: int, dc: int, advantage: int = 0) -> Dictionary:
```

- `advantage` is a three-way flag: `+1` advantage, `0` normal, `-1` disadvantage.
- The `= 0` is a **default parameter value** — callers who don't mention it get a normal check,
  so the common case reads clean: `Dice.check(3, 12)`.
- "Keep the higher/lower" is built in: `max(a, b)` returns the bigger of two numbers, `min(a, b)`
  the smaller. Two rolls, one `max()` — that *is* advantage.

Like 1.2, the result is a Dictionary that tells the story — `success` answers the DM's question,
but `rolls` keeps both dice so the UI can someday show the sad discarded 18 of a disadvantage roll:

`{ "success": bool, "roll": the kept d20, "rolls": [both dice], "total": roll + modifier, "dc": dc }`

**What NOT to code (a real 5e distinction):** you may have heard a natural 20 always succeeds
and a natural 1 always fails. In real 5e that rule belongs to **attack rolls** — on ability
checks, a nat 20 is just 20 + modifier. If it can't reach the DC, you still fail. Resist adding
nat-20 handling here; it arrives in M5 with attacks, where it earns crits (and a rule card).

## 👀 See it

One disadvantage check, played out: `check(3, 12, -1)` → the d20s land **14** and **6** →
disadvantage keeps the lower, **6** → total 6 + 3 = **9** → 9 vs DC 12 → **failure**. Result:

```gdscript
{ "success": false, "roll": 6, "rolls": [14, 6], "total": 9, "dc": 12 }
```

That 14 would have made it. Disadvantage *hurts* — and in a minute you'll measure exactly how much.

## ⌨️ Your turn

1. In `scripts/dice.gd`, add `check` with the exact signature from 🧠.
2. Always roll **two** d20s into a `rolls` array (using your own `roll(20)`). Then pick the kept
   roll: `advantage > 0` → `max` of the two, `advantage < 0` → `min`, otherwise the first roll.
   (Rolling two even for a normal check keeps the code straight-line simple — the second die
   just never gets looked at.)
3. Compute the total, compare against the DC — remember, **meet or beat**: which comparison
   operator makes an exact tie a success?
4. Return the Dictionary with all five keys: `success`, `roll`, `rolls`, `total`, `dc`.
5. Now verify with *statistics*, the same trick as the Frieren dice lesson — one check proves
   nothing, a thousand show the shape. Temporary `_ready()`:
   ```gdscript
   for adv in [-1, 0, 1]:
       var wins := 0
       for i in 1000:
           if check(3, 12, adv)["success"]:
               wins += 1
       print("advantage %d: %d / 1000" % [adv, wins])
   ```
   Run headless (same command as 1.1) and read the three lines.
6. Sanity-check the math: a +3 vs DC 12 needs a 9+ on the die — 12 winning faces of 20, so the
   normal row should sit near **600**/1000, advantage near **840**, disadvantage near **360**.
   Within a few dozen of those is a pass. Then delete the temporary code.

**Hints**
- `advantage: int = 0` — default values only work from the *end* of the parameter list, which is
  exactly why `advantage` sits last.
- Getting ~1000 successes on the normal row? Peek at your comparison — `>` instead of `>=` (or
  the reverse) is the classic meet-or-beat bug, and the statistics catch it instantly. That's
  why we test this way.
- Where do 840 and 360 come from? Advantage fails only if *both* dice fail: 0.4 × 0.4 = 0.16 →
  84% success. Disadvantage succeeds only if both succeed: 0.6 × 0.6 = 0.36. Rolling two dice
  changes the odds a lot more than a +1 or +2 ever could — that's why players beg for advantage.

## ✅ Done when

The three headless lines land near 360 / 600 / 840 out of 1000, in that order — disadvantage
demonstrably hurts, advantage demonstrably helps — and the temporary loop is deleted.

Tell Claude **"done with 1.3"**.

---
**Next:** Lesson 1.4 — The dice tray: a button, a roll, a result on screen.
