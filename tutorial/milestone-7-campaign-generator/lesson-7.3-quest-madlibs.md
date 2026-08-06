# Lesson 7.3 — Quest madlibs: generated adventure hooks

> **Milestone 7 · Lesson 3 of 5**

## 🎯 Goal
Give every generated dungeon a *reason*: `data/tables/quests.json` full of templates and word
lists, and a generator that writes an adventure hook — one the dungeon actually keeps its
promises about.

## 🧠 New idea: template + word-list generation (the honest name: madlibs)

A dungeon with no story is a maze. What a real DM improvises first is the **hook** — the one
sentence that makes the party care: *"The bandit king has taken the temple bell into the flooded
mine. The old ferryman begs you to bring it home."*

The generation technique is one you already know from childhood: **madlibs**. Write a sentence
with blanks, keep word lists for each blank, roll to fill them:

```
"The {villain} has taken {treasure} into {place}. The {npc} begs you to bring it home."
```

GDScript fills the blanks with **`String.format()`** handed a Dictionary — new syntax, tiny:

```gdscript
var hook = template.format({
    "villain": "the bandit king",
    "treasure": "the temple bell",
    "place": "the flooded mine",
    "npc": "the old ferryman",
})
```

The keys match the `{names}` in the braces; `format` swaps them in. Multiple templates × several
lists multiply fast: 5 templates and four lists of 10 is fifty thousand distinct hooks.

And one more idea — small but profound — **generation consistency**. If the hook names a villain
and a treasure, the dungeon must *deliver* that villain and that treasure: the boss room holds
`{villain}`, the final chest holds `{treasure}`. Random parts that ignore each other feel like a
slot machine; random parts that *agree* feel like an author. The fix is just data flow — the
quest is rolled first, and the generator passes its picks into the room-stocking you built
in 7.2 — but it's the entire difference between random and coherent.

## 👀 See it

Take the template above and roll it by hand three times against tiny mental lists. Notice two
things: how fast distinct little stories appear, and how *word choice does all the work* — "the
bandit king" and "a heartbroken revenant" produce completely different adventures from the same
skeleton. The lists are where the flavor lives. That's why you're writing them, not Claude.

## ⌨️ Your turn

1. Create `data/tables/quests.json`: a `"templates"` array plus one word-list array per slot —
   `"villains"`, `"treasures"`, `"places"`, `"npcs"`.
2. **Write the lists yourself — 10+ entries each.** This is your world's voice: quiet,
   lived-in, Frieren-shaped melancholy if you want (a village that outlived its mage, a bell
   nobody remembers the sound of). 3–5 templates too — vary the shape, not just the words
   (a plea, a rumor, a bounty notice).
3. In `dungeon_generator.gd`, add a quest step that runs **before** room stocking: pick a random
   template and one entry per list (the seeded `rng` keeps a seed = one exact adventure), then
   `format()` the hook string. Keep the *picks* too, not just the sentence — return something
   like `{"hook": ..., "villain": ..., "treasure": ..., "place": ..., "npc": ...}`.
4. Wire the consistency: the boss in the last room takes the quest's `villain` as its display
   name (stat block stays the Ruin's Master's — a rule card moment: reskinning stats under new
   names is a beloved real-DM trick), and the final room's chest holds the quest's `treasure`.
5. Verify headless: a temporary loop printing **10 generated hooks**. Read them aloud.
6. Now the legitimate dev activity nobody warns you about: **editorial taste.** Some hooks will
   be great, some will clunk ("The rat has taken the rat into the rat cave"). Cut words that
   collide, rewrite templates that read stiff, add entries where lists feel thin. Reroll, reread,
   repeat until *most* of the ten make you want to play them.

**Hints**
- `format()` leaves any `{slot}` it wasn't given sitting literally in the string — if a raw
  `{npc}` survives into a hook, a template names a slot your Dictionary didn't fill (or a typo:
  keys are case-sensitive).
- Grammar traps: mixing "the bandit king" and bare "bandit king" in one list yields "The the…" —
  pick one convention per list and note it in a `"note"` key.
- Rolling the same word twice (villain *and* npc lists sharing an entry) reads silly; either keep
  the lists disjoint or reroll on collision — **your call**.

## ✅ Done when

Ten printed hooks in a row read like real adventure seeds — and the generator's returned data
shows the boss named after the hook's villain and the final chest holding the hook's treasure.

Tell Claude **"done with 7.3"**.

---
**Next:** Lesson 7.4 — The generated DM: templated narration ties it all together.
