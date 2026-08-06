# Lesson 6.3 — Act III — the boss, the treasure, level 2

> **Milestone 6 · Lesson 3 of 4**

## 🎯 Goal
Write the finale — boss chamber, boss fight, treasure, epilogue — tune the fight until it's
*earned*, and give the party the sweetest reward in D&D: level 2.

## 🧠 New ideas: dread is pacing, balance is playtesting, and hit dice

Three author's tools for a finale:

- **Dread is pacing.** Act II narration was quick — two sentences, keep moving. At the boss
  chamber door, *slow down*. Give the approach its own scene. Shorter sentences. A detail the
  player must sit through the typewriter to receive. Horror movies don't show the monster first;
  they show the door. The pace change itself tells the player: this is different.
- **Balance is playtesting, not math.** No formula tells you whether the Ruin's Master (HP 30,
  AC 14, +5 to hit, 1d10+3) plus two goblin minions is fair for your level-1 party — you find
  out **at the table**, the way real designers do. Play the fight several times with Claude,
  watch what happens, and tune *the data* (`data/monsters.json`, potion count — never code).
  The target feel: the party wins **most** runs, someone usually goes down along the way, and
  victory feels earned. Steamroll → boss too weak; party wipes half your runs → too strong.
- **Hit dice — the real 5e leveling rule.** Every class has a **hit die**: Fighter **d10**,
  Wizard **d6**, Cleric **d8** (it's why Stark out-HPs Frieren from level 1). On leveling up,
  you roll your hit die, add your **CON modifier**, and add the result to your max HP. That's
  the honest tabletop rule, and it's exactly what we'll code. (Real tables often take a fixed
  average instead of rolling — rolling is more fun for us.)
- **When do you level?** Two real-table camps: **XP leveling** (every monster is worth points,
  tally to a threshold) and **milestone leveling** (the DM levels the party when the story says
  so — "you beat the boss"). We use milestone — simpler, and honestly what most modern tables
  run. Both belong on a rule card.

**Engine glue — the level-up, smallest honest version:** after the boss falls, each hero gets
hit-die-roll + CON modifier added to `max_hp` (and heal them to full — a kindness real DMs grant
between adventures), plus **+1 max use of their limited skill** (Power Strike 3/battle, and so
on). Then a celebratory **level-up card** — your rule-card popup already knows how to interrupt
the game with a panel; a festive cousin of it works beautifully. Where does the hit die live?
The long-term-maintainable answer: a new `hit_die` export on `Hero` in `scripts/hero.gd`, set in
each `.tres` — data on the hero, not a `match` statement in code.

## 👀 See it

Two versions of the same door:

> *The corridor ends at a door. You open it and the Ruin's Master attacks!*

> *The corridor narrows. The dust here is older — undisturbed, except for one set of tracks,
> leading in. The door at the end stands open, just slightly. It is very quiet.*

Same information. The second one makes you *hesitate before clicking*. That hesitation is the
whole craft.

And before you write the epilogue, reread your Act I hook. The epilogue's one job is to answer
it: the missing villagers, the ruin's old gentleness, whatever you promised. Endings are where
hooks come home.

## ⌨️ Your turn

1. **The approach:** one or two boss-chamber-entry scenes (room-triggered, like Act II — but
   paced like a held breath). What was this place, before? If you took the "once something
   gentler" thread, here's where it pays.
2. **The boss encounter:** the Ruin's Master + 2 goblin minions from `data/monsters.json`, in
   the boss chamber you painted back in 3.2, with an after-victory scene.
3. **Glue: level up.** The `hit_die` export on `Hero` (set all four `.tres` — Fern's apprentice
   wizard d6, same as Frieren), the level-up function (roll + CON mod → `max_hp`, heal to full,
   +1 skill use), called from the victory scene, and the celebration card showing each hero's
   roll. Work through it with Claude; keep it under ~20 lines plus the card.
4. **Rule card:** leveling up — hit dice per class, XP vs milestone, which one we use.
5. **The treasure:** a post-victory scene with a find that *means* something — a dusty grimoire
   feels right for this party, but **your call** entirely.
6. **The epilogue:** resolution of the hook, then each hero's one-line sendoff — the bookend to
   Act I's "one moment each." Four lines, one apiece, read aloud before they're final.
7. **Tune:** play the boss fight at least three times with Claude keeping notes — who went down,
   how many rounds, how close it felt. Adjust `monsters.json` numbers (HP and to-hit move the
   feel fastest) between runs until it lands in the target zone.

**Hints**
- Tuning levers, gentlest first: boss HP → goblin HP → boss to-hit → damage dice. Move **one**
  number at a time or you won't know what worked.
- The level-up must fire *after* victory but *before* the treasure/epilogue scenes — riding the
  victory scene's flow (a field like `"level_up": true`, or a call in the victory path) keeps
  it in data. Your call.
- Rolling the hit die with your own dice bag: `Dice.roll(hero.hit_die)` — the autoload from M1
  still doing all the work.
- If healing to full feels too generous for your table, don't — DM's prerogative. Note what you
  chose and why; that's a design decision, not an oversight.

## ✅ Done when

The boss fight has been tuned until it takes real effort but the party wins most runs, victory
triggers the level-up card with rolled HP gains and +1 skill uses, and the epilogue answers your
Act I hook with a sendoff line for each hero.

Tell Claude **"done with 6.3"**.

---
**Next:** Lesson 6.4 — Your first match — main menu, then play it start to finish 🎉.
