# Lesson 8.4 — The DM screen: your live controls — narrate, call checks, spring encounters

> **Milestone 8 · Lesson 4 of 6**

## 🎯 Goal
Build Mode 3's cockpit: a DM-only side panel where you type narration straight into the log,
call for checks against a DC you choose, spring encounters onto the map cell by cell, and pause
the table while you think.

## 🧠 New ideas: the human as the data source — plus three small UI tools

**The tabletop side first.** At a real table, the DM sits behind a **DM screen** — that folding
cardboard wall with the rules tables printed on the inside. It isn't decoration; it's the DM's
*cockpit*: everything needed to run the table, one glance away, plus a private space to make
rulings in. Ours is a panel instead of cardboard, and its design principle is the best idea in
this milestone:

**The DM screen issues exactly the same signals and calls the campaign data would.** When you
type an ad-lib, the log receives a `narrate` it can't tell from `dm.gd`'s. When you call for a
check, the check flow receives a Dictionary in 4.4's exact shape. Nothing downstream changes —
not the log, not the dice, not combat. You saw this in 7.4: the engine didn't know a generator
had written its data instead of you. Today the "data source" is a human, improvising, live —
and the engine *still* can't tell. That's what building on clean interfaces buys: seven
milestones later, "add a human DM" is a panel, not a rewrite.

**Three small Control nodes you haven't needed yet:**

- **LineEdit's `text_submitted` signal** — fires when Enter is pressed, carrying the text. An
  ad-lib box is a LineEdit, this signal, and a `clear()`.
- **OptionButton** — a dropdown. Fill it from code (`add_item("WIS")`), read the answer with
  `get_item_text(picker.selected)`. You fill it from *data* — heroes, abilities, monster names —
  the same build-UI-from-data move as 4.3's choice buttons.
- **SpinBox** — a number with arrows. `min_value`, `max_value`, `value`. Born to hold a DC.

## 👀 See it

The panel, sketched — one VBoxContainer, four zones, function over beauty:

```
┌─ DM SCREEN ─────────────────┐
│ [ narrate... ⏎ ]            │  ad-lib → the log, verbatim
│ ─────────────────────────── │
│ Hero [Fern ▾] Abl [WIS ▾]   │
│ DC [12 ⇅]  ( Call for it )  │  → 4.4's check flow, your DC
│ ─────────────────────────── │
│ [Goblin ▾] × [2 ⇅] (Spring) │  → click cells, combat starts
│ ─────────────────────────── │
│ ⏸ Pause the table    [off]  │  CPU players hold
└─────────────────────────────┘
```

Trace the check row: you pick Fern, WIS, DC 12, press the button. The handler builds
`{"ability": "WIS", "dc": 12}` and feeds it into the same flow `check_requested` feeds. Fern is
CPU, so 8.3 rolls for her after its beat, math narrated. You never touched `dm.gd`.

## ⌨️ Your turn

1. **A door to test behind:** add a **DM Mode** button to the main menu, leading to
   `adventure.tscn` in *freeplay* — no campaign loaded, your painted map (or a generated one),
   the party placed. The menu must tell the adventure which mode it's in: a one-variable autoload
   is the honest tool (autoloads survive scene changes — 6.4 taught you that the hard way).
   Campaign-picking and party-picking arrive in 8.6; today hard-coding freeplay is fine.
2. Build `scenes/dm_screen.tscn` (`scripts/dm_screen.gd`) — a PanelContainer/VBoxContainer laid
   out like 👀. Instance it into `adventure.tscn`; `visible` only in DM mode.
3. **Ad-lib box:** LineEdit; on `text_submitted`, send the text down the same path `dm.gd`'s
   `narrate` takes (cleanest: `dm_screen.gd` declares its own `narrate` signal and the adventure
   connects it to the log right beside the DM's), then `clear()`.
4. **Call for a check:** two OptionButtons (heroes — fill from the party at runtime; abilities —
   the six) and a DC SpinBox (1–30, default 12). The button builds the 4.4-shaped Dictionary and
   fires the existing flow for the chosen hero: CPU heroes auto-roll (8.3), a human-controlled
   hero gets the tray, as ever.
5. **Spring an encounter:** an OptionButton filled from `monsters.json` keys, a count SpinBox,
   a Spring button that arms placement — the next *count* clicks each convert to a map cell
   (5.3's mouse → `to_local` → `local_to_map` move) and place a monster there; then combat
   starts through the same entry point your campaign encounters use.
6. **Pause the table:** a CheckButton. While on, 8.3's brains hold — CPU choices and auto-rolls
   wait (gate them on the toggle before their timers fire). Real DMs pause tables constantly:
   to think, to rule, to let a moment land. Yours can too.
7. Verify, from a cold start: menu → DM Mode → ad-lib a line of scene-setting (watch it type) →
   call a WIS check on a CPU hero at DC 12 (auto-rolled, full math) → spring two goblins onto
   cells you click → let the CPU party fight it out (5.5/5.6 don't care who started the fight —
   savor that) → pause mid-round and confirm the table genuinely waits.

**Hints**
- The check flow's resolve step ends by entering an `on_success`/`on_fail` scene — but a
  DM-called check has no branches, and freeplay has no scenes at all. Make branches optional
  (`check.get("on_success", "")`, skip the transition when empty): result narrated, table handed
  back. One `get` with a default, and the same flow serves files and humans.
- Filling the hero OptionButton: store the matching hero (or its index) with each item —
  `add_item` + a parallel Array is fine, or `set_item_metadata`. You need the *Hero* back, not
  just its name.
- Armed placement wants a tiny bit of state: `monsters_to_place` counting down clicks. Compare
  your 5.3 attack-targeting — same shape, different payload. Occupied cell clicked? Refuse
  politely in the log, stay armed.
- Pausing: don't try to freeze the engine — just make the brains *check the toggle* before
  acting, and re-check when it flips off (a signal from the CheckButton beats polling).

## ✅ Done when

From a bare freeplay map you've narrated in your own typed words, called one check with a DC you
chose, sprung and resolved one fight the campaign file never heard of, and paused the table
mid-thought. Every downstream system behaved identically to Mode 1 — the engine cannot tell you
from a file, and that was the whole point.

Tell Claude **"done with 8.4"**.

---
**Next:** Lesson 8.5 — Write your own campaign: a fresh adventure, entirely yours.
