# Lesson 8.5 — Write your own campaign: a fresh adventure, entirely yours

> **Milestone 8 · Lesson 5 of 6**

## 🎯 Goal
Author `data/campaign/my_campaign.json` — a complete original adventure in your own world, with
the CPU party in mind — plus your first *authoring tool*: a six-line validator that catches
broken scene links before play does.

## 🧠 New ideas: prep situations, not outcomes — and tools that check your work

This is M6's craft with the training wheels off: no story frame on offer, no scene list to
follow. Two new ideas carry it.

**Prep is a list of situations, not a script of outcomes.** The classic new-DM mistake is
writing *"the party fights the goblins at the bridge"* — an outcome. Write the **situation**
instead: *"goblins hold the bridge and demand a toll they know is outrageous."* Fight, pay,
haggle, swim, bluff — the situation supports all of them; an outcome supports one. This matters
double now, because your players are 8.3's CPU party: the personality noise means **you cannot
know** whether Stark charges or (this once) hesitates and lets Sein try kindness first. Don't
fight that — it's the fun. You're building branches for characters, not rails for a lever. When
they surprise you at the table, 8.1's craft takes over; when they surprise you *in the data*,
branch-and-remerge (6.1) keeps the file finite.

**A validator: your first authoring tool.** One typo'd `next` id and the story hits 4.3's silent
dead end — at the worst moment, mid-playthrough. You already write programs that *are* the work;
tonight you write a program that **checks** the work: loop over the scenes Dictionary, gather
every id each scene points at, and print the ones that don't exist. Six lines, and an entire
class of bug dies before the table ever sits down. (This is why real studios have more tools
programmers than gameplay programmers.)

## 👀 See it

Finding *your* adventure — prompts, not prescriptions. What places do you love in fiction: a
lighthouse, a night market, a glacier, a library too big to map? What mood: melancholy ruin
(Frieren's home turf), creeping dread, a heist's giddiness? Pick a place and a mood, then ask
the hook question from 6.1 — *who needs something, and what happens if nobody acts?* — and
you have a campaign seed.

Blank page too blank? You built a machine for this: run 7.3's quest madlibs a few times and
7.2's tables for texture, keep the roll you like, and **rewrite it until it's yours**. The
generator as brainstorming partner is a real authors' technique — your call whether to start
from its skeleton or from nothing.

## ⌨️ Your turn

1. **Seed first:** place, mood, hook, stakes — four lines on paper. Show Claude; sharpen until
   the hook makes *you* want to know what happens.
2. **Outline as boxes and arrows** (the 6.1 habit), against this structural checklist — it's
   requirements, not suggestions:
   - three acts or an equivalent shape you can defend;
   - at least one **meaningful branch** (changes more than one line downstream);
   - one **social check** and one **exploration check**, minimum;
   - two combats, the second **tuned as the climax**;
   - **fail forward on every check** — each `on_fail` leads somewhere that moves the story;
   - **tags and `say` lines** on your choices — this campaign will be played by the CPU party,
     so give their personalities something to grab and their voices something to say (8.3);
   - a map: paint a new dungeon (3.2) **or** generate one (7.1) and dress it with story —
     your call, both are honest.
3. **Write it** into `data/campaign/my_campaign.json`. Same scene shape as ever — the engine is
   done and stays done. Narration at typewriter pace: 2–4 sentences, read aloud, cut (6.1).
4. **Build the validator** — a temporary function or script over the loaded `scenes` Dictionary:
   for every scene, collect each id it references (`next`, every choice's `next`, a check's
   `on_success`/`on_fail`) and print any that `scenes` doesn't have, with the offender's id.
   About six lines. Hints below, not code — it's your tool.
5. **Pre-flight:** validator prints nothing; every check's DC has a reason you can say out loud
   (0.2's ladder); climax gut-check with Claude — count actions per round on each side, M5
   experience style — then adjust monsters or count.
6. **Verify:** all-CPU toggle on (8.3), play Act I hands-off. Watch where the party's choices
   drift from the path you imagined — note it, don't fix it. That drift is data about your
   branches, and tomorrow you'll be improvising around it live.

**Hints**
- Validator shape: outer loop over `scenes`, inner loop over that scene's referenced ids, one
  `if not scenes.has(target)` with a loud print naming both ends. Gathering the referenced ids
  is the only real work — mind the optional fields (`get` with defaults, as ever).
- Run the validator headless after every writing session, not once at the end — broken links are
  cheapest the minute you make them.
- Scene ids stay readable `snake_case` — in 8.6 *you* will be scanning this file mid-session,
  as your own module notes.
- Tags: a choice can carry two (`["brave", "kind"]`), and untagged is fine — neutral choices are
  the baseline the personalities push against.
- If an act balloons past ~10 scenes, that's a second adventure trying to be born. Park it —
  DESIGN.md has a list for that.

## ✅ Done when

`my_campaign.json` meets every line of the structural checklist, the validator runs silent, and
Act I plays hands-off with the CPU party — including at least one moment where they didn't do
what you expected and the campaign carried on anyway.

Tell Claude **"done with 8.5"**.

---
**Next:** Lesson 8.6 — Run the table: a full session with you in the DM's chair. 🎓
