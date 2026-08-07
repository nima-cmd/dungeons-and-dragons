# Lesson 0.2 — The d20 core: checks, DCs, advantage & disadvantage

> **Milestone 0 · Lesson 2 of 5**

## 🎯 Goal
Learn the *one* rule that resolves almost everything in D&D — the d20 check — well enough to
compute pass/fail in your head.

## 🧠 New ideas: dice names, dice notation, and the universal rule

**Dice names.** D&D uses a family of dice, named by their number of sides: **d4, d6, d8, d10,
d12, d20**. "d6" is the ordinary cube from every board game; the **d20** (twenty sides) is the
star of the show.

**Dice notation.** The books write rolls in a compact code: `2d6+3` means "roll two
six-sided dice, add them up, then add 3." The number *before* the `d` is how many dice; after
the `d` is which die; the `+3` is a flat bonus. In Milestone 1 you'll write a parser that reads
exactly this notation — another reason to get fluent now.

**The universal rule.** Whenever the outcome of an attempt is uncertain, D&D resolves it the
same way:

> Roll a **d20**, add your **modifier** (how good you are at this kind of thing — from your
> character sheet, next lesson), and compare against a **DC** (Difficulty Class — a target
> number the DM sets). **Meet or beat the DC = success.** A DC of 10 is easy-ish, 15 is hard,
> 20 is very hard.

That's it. Climbing a wall, spotting an ambush, charming a guard, even hitting a goblin — all
the same d20 + modifier vs target-number shape.

**Advantage & disadvantage.** The DM's tool for "the situation helps you" or "…really doesn't":

- **Advantage:** roll the d20 **twice**, keep the **higher**.
- **Disadvantage:** roll twice, keep the **lower**.
- They never stack (two sources of advantage is still just two dice), and one advantage plus one
  disadvantage **cancel out** — roll a single plain d20.

**Nat 20 / nat 1 culture.** When the die itself shows a 20 ("natural 20"), tables cheer — on
*attack rolls* it's officially a critical hit (extra damage; combat lesson later). A natural 1
on an attack always misses. For ordinary checks the "always succeeds / always fails" bit is
table folklore, not the actual rule — but the cheering and groaning are universal.

## 👀 See it

Worked examples — real numbers, no dice needed yet:

1. Frieren deciphers ancient runes. DC 15, her Intelligence modifier is **+3**. She rolls a
   **13** → 13 + 3 = **16** ≥ 15. **Success** — barely, which is fun to narrate.
2. Stark sneaks past a sleeping wolf in clanking armor — the DM says **disadvantage**. He rolls
   **17 and 5**, keeps the lower: **5**, plus his Dexterity modifier **+1** = **6** vs DC 12.
   **Fail.** The wolf's ear twitches…
3. Sein persuades a nervous guard, and an ally's earlier kind gesture grants **advantage**. He
   rolls **8 and 14**, keeps **14**, +1 Charisma = **15** vs DC 15. **Success** — *meet* or beat.

## ⌨️ Your turn

Still no code — this is a dice workout in chat.

1. Ask Claude to **quiz you**: Claude describes a situation and gives you the roll, the
   modifier, and the DC — you answer *success* or *fail* (about five rounds, including at least
   one advantage and one disadvantage case).
2. Then flip it: **you call for rolls** the way a DM would ("give me a d20 plus 2 against
   DC 13", "roll `2d6+3` damage") and Claude rolls and shows the math. Try a few, including one
   with advantage.
3. Optional stretch: ask Claude why advantage is worth roughly **+3 to +5** rather than a fixed
   bonus — a lovely bit of dice math you'll meet again when testing `check()` in `src/dice.py`.

**Hints**
- The classic mistake: success is **meet or beat** — a total *equal* to the DC succeeds.
- Advantage/disadvantage changes only the **d20**. The modifier is added once, after choosing
  which die counts.
- Reading `2d6+3` aloud: "two dee six plus three." Say it out loud once; it sticks.

## ✅ Done when

You can take "roll X, modifier Y, DC Z" — including advantage or disadvantage — and call
success or fail without help, and you've called a few rolls for Claude to make.

Tell Claude **"done with 0.2"**.

---
**Next:** Lesson 0.3 — Reading a character sheet: the six abilities, modifiers, HP, AC.
