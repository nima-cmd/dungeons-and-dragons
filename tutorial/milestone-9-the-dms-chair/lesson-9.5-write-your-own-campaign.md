# Lesson 9.5 — Write your own campaign: a fresh adventure, entirely yours

> **Milestone 9 · Lesson 5 of 6**

## 🎯 Goal
Author `data/campaign/my_campaign.json` — a complete adventure that is **yours**: your world,
your hook, your villain. This is Milestone 7's craft with the training wheels off: no
teaching-campaign to mirror, no prescribed story. A content lesson — the only new code is a
six-line tool.

## 🧠 New idea: prep is situations, not outcomes

Every campaign scene you've written so far, *you* also played — so a secret assumption crept
in: that the author knows what the party will do. In 9.6 your party is four CPU players with
personality weights and jitter. **They will surprise you.** Frieren will poke the thing you
meant as scenery. On one run Fern wades the river you were sure she'd backtrack from.

So write **situations, not outcomes**. The difference:

- *Outcome prep:* "The party persuades the gate guard, then ambushes the smugglers at the
  docks." (A script. The first off-script pick derails it.)
- *Situation prep:* "The guard is bribable but scared of his captain. The smugglers load the
  boat at moonrise, dock three. What the party does about it is their business." (A situation.
  *Every* pick leads somewhere, because the world has facts instead of a plot.)

This is 9.1's craft written into data: every choice worth offering has tags a CPU hero can
feel something about; every check fails *forward*; and the surprise picks aren't a bug in your
campaign — they're the fun. **Design for the party you built, not the party you imagine.**

## 👀 See it

The skeleton shapes you already speak, stacked into an adventure (yours will differ — that's
the point):

```
ACT I    hook scene → a social scene (persuade? intimidate? — CHA/WIS check)
             → a real branch: two ways into Act II, both true paths, neither "wrong"
ACT II   exploration (a map!) → an exploration check (find the thing / trigger the thing)
             → combat #1 (a warm-up: message "this place bites")
ACT III  the reveal → the climax combat (tuned: this one should cost them something)
             → resolution scene(s) — what changed because they came?
```

Every scene shape in it — `narration`, `choices` (+ `tags`, + `say`), `check` (+ branches),
`encounter`, `next` — is one you've authored before. What's new is only that nobody hands you
the story.

## ⌨️ Your turn

1. **Find the hook first** (paper before JSON). Prompts, if the page is blank: What's a place
   you'd want to walk around in? Who wants something they can't get alone? What's behind the
   door nobody opens? *Your call:* the 8.3 quest tables can roll you a skeleton to rewrite —
   generated bones, hand-written soul — or start from nothing. Both are real DM prep styles.
2. Write `data/campaign/my_campaign.json`. Structural requirements (the *only* requirements —
   the content is untouchable):
   - **3 acts** or an equivalent shape with a beginning, a turn, and a climax;
   - **≥1 meaningful branch** — paths that actually differ, not a corridor with two doors;
   - **one social check and one exploration check**, minimum;
   - **two combats**, the climax tuned to threaten (9.6's DM screen can soften it live —
     author it brave);
   - **fail-forward everywhere**: every check failure branches to story, never to a wall;
   - **tags and a few `say` lines** so the CPU party has real picks and table talk;
   - **a map**: hand-author a `.txt` (4.2 style) or generate one with 8.1 and dress it —
     your call.
3. Build your first **authoring tool**: a link validator, about six lines at the bottom of a
   `__main__` block or a tiny script — loop the campaign's scenes, collect every id referenced
   by `next` and check-branches, print any that don't exist. Hints, not code: you have a dict
   of scenes; every reference either has a scene or it doesn't; a set of known ids makes the
   check one `in`. (Real studios call this a *content pipeline*. Yours is six lines. Same
   species.)
4. Run the validator, fix what it catches, then play-test Act 1 with the all-CPU toggle from
   9.3 and just *watch* what they do with it.

**Hints**
- Write scene ids like prose (`"crypt_first_hum"`, not `"scene12"`) — you'll be staring at
  these in the validator's output and the DM screen.
- Stuck mid-act? Ask 9.1's question of every scene: *what would failure make interesting
  here?* If nothing, that check shouldn't exist — narrate through and spend the dice where
  they matter.
- The validator will catch a typo'd id on your first run. This is not a prediction about your
  care; it's a prediction about campaign files. That's why real pipelines exist.
- Tune the climax against the party math you know cold by now (M6): action economy — four
  heroes at level ~2 versus how many actions per round on the monster side?

## ✅ Done when

The validator prints a clean bill (no unknown ids), and Act 1 plays end-to-end with the CPU
party — including at least one moment where they did something you didn't plan for, and the
campaign held. Bring that moment to 9.6; it's your first war story as an author.

Tell Claude **"done with 9.5"**.

---
**Next:** Lesson 9.6 — Run the table: a full session with you in the DM's chair 🎓.
