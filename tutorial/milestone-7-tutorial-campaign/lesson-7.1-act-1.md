# Lesson 7.1 — Act I — arrival, roleplay, and the hook

> **Milestone 7 · Lesson 1 of 4**

## 🎯 Goal
Write Act I of the tutorial campaign — the arrival, an NPC conversation, one Charisma check, and
the decision to enter the ruin — replacing M5's placeholder scenes with the real thing. The
engine is finished; this milestone you change chairs. You're not the programmer this month.
You're the **author**.

## 🧠 New ideas: the hook, the stakes, and failing forward

Every published D&D adventure — every one, from the starter box to the thousand-page epics —
opens by answering one question fast: **why does the party care?** That answer is called the
**hook**. It has three parts, and they're the craft of this whole lesson:

- **The hook** — the thing that pulls the party in. Not "there is a dungeon nearby" (so what?)
  but a *person* with a *problem* the heroes can't walk past.
- **The stakes** — what happens if the party does nothing. If the honest answer is "nothing
  much," the hook isn't done yet. Stakes make choosing to help *mean* something.
- **A moment per hero** — one beat in the opening where each party member gets to be
  themselves. One line of dialogue, one small gesture. It's how four stat blocks become four
  characters at the table.

And one rule of DM craft that will shape your Charisma check: **fail forward**. At a real
table, a failed check must never be a locked door with no key — "you fail, nothing happens"
kills a game dead. Failure changes the *path*, not the *destination*: the frightened villager
won't talk, but you find her dropped basket by the ruin's mouth anyway. Both branches move the
story forward — differently.

Here's a story frame, **offered, not assigned** — keep it, bend it, or throw it out entirely:
*a quiet village near an old ruin; villagers have gone missing; the party arrives and
investigates.* There's room in that shape for the kind of melancholy your party's namesakes
carry — a ruin that was once something gentler. Your call, start to finish. The lessons in
this milestone give structure and craft; the story is yours.

## 👀 See it

A worked example — deliberately from a *different* story, so yours stays yours. A weak opening
and a strong one for some lighthouse adventure:

> **Weak:** "You arrive at a lighthouse. It is old. There may be treasure inside."
>
> **Strong:** "The lighthouse has been dark for nine nights, and tonight the fishing boats go
> out anyway — there's nothing left to eat. The keeper's daughter meets you on the cliff path,
> lamp in hand. 'He wouldn't just leave the light,' she says. 'He *wouldn't*.'"

Hook (the keeper is missing), stakes (boats sail blind tonight), and a person to care about —
in four sentences. Notice the length: your narration renders through the typewriter from 5.1.
**Two to four sentences per scene.** Long paragraphs die in a typewriter; short ones breathe.

## ⌨️ Your turn

1. **On paper first** (or in a scratch file — this is Session-Zero-style work, no code): write
   one sentence each for your hook, your stakes, and a moment for Stark, Frieren, Fern, and
   Sein. Five sentences of planning that will steer every scene you write.
2. **Small engine glue** — Act I is pure narration and choices: no map yet. Give scenes an
   optional flag, and honor it in `src/adventure.py` where the map is drawn:
   ```python
   if scene.get("map_visible", True):
       # ...the existing map drawing...
   ```
   A few lines, defaulting to `True` so every existing scene is untouched. Act I scenes set it
   to `false` — which means the battle map *appears* for the first time when Act II starts.
   That's not a technicality; that's a reveal, and you get to stage it.
3. **Write Act I** in `data/campaign/tutorial_campaign.json`, replacing the M5 placeholders:
   - an **arrival scene** (your hook, in 2–4 typewriter-sized sentences),
   - an **NPC conversation** built from choice scenes (5.3's machinery). Craft rule: choices
     must **matter**. At least one choice here should echo later in the campaign — decide now
     which one, and jot it down; lesson 7.2 gives you the tool (flags) to make the echo real.
   - one **CHA check** (5.4's machinery) — persuading the frightened villager to tell what she
     saw. Success and failure both point at the ruin, by different roads. Fail forward.
   - the **decision to enter the ruin** — the act's closing choice.
4. **Read it aloud once.** All of it, in your DM voice. Awkward sentences hide from the eye and
   ambush the ear — every working DM and novelist does this pass.
5. **Play it.** `python3 -m src.main`, run Act I end to end. Then run it again and take the
   *other* branch of the CHA check.

**Hints**
- To see both check branches without replaying on dice luck: temporarily set the check's `dc`
  to 1 (can't fail) and then 30 (can't succeed). Put the real DC back after — and pick that DC
  from 0.2's table like a DM would (10 easy, 15 medium — a frightened witness is probably 12ish).
- Who's rolling? A persuasion check belongs to the party's best talker — check the CHA column
  in the party table. Some parties are... not charming. That's fine and a little funny; low-odds
  checks are exactly why fail-forward matters.
- Scene `id`s are for you, not the player — name them so Act II's you can read them
  (`"act1_arrival"`, not `"scene7"`).
- If the JSON won't load, the error names a line number — the usual suspects are a trailing
  comma or an unescaped quote inside your narration.

## ✅ Done when

Act I plays start to finish with **no map on screen**, both branches of the CHA check lead to
the ruin by different roads, and the act ends on the choice to go in. Read-aloud pass done.

Tell Claude **"done with 7.1"**.

---
**Next:** Lesson 7.2 — Act II — into the dungeon (exploration meets combat).
