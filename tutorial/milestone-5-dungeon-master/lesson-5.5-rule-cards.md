# Lesson 5.5 — Rule cards: the teaching layer that pops up when a new rule appears

> **Milestone 5 · Lesson 5 of 5**

## 🎯 Goal
The first time a rule matters, a card pops up and explains it — once, and never again. This
is the app's tutorial heart: with it, your game doesn't just *run* the table, it *teaches*
the table.

## 🧠 New idea: the modal — an overlay that owns the screen

But before any code — **you have a writing job.** The cards live in `data/rule_cards.json`:
each rule id maps to a `title`, a `body` (the friendly explanation), and a `full_rule` — the
field where our 5e-lite confesses and points at the real tabletop game ("At a real table,
Perception also adds a proficiency bonus…"). **You write the first three cards yourself** —
`"the-check"`, `"advantage"`, and `"reading-a-dc"` — from what you learned back in Milestone
0, in your own words. No looking the phrasing up. This is the spotlight moment of the
milestone: five milestones ago you'd played D&D once; today you're writing the cards that
will teach the next person. Being able to write a rule card *is* the proof you own the rule.
(Claude will review your wording like the 0.x lessons — rules-accurate, not rules-lawyered.)

Now the code idea. A rule card must interrupt: the game waits while you read. That UI shape
is called a **modal** — an overlay that owns the screen. It's three parts:

1. **The dim** — a full-screen translucent darkening, so the game is visibly "on hold"
   behind the card. A plain `Surface` ignores alpha in `fill`; you need the flag:
   ```python
   dim = pygame.Surface(screen.get_size(), pygame.SRCALPHA)
   dim.fill((0, 0, 0, 160))          # the 160 is the translucency
   ```
   (Same alpha family as your fog — the trick generalizes.)
2. **The panel** — a centered rect with the card's title, body, and one **"Got it"** Button.
3. **The lock** — while the card is open, it swallows **all** input. Engines hide this
   inside "popup"/"dialog" nodes; honestly, it's an **early return**: at the very top of
   your event handling, if a card is open, offer events only to the card and stop. Nothing
   behind it may react — not buttons, not movement keys. That early return is the entire
   secret of every dialog box you've ever clicked.

Last piece: *once, never again*. The DM tracks which cards have fired in a **set** — new
syntax, built for exactly this job:

```python
seen = set()
seen.add("the-check")
"the-check" in seen        # True — and add()ing it again changes nothing
```

## 👀 See it

The wiring, end to end: a scene may carry `"rule_card": "reading-a-dc"`. On entry, the DM
checks its `shown_cards` set — new id? Fire a callback with the card's data and remember the
id. Which callback? A second constructor parameter, `on_rule_card`, *exactly* the `on_narrate`
pattern from 5.2 — the DM still owns no UI, and your decoupling investment pays off five
lessons later. `adventure.py` receives the card and opens the modal. And one wiring is
automatic: the check flow from 5.4 fires `"the-check"` on entering any check scene — so the
card teaching checks always appears before your first-ever roll, whether or not the campaign
author remembered to ask for it.

## ⌨️ Your turn

1. Write `data/rule_cards.json` — the three cards, your own words. Keep bodies to two or
   three short lines: a rule card is a haiku, not an essay. Put the "here's the full 5e
   version" material in `full_rule`.
2. In `src/dm.py`: load the cards file, add `shown_cards = set()` and the `on_rule_card`
   callback parameter, and a method like `maybe_show_card(card_id)` that fires the callback
   only for ids not yet in the set (and adds them).
3. Call it from scene entry when the scene has a `"rule_card"`, and from the 5.4 check flow
   with `"the-check"`.
4. In `src/adventure.py`: hold the currently-open card (or `None`), draw the dim + panel +
   Got it button when one is open, and add the early return at the top of event handling.
   "Got it" closes the card; play resumes.
5. Give one campaign scene a `"rule_card"`, then test the loop below.
6. **Your call:** lesson 1.3 promised a card about nat 20s *not* auto-succeeding on ability
   checks — write `"nat-20-checks"` as a fourth card now and hang it where you like, or
   leave a TODO for M7. (Also your call: does the game world pause *visually* — typewriter
   frozen mid-line — while a card is up? Freezing it is more "the table stopped to teach.")

**Hints**
- Card shows twice? `shown_cards` must live on the DM — one set per game — not somewhere
  that gets rebuilt on scene entry.
- Hero still walks around while you read? Your early return isn't early enough — it has to
  beat the movement keys, not just the buttons.
- Dim not dim? You made `pygame.Surface(size)` without `pygame.SRCALPHA` — the alpha in your
  fill color is being ignored.
- If your `draw_text` draws single lines only, hand-wrap the body (a list of short strings
  in the JSON is a perfectly honest format for "lines of a card").

## ✅ Done when

Entering the check scene pops "the-check" card over a dimmed, frozen table; **Got it**
resumes play; the same card never appears again that run — and all three cards are written
in your own words and reviewed with Claude. The computer now runs the table *and* teaches
it: Milestone 5 complete.

Tell Claude **"done with 5.5"**.

---
**Next:** Lesson 6.1 — Initiative: everyone rolls, an order forms.
