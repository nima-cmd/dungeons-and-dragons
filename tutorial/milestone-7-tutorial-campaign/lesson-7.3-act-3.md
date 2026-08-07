# Lesson 7.3 — Act III — the boss, the treasure, level 2

> **Milestone 7 · Lesson 3 of 4**

## 🎯 Goal
Write the finale: the boss chamber, the fight against the Ruin's Master, the treasure, an
epilogue that pays off your hook — and the party's reward for all of it, the campaign's one
**level up**.

## 🧠 New idea: leveling up — hit dice, and how heroes grow

The tabletop rule first. In real 5e, characters level by gaining experience, and the headline
of most levels is more HP. How much? Every class has a **hit die** — a die that *is* the
class's toughness, rolled once per level:

- **Fighter — d10.** Stark's whole job is staying up.
- **Cleric — d8.** Sein: sturdy, not front-line sturdy.
- **Wizard — d6.** Frieren and Fern trade toughness for Zoltraan.

At each new level you roll your hit die, add your **CON modifier**, and add the total to your
max HP. (Real 5e lets cautious players take a fixed average instead of rolling — we roll,
because we built a whole dice module and rolling is the fun part.)

And *when* do characters level? Two schools at real tables: **XP leveling** — every monster is
worth points, level at thresholds, lots of bookkeeping — and **milestone leveling** — the DM
says "you've done the thing; you're level 2." Most modern tables run milestone. So do we:
beating this boss *is* the milestone. That contrast is rule-card material.

Our 5e-lite level 2, the smallest honest version: roll the class hit die + CON mod onto max HP
(and current HP), and the hero's limited skill gets **+1 use per battle**. That's it — real
5e's level 2 features per class are a rule-card footnote, not code.

One piece of writing craft before the fight: **dread is pacing.** Act II taught you two-sentence
rooms because the player wants to move. The boss chamber's entry scene is the one place you
slow back down — the full 4 sentences, the typewriter doing its work, the door closing behind
them. Speed up to excite; slow down to frighten.

## 👀 See it

The boss's stat block, from the series bible: **the Ruin's Master — HP 30, AC 14, +5 to hit,
1d10+3 damage, with 2 goblin minions.** Now look at your party's sheets and do what a DM does
the night before: *napkin math*. Four heroes vs. that — how many hits does the boss take to
drop? How many turns before the boss drops a wizard? Those numbers are a first guess, and
here's the truth of the craft: **difficulty is tuned at the table.** Published adventures get
errata; every working DM adjusts HP mid-campaign. The target: the fight should take real
effort — potions drunk, someone maybe down — and the party should win *most* runs. This is
your game-balance capstone, and you tune it the way it's really done: play, feel, adjust,
play again, with Claude as your co-DM on the numbers.

## ⌨️ Your turn

1. **The boss-chamber entry scene** — triggered like any Act II room, written like nothing in
   Act II. Slow. Let the ruin finally say what it is. If Act I planted an echo (your 7.1
   flagged choice), the door of the last room is a fine place for it to sound.
2. **The boss encounter**: the Ruin's Master + 2 goblin minions, in `data/monsters.json` and
   your map's encounter data, wired to the chamber. Your M6 engine already knows how to run
   it — that's the payoff of building the engine first.
3. **Tune it.** Play the fight several times. Too easy? A bit more boss HP, or minions that
   act first. A slaughter? Fewer boss HP, gentler damage die. Change **one number at a time**
   and replay — you'll converge fast. Log your final numbers with Claude and the reasoning;
   that's a designer's changelog.
4. **The treasure.** After victory, a treasure scene. A dusty grimoire of lost spells feels
   right for this party — but it's your dungeon; your call what waits at the bottom of it.
5. **Glue — level up.** After the boss falls: for each standing-or-down hero, roll the class
   hit die (that dice module again), add `modifier(CON)`, raise `max_hp` and `hp`; bump the
   limited skill's uses-per-battle by one. Announce it with a celebration card — the rule-card
   machinery from 5.5 dressed for a party. Add the milestone-vs-XP rule card while you're in
   that file.
6. **The epilogue.** Back out of the ruin, the hook resolved — whatever "the villagers come
   home" looks like in *your* story — and one sendoff line per hero. You wrote each of them a
   moment in Act I; the epilogue is where those moments land. Then the campaign ends
   (cleanly — no crash, no frozen screen; the real "end screen" arrives in 7.4).

**Hints**
- Where do class → hit die live? You could hard-code a dict — or notice heroes are data and
  ask whether the hero JSONs should carry a `hit_die`. Config-vs-code; talk it through, your
  call.
- A hero who ended the fight *down* still levels (they're down, not dead — rule card from M6)
  — decide what HP they stand back up with, and be able to defend it like a DM would.
- Tuning tip: the swinginess is the point of dice, so never judge balance from one run. Three
  runs minimum before touching a number.
- The +1 skill use: make sure it survives the *next* battle's reset — if combat resets uses to
  a hard-coded number, that number just became data, not code.

## ✅ Done when

The boss chamber slows the pacing, the fight takes real effort and the party wins most runs,
victory triggers the treasure, a level-up celebration card shows each hero's hit-die roll and
new max HP, and the epilogue plays through every hero's sendoff before ending cleanly.

Tell Claude **"done with 7.3"**.

---
**Next:** Lesson 7.4 — Your first match — main menu, then play it start to finish 🎉.
