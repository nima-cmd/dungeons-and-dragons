# Lesson 4.5 — Rule cards: the teaching layer

> **Milestone 4 · Lesson 5 of 5**

## 🎯 Goal
The first time a rule matters in play, a card pops up and teaches it — once, and never again.
This is the app's whole reason to exist: the tutorial *inside* the game.

## 🧠 New ideas: a Dictionary as a set, and a modal popup

**The tabletop side first.** A good DM never says "read chapter 7 before we start." They teach
the rule at the exact moment it first matters: *"You want to spot the trap? Okay — this is
called a check, here's how it works..."* — and never explains it again. Our whole design doc
promised this: rules appear as cards **when they matter**, never as a manual up front.

**The cards are data**, in `data/rule_cards.json` — and this file is a Dictionary keyed by id
*in the file itself* (no reshaping loop needed, unlike the campaign — the campaign was an Array
because scenes have a reading order; cards don't):

```json
{
    "the-check": {
        "title": "The Check",
        "body": "...",
        "full_rule": "..."
    }
}
```

`body` explains our rule; `full_rule` is where our 5e-lite simplifications point at the real
tabletop game ("at a real table, this also covers..."). **And here's the twist: you write the
first cards yourself**, from what you learned in M0 — no copying from this lesson. Explaining a
rule in your own words to a future player is the proof that you own it. That's not busywork;
that's the exam.

**"Show it once" needs a memory.** The engine must remember which cards it has already shown.
The natural shape is a *set* — a bag of ids, fast to ask "is this in there?" GDScript has no Set
type, so the idiom is a **Dictionary used as a set**: keys are the ids, values are just `true`.

```gdscript
var shown_cards: Dictionary = {}
shown_cards["the-check"] = true      # remember it
if shown_cards.has("the-check"): ... # been there
```

**"Popup" needs to block the game.** While a card is up, clicks must not leak through to the map
behind it. The simplest modal: a fullscreen **ColorRect** (black, ~60% alpha, so the table dims)
with **Mouse → Filter** set to **Stop** — a Control that swallows every click that lands on it —
and your card panel centered on top. One dim rectangle, instant modality.

## 👀 See it

The flow, end to end: the DM is about to run its first-ever check (4.4). Before showing the
tray, it calls `show_rule_card("the-check")`. Not in `shown_cards` → mark it, look up the card
data, emit `signal rule_card(card)`. The UI dims the table and shows the card; you read it and
click **Got it**; the card emits `dismissed`, the dim lifts, and the dice tray appears as
normal. Second check of the run? `shown_cards.has()` says been-there — the function returns
before anything happens. Scenes can trigger cards the same way with a `"rule_card": "..."`
field — two doors into the same function.

## ⌨️ Your turn

1. Write `data/rule_cards.json` with **three cards, in your own words** (aim body at 2–4
   sentences, `full_rule` at 1–2): `"the-check"` (d20 + modifier vs DC), `"advantage"` (roll
   twice, keep the better/worse — and *when* a DM grants it), `"reading-dc"` (what DC 10 / 15 /
   20 roughly mean). All M0 knowledge. Claude will review them like a rules editor when you're
   done.
2. Build `scenes/rule_card.tscn`: a full-rect Control; the dim ColorRect (Mouse Filter →
   **Stop**); a centered PanelContainer with a VBox holding title Label, body Label
   (autowrap on), a smaller `full_rule` footnote, and a **Got it** button.
3. Its script: `signal dismissed`, and `func show_card(card: Dictionary)` that fills the three
   labels and makes the whole thing visible. Got it → hide, emit `dismissed`.
4. In `dm.gd`: load the cards JSON in `_ready()`, add `var shown_cards: Dictionary = {}`,
   declare `signal rule_card(card: Dictionary)`, and write `func show_rule_card(id: String)` —
   already shown? return. Otherwise mark and emit.
5. Wire the two doors: in `enter_scene`, if the scene `has("rule_card")`, show it; and in your
   4.4 check flow, call `show_rule_card("the-check")` *before* revealing the dice tray.
6. Instance `rule_card.tscn` into `adventure.tscn` (hidden), connect `rule_card` → `show_card`.
7. The check flow must *wait* for the reading to finish — refresher, not new:
   `await` the `dismissed` signal before showing the tray (only when a card actually appeared).
8. Run it: first check → card, Got it → tray. Trigger a second check → no card. Restart the
   game → card again (`shown_cards` lives in memory; per-run is exactly right for now).

**Hints**
- If clicks still reach the map through the dim, the ColorRect isn't full-rect or its Mouse
  Filter isn't Stop. If you can't click **Got it** either, the ColorRect is *on top of* the
  panel — order in the tree is paint order; dim first, panel after.
- `await some_node.dismissed` pauses that function mid-flow without freezing the game — same
  `await` you used for the timer in 4.1, aimed at a signal instead.
- **Your call — one small self-directed design decision:** the card's look. It's the app's
  teaching voice — parchment-ish colors? A `[b]`-styled title? Your grimoire has a whole
  aesthetic to echo.
- Add a `"rule_card"` field to one test scene too, so you've proven both doors.

## ✅ Done when

The first check of a run shows your hand-written "The Check" card, **Got it** resumes play and
the tray appears, a second check shows nothing, and a scene-triggered card works too.

Tell Claude **"done with 4.5"**. That's Milestone 4 — the computer runs the table now:
it narrates, offers choices, calls for rolls, branches the story, and teaches the rules as it
goes. What it can't do yet is run a *fight*. Next milestone fixes that, by the book.

---
**Next:** Lesson 5.1 — Initiative: everyone rolls, an order forms.
