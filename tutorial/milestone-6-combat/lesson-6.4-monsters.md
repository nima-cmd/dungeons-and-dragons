# Lesson 6.4 — Monsters — stat blocks for goblins & friends

> **Milestone 6 · Lesson 4 of 6**

## 🎯 Goal
Retire 6.1's placeholder dicts: real monsters live in `data/monsters.json` as proper stat
blocks, and they load into the **same `Hero` class** your party uses — so every line of combat
code you've written already works on them.

## 🧠 New idea: the stat block — a tiny character sheet, and one combatant type for everyone

**The tabletop concept first.** A **stat block** is a monster's whole character sheet shrunk to
a paragraph. Open any monster book and every entry has the same skeleton: AC, HP, speed, ability
scores, and its attacks with a to-hit bonus and damage dice — "*Scimitar: +4 to hit, 1d6+2
slashing.*" A DM runs a goblin from six lines of text. That's the design lesson: **monsters and
heroes are made of the same numbers.** A goblin rolls d20+4 against Stark's AC exactly the way
Stark rolls d20+3 against its AC 13. One rulebook, both sides of the table. (One honest note:
that printed +4 is DEX +2 with the goblin's *proficiency bonus* baked in — proficiency is a
real-5e layer our lite heroes skip, so for monsters we simply store the finished bonus, as
printed.)

**Now the code payoff — the biggest one this milestone.** Because both sides are the same
numbers, they can be the same *type*. Your `Hero` dataclass already has every field a monster
needs: name, scores, `max_hp`/`hp`, `ac`, `speed`, `skills`, a `token`. So we don't write a
`Monster` class — we load a stat block, reshape it lightly, and call `Hero(**block)` (the `**`
unpacks the dict so each key lands on the matching parameter — the same trick that turns your
party JSON into heroes). From then on, *everything* downstream — initiative's DEX lookup, 6.3's
attack math, HP, the fade at 0 — runs unchanged, because it was only ever written against
`Hero`. Adding a whole bestiary costs zero new combat code. This is what "everything is data"
buys, and it's why we aligned the placeholder field names back in 6.1.

## 👀 See it

Our three canonical monsters, as a table you'll now turn into JSON:

| Monster | HP | AC | Speed | DEX | Attack |
|---|---|---|---|---|---|
| Goblin | 7 | 13 | 6 | 14 | Scimitar, **+4** to hit, `1d6+2` |
| Wolf | 11 | 12 | 7 | 15 | Bite, **+4** to hit, `2d4+2` |
| the Ruin's Master | 30 | 14 | 6 | 10 | Staff, **+5** to hit, `1d10+3` |

(The boss fights alongside **2 goblin minions** — but that's the *encounter's* business, not a
stat-block field. Wolf and boss DEX and the wolf's speed 7 are our call; the rest is
SRD-derived, simplified.)

## ⌨️ Your turn

1. Create `data/monsters.json`: one object keyed by id (`"goblin"`, `"wolf"`,
   `"ruins_master"`), each entry carrying `name`, `max_hp`, `ac`, `speed`, a `scores` dict
   (DEX at minimum), a `token` filename, and an `attack` dict — name, `bonus`, `damage`
   notation, `range` (1 = melee).
2. In `src/combat.py` (or a small loader beside it), write the reshape-and-load: read the
   block, fill in what `Hero` requires that monsters don't carry (`character_class` — "monster"
   works, `is_player_controlled=False`, empty `personality`, no portrait), tuck the attack
   into `skills` as its one entry, set `hp = max_hp`, then `Hero(**block)`.
3. Point encounters at the bestiary: the campaign scene's `"encounter"` entries become
   `{"id": "goblin", "cell": [12, 7]}` — stats gone, looked up at load time. Keep the
   auto-suffixed display names ("Goblin A", "Goblin B") when an id appears more than once.
4. Attack bonus, two dialects: a monster's skill states a flat `bonus`; a hero's names an
   `ability`. Make 6.3's resolve function accept either — use `bonus` if the skill has one,
   else the ability modifier. Two lines, and the whole bestiary format snaps in.
5. **Tokens — your call on timing.** Proper hand-drawn 64px goblin/wolf/boss tokens (same craft
   rules as your hero tokens: readable at token size, transparent PNG, your own design), *or*
   tinted placeholder circles for now and an art catch-up session later. Menace can wait;
   the milestone can't.
6. Extend the `src/combat.py` self-test: load `data/monsters.json`, spawn the goblin-pair
   encounter, and print each loaded combatant's name, HP, AC, and attack — proof the reshape
   produced real `Hero`s.

**Hints**
- `Hero(**block)` explodes with `unexpected keyword argument` if the block carries a key the
  dataclass lacks (like `attack` before you move it into `skills`) — reshape means *remove*
  what you relocate. `dict(block)` first, so you never mutate the loaded JSON.
- Don't hand every goblin the same `Hero` object — two names, one HP pool, spooky shared
  damage. Build a fresh `Hero` per encounter entry (fresh `scores`/`skills` dicts too).
- The wolf's speed 7 means it genuinely outruns your heroes' 6 — that's flavor, and in 6.6
  it'll matter.
- Whichever token path you chose, `pygame.Surface` + `set_colorkey` or a transparent PNG both
  blit fine — but keep the *filename* in the stat block either way, so swapping placeholder
  art for real art later is a data change, not a code change.

## ✅ Done when

`python3 -m src.combat` prints a spawned encounter with real goblin stats loaded from JSON, and
in the game the 6.1 fight now runs on bestiary monsters — 6.3's attack drops a data-driven
goblin without a single combat-code change. Say that out loud once; it's the point.

Tell Claude **"done with 6.4"**.

---
**Next:** Lesson 6.5 — Allies think for themselves — priority-rule AI for your party.
