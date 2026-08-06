# Lesson 6.1 — Act I — arrival, roleplay, and the hook

> **Milestone 6 · Lesson 1 of 4**

## 🎯 Goal
Write Act I of the real tutorial campaign — arrival, an NPC conversation, one social check, and
the decision to enter the ruin — as pure narration and choices, with the battle map hidden until
Act II.

## 🧠 New ideas: the hook, the stakes, and failing forward

Your engine is done. This milestone, **you change jobs**: from engineer to author. Every published
D&D adventure — the ones DMs buy in stores — is exactly what you're about to write: a structured
set of scenes, checks, and encounters that a DM performs at the table. Writing one is how you
learn to *be* a DM. Three craft rules carry the whole act:

- **The hook** — *why the party cares*. "There is a dungeon nearby" is a location, not a hook.
  "Villagers have gone missing, and the trail leads to the old ruin" is a hook: it gives the
  party a reason, and it gives the player a question they want answered.
- **The stakes** — what happens if the party does *nothing*. More people vanish? Winter comes and
  the village can't survive short-handed? Stakes turn "you may explore" into "you must act."
- **One moment each** — a table of four players goes sour when one hero does everything. Give
  Stark, Frieren, Fern, and Sein one small beat apiece in Act I — a line, a choice aimed at them,
  a detail only they'd notice.

Two structural rules, straight from real DM practice:

- **Choices matter** — at least one Act I choice must change a later scene, even a little. The
  data-level trick is **branch and remerge**: a choice splits into two different scenes, which
  then flow back to the same place. The story converges; the *texture* differs. That's enough —
  players remember "the game noticed what I picked."
- **Fail forward** — a failed check must *never* be a dead end. On the social check below,
  success and failure both lead onward — just differently. At a real table, a DM who says "you
  fail, nothing happens" has stalled the game; a DM who says "you fail, and now the villager
  slams the door — but you glimpsed a child's toy on the floor behind her" has *raised* the
  stakes. Failure is a plot twist, not a wall.

**One small piece of engine glue:** Act I is all talk — no map yet. Scenes get an optional flag:

```json
{ "id": "arrival", "map_visible": false, "narration": "...", "next": "..." }
```

A few lines in `scripts/dm.gd` (or the adventure script that listens to it): when a scene loads,
read `scene.get("map_visible", true)` — note the default, so every existing scene keeps working —
and show or hide the map, fog, and token layers to match. When Act II's first scene arrives
without the flag, the map appears. A fade-in makes it a lovely reveal, but a simple show works.

## 👀 See it

Authors outline before they write. Sketch Act I as boxes and arrows on paper *first* — something
like this shape (yours will differ):

```
arrival ──▶ village_square ──▶ [choice: who do you talk to?]
                                 ├─ elder_scene ──┐
                                 └─ tavern_scene ─┴─▶ frightened_villager
frightened_villager ──▶ [CHA check, DC 12]
                          ├─ success: she tells you what she saw
                          └─ fail: she won't speak — but you notice something
both ──▶ decision: enter_the_ruin ──▶ (Act II)
```

The story frame on offer — **yours to change entirely**: a quiet village near an old ruin;
villagers have gone missing; the party investigates. If you want a compass, the tone Frieren does
so well — quiet, lived-in melancholy — fits a theme like *the ruin was once something gentler*.
But this is your adventure. **Your call — the biggest self-directed design decision in the whole
tutorial.**

## ⌨️ Your turn

1. **Glue first:** add the `map_visible` handling to `scripts/dm.gd` / your adventure script.
   Verify it works by adding the flag to one of the old placeholder test scenes and running —
   map gone.
2. **Outline on paper:** hook, stakes, and the four hero moments (a literal checklist — tick
   each hero off).
3. **Write Act I** into `data/campaign/tutorial_campaign.json`, replacing the placeholder test
   scenes from M4. You need: an arrival scene, an NPC conversation built from choice scenes
   (with one branch-and-remerge choice), one **CHA social check** — persuading someone
   frightened works well — where success and failure both lead forward *differently*, and a
   final scene where the party chooses to enter the ruin. Every Act I scene gets
   `"map_visible": false`.
4. **Rule cards review:** open `data/rule_cards.json` and check which cards will fire during
   Act I. The player's very first check happens here — does the check/DC card appear at that
   moment, and does it read well *right there*? Placement is content authoring too.
5. **Read every narration line aloud, once.** The typewriter prints at talking speed — 2–4
   sentences per scene is the ceiling. If you're bored reading it aloud, the player will be
   bored watching it type. Cut.
6. **Verify:** play Act I start to end **twice** — once passing the check, once failing it.
   (To force both branches quickly, temporarily set the DC to 1, then to 25, then restore it.)

**Hints**
- JSON is unforgiving: a missing comma or a stray trailing comma kills the whole file. If the
  campaign won't load, `JSON.parse_string` returned `null` — run headless and check the error line.
- Scene ids are for *you* — readable `snake_case` names (`frightened_villager`, not `scene7`)
  will pay off when Act II cross-references them.
- The check scene shape is the one you built in 4.4 — same fields, now with real content and a
  real reason for the DC you pick (an easy ask of a scared stranger: DC 10–12).
- Writing dialogue for four heroes feels like a lot — it's not. One line each. Sein asks the
  gentle question; Stark says the blunt thing. Small beats.

## ✅ Done when

Act I plays from arrival to the ruin's threshold with the map hidden throughout, both check
branches lead somewhere (differently), and at least one choice changes a later scene.

Tell Claude **"done with 6.1"**.

---
**Next:** Lesson 6.2 — Act II — into the dungeon (exploration meets combat).
