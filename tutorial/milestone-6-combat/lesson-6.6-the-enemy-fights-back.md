# Lesson 6.6 — The enemy fights back — enemy AI, victory & defeat

> **Milestone 6 · Lesson 6 of 6**

## 🎯 Goal
Give the monsters a brain of their own — with *personality* — and give battles an ending:
victory hands the story back to the DM, defeat is narrated kindly and offers a retry. When this
lesson is done, Milestone 6 is a complete, fight-it-for-real combat engine.

## 🧠 New ideas: data-driven personality — and memory that survives a turn

**The tabletop truth first.** At a real table, monsters aren't played by a referee — they're
played by the DM *in character*. Goblins are cowardly opportunists: they swarm whoever's
closest and pick on the weak. A boss is proud: it turns on whoever *dared to hurt it*. Reading
the monster's nature is half of running a good fight — and it's what makes fights feel authored
instead of random.

**Code idea one: personality as data.** The enemy brain is 6.5's pattern again — priority rules
returning an intent dict, same shape, brain decides / combat executes. The new move is that
*which* rules run comes from the stat block. Give each monster in `data/monsters.json` an
`"ai"` field:

- `"mob"` (goblins, wolves): attack the **nearest** hero; ties go to the **weakest**. Simple,
  swarmy, believably goblin.
- `"grudge"` (the Ruin's Master): attack **whoever hurt it last**; nobody has yet (or they're
  down) → fall back to mob. Proud, vengeful, believably boss.

One brain file, several personalities, and adding a new temperament later is a JSON word plus a
few lines — the same everything-is-data dividend as 6.4.

**Code idea two: cross-turn memory.** "Whoever hurt it last" can't be computed from the current
board — it's *history*. So the attack resolution leaves a stamp: whenever damage lands, record
the attacker on the victim (a `last_attacker` mark). Turns later, the grudge rule reads the
stamp. That's all "memory" ever is in game AI: a fact written down when it happens, read when
it matters.

And when one side runs out of fighters, combat needs to **end** — victory rejoins the DM's
story (the encounter scene's `next`, exactly like a choice or a check resolving), and defeat
restores a snapshot taken at combat start. You met `deepcopy` in 6.5 guarding skill uses; here
you reuse it *consciously*, for its other classic job: freezing a moment so you can return to it.

## 👀 See it

Run tomorrow's fight in your head with the brains above. Two goblins (mob) rush Fern, the
nearest wizard — she's also the squishiest, and they "know." Stark lands 9 damage on the boss;
the stamp is written; the boss wheels on Stark and ignores the goblins' logic entirely. You can
*read the personalities off the board* — that's the legibility bar from 6.5, holding for the
enemy team too.

## ⌨️ Your turn

1. Create `src/enemy_ai.py`: `choose_action(me, allies, enemies)` — same signature, same intent
   dicts (`attack` / `move_toward`; monsters don't heal in v1). Branch on `me`'s `ai` field:
   mob = nearest, ties → lowest HP; grudge = `last_attacker` if alive and standing, else mob.
   Out of range → `move_toward` the would-be target. Add the `"ai"` field to all three stat
   blocks.
2. The stamp: in 6.3's resolve, when damage lands, record the attacker on the target. Combat
   turns: monsters now ask their brain instead of auto-passing — the last auto-pass line from
   6.2 retires, and the greedy movement plus attack execution from 6.5 need no changes at all.
3. **Victory** — after each turn, if every enemy is down: narrate the win, discard the battle
   skill copies (uses reset by design — 6.5 already paid for this), apply your table ruling
   from step 5, hand control back to the DM at the encounter scene's `next`. The map, fog, and
   party position simply persist — the fight happened *on* the map, so there's nothing to
   restore. Un-split the four tokens back into the exploration token.
4. **Defeat** — if every hero is down: narrate it *kindly* (the party is defeated, not dead —
   this app teaches, it doesn't punish), and offer **Retry**. At combat start, take a snapshot —
   `copy.deepcopy` of each combatant's mutable battle state (HP, cell, downed-or-not) — and on
   retry, restore it and start the encounter fresh, new initiative and all.
5. **Your call — a real table ruling:** what's the party's HP after victory? Our recommended
   ruling: survivors keep their current HP, downed heroes stand back up at 1 HP. But real
   tables argue exactly this (that's what short rests and post-fight healing are for) — so
   decide *your* table's rule, tell Claude your reasoning, and implement the one you chose.
6. Rule card: `down_not_dead` — our 0 HP means "down," but the full 5e rule is **death saving
   throws**: at 0 HP you roll a bare d20 each turn — 10+ succeeds; three successes and you're
   stable, three failures and you die; a nat 20 springs you up with 1 HP. High drama,
   deliberately parked for iteration 2.
7. Verify both endings. Winning is straightforward now that you have three allies. For defeat,
   *engineer* a loss: charge your hero in alone and have the allies hang back — or temporarily
   fight the boss without them.

**Hints**
- `last_attacker` can live as an attribute stamped onto the combatant at battle time, or in a
  dict `combat` keeps (`victim → attacker`). Either works; the dict keeps `Hero` pristine —
  pick one and note why.
- "Nearest" is your Chebyshev distance from 6.3; "ties go to weakest" is a two-level sort —
  `sorted(heroes, key=lambda h: (distance(me, h), h.hp))` compares tuples element by element.
  Your 6.1 lambda, one size bigger.
- The grudge fallback matters: test the boss *before* anyone hits it — no stamp yet — and after
  its grudge-target goes down. Both paths should visibly go mob.
- Restore the snapshot by copying values **back into the live hero objects** — the sheet panel
  and tokens hold references to them; swapping in the snapshot copies leaves the UI pointing
  at stale heroes.
- Check end states in one place, after every completed turn — sprinkling `is it over?` checks
  around the code is how a "won" battle keeps taking turns.

## ✅ Done when

You win one encounter — goblins visibly mob, the boss visibly holds its grudge, victory is
narrated, skill uses are fresh, your HP ruling applies, and the DM carries the story on with
the map as you left it — and you deliberately lose one: a kind defeat, a Retry, and the same
fight starting over from its opening positions. **Milestone 6 complete: you have built — and
learned — real D&D combat.**

Tell Claude **"done with 6.6"**.

---
**Next:** Lesson 7.1 — Act I — arrival, roleplay, and the hook.
