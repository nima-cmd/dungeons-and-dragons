# Lesson 9.6 — Run the table: a full session with you in the DM's chair 🎓

> **Milestone 9 · Lesson 6 of 6**

## 🎯 Goal
Wire DM Mode into the main menu for real — then the second graduation: run your 9.5 campaign
start to finish as the Dungeon Master, live at the DM screen, for a party played entirely by
the computer. Claude spectates.

## 🧠 New idea: `pathlib` — paths as objects (plus one honest rules talk)

The menu needs to offer *every* campaign in `data/campaign/` — including files that don't
exist yet, because you'll write more. Meet **`pathlib`**, the modern way Python handles paths:
instead of gluing strings together, a `Path` is an object that knows path tricks:

```python
from pathlib import Path

for path in Path("data/campaign").glob("*.json"):
    print(path.stem)        # "my_campaign" — filename without folder or extension
```

`.glob("*.json")` yields every match of the pattern (the terminal's `*` wildcard, in Python);
`.stem` is the clean display name; `path` itself opens like any filename. Three lines and the
menu discovers content forever — drop a file in the folder, it's on the menu. Gently does it:
that's all the pathlib you need today, and string paths elsewhere in the codebase are fine —
new code can prefer `Path` without a crusade.

**And the honest rules talk: fudging.** A DM screen lets you adjust reality mid-session —
soften an encounter that's going badly, spring one when the pace sags. Tabletop DMs have
argued about the stronger form of this (quietly ignoring a die roll — "fudging") for fifty
years, and there are two honest camps: **let the dice fall** (players' choices only matter if
consequences are real; fudge once and every future victory is suspect) and **the story comes
first** (a random TPK from two lucky crits teaches nothing; the DM's job is the best possible
game, and the screen exists to be used). Real tables live at every point between. This
deserves a **rule card** — write it presenting *both* camps fairly, no verdict — and then
you'll pick your own table's line tonight, live, the way every DM does.

## 👀 See it

The graduation shape, side by side with the first one:

| | 7.4 — first graduation 🎉 | 9.6 — second graduation 🎓 |
|---|---|---|
| Your chair | Player | **Dungeon Master** |
| The campaign | The tutorial's | **Yours (9.5)** |
| The party | You + ally AI | **Four CPU players (9.3)** |
| The DM | The scripted engine | **You, at the screen (9.4)** |
| Guests | — | Work-Hub crew welcome (9.2) |

Same engine underneath all four columns. That's the architecture holding.

## ⌨️ Your turn

**Glue first (the last wiring of the game):**

1. In the main menu, bring the **DM Mode button to life** — remove the disabled state (and
   the 9.4 freeplay hack it was hiding).
2. DM Mode's entry flow: a **campaign picker** listing `data/campaign/*.json` via pathlib
   (`.stem` as the label), and a **party picker** — the canonical four plus 9.2's guest
   heroes, choose any four seats. Both are cyclers/Buttons you already know how to build.
3. Launching drops you in with the DM screen active and *every* hero CPU-controlled — Mode 3's
   definition. Quick smoke: menu → pick campaign → pick party → the first scene narrates and
   the party starts deciding.

**Then the graduation — run the table:**

4. Pick your 9.5 campaign, seat your party (a guest hero in seat four is in the spirit of the
   thing), and run it **start to finish** as DM. House rule for the diploma — use the screen
   live at least three times, one of each:
   - one **ad-lib** (narration no file contains — react to something the CPU party did);
   - one **called check** (hero, ability, DC — your ruling, your ladder from 9.1);
   - one **on-the-fly adjustment** — spring an encounter or soften one (fewer monsters, a
     lower DC, an early reinforcement). Whichever side of the fudging line you land on,
     land there *on purpose*, with the rule card's two camps in mind.
5. Claude spectates — narrate the interesting moments in chat as they happen ("Frieren just
   picked the curious branch straight into the crypt — springing the guardian early").

**Hints**
- The party surprising you is 9.5's design working, not failing. Reach for 9.1: yes-and,
  fail forward, describe outcomes. The screen is your voice; the craft is still the craft.
- Pause is your friend — real DMs take a breath behind a cardboard screen; yours has a button.
- If the climax lands too easy or too deadly, adjust live *and* note the numbers to retune in
  the JSON after. Session notes are a real DM habit — the campaign file is better next run
  because this run happened.

## ✅ Done when

Your campaign ran start to finish with you as DM: all three live interventions happened, the
party reached an ending (triumphant, bloody, or gloriously sideways — all count) — and then
the debrief with Claude, against 9.1's craft list: Were your rulings fast and fair? Did you
call checks only when failure was interesting? Did every hero get a moment, or did the
spotlight stick? What would you run differently?

Then sit with this for a second: you can now **play** D&D, you can **build** a game from
nothing — loop, renderer, dice, DM and all — and you can **run a table** for real friends,
because you just ran one. One thing remains: right now your game needs a terminal and a venv
incantation to start. Time to make it an app someone can double-click.

Tell Claude **"done with 9.6"**.

---
**Next:** Lesson 10.1 — One file to run: PyInstaller and the art of bundling data.
