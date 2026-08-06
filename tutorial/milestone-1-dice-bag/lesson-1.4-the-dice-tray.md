# Lesson 1.4 — The dice tray: a button, a roll, a result on screen

> **Milestone 1 · Lesson 4 of 4**

## 🎯 Goal
The project's first visible thing: a small dice tray scene — click a button, `Dice` rolls a d20,
the result appears on screen.

## 🧠 New idea: your Control-node skills, now calling an autoload

Nothing brand-new under the hood — this lesson is the payoff. You built Control-node UI in the
Frieren project (3D world, UI on top); the same nodes work identically here. What's new is the
wiring: a UI script calling your **autoload** directly. No node paths to a dice manager, no
signals to plumb — the button handler just says `Dice.roll(20)`, because `Dice` is reachable
from *everywhere*. This is the singleton earning its keep.

The scene, smallest-that-works:

```
PanelContainer            ← the tray itself (containers auto-arrange their children)
└── VBoxContainer         ← stacks children vertically
    ├── Button            ← text: "Roll d20"
    └── Label             ← the result lands here
```

Two small refreshers:

- **Connecting a signal in the editor:** select the Button → **Node** dock (beside Inspector) →
  double-click **`pressed()`** → pick the node holding your script → Connect. Godot generates an
  empty `_on_button_pressed()` for you; the connection is stored in the scene.
- **A Label wants a String:** `roll(20)` returns an int, so it's `label.text = str(result)` —
  or `"You rolled %d!" % result` for some table flavor.

One design note: we're building this as its **own scene**, not inside the main menu. In M4 the
adventure screen will *embed* this scene to ask for checks — a scene designed standalone can be
dropped in anywhere. Build small, reuse everywhere: the same instancing idea your Frieren scenes
used.

## 👀 See it

Picture the moment before you build it: a parchment-colored panel, a button that says
**Roll d20**, and an empty label. Click — **17**. Click — **3**. Click — **20**!

This is the first pixel of the cozy table from `DESIGN.md`, and every number in it comes from
the singleton you built in 1.1.

## ⌨️ Your turn

1. New scene: **Scene → New Scene**, make the root a **PanelContainer**, rename it `DiceTray`,
   and save as `scenes/dice_tray.tscn`.
2. Build the tree from 🧠: a VBoxContainer child, then the Button and Label inside it. Set the
   Button's Text in the Inspector; leave the Label's text empty (or `—`) for now.
3. Attach a script to the `DiceTray` root — save it as `scripts/dice_tray.gd`.
4. Grab the Label in the script with `@onready` (you used this in the Frieren project — node
   paths are case-sensitive, remember).
5. Connect the Button's `pressed()` signal in the editor, per 🧠.
6. In the generated handler: one call to `Dice.roll(20)`, then put the result into the Label's
   `text`.
7. This one is genuinely visual — no headless run. With `dice_tray.tscn` open, press **F6**
   (run *current* scene, not the whole project). Click the button a bunch. Numbers should
   change... most clicks.
8. **Your call — one small self-directed design decision:** make a natural 20 feel special.
   A color flash? An exclamation mark? Bigger font for a beat? (Labels have
   `label.add_theme_color_override("font_color", Color.GOLD)` — ask Claude to walk through
   theme overrides if you go that way.) Or keep it plain for now and note it for the polish
   pass — dealer's choice.

**Hints**
- Tray floating at the top-left, tiny? Containers shrink to fit their contents — normal for now.
  It gets sized and placed properly when it's embedded into the adventure screen in M4.
- Clicked and nothing happens? Check the Node dock — a green connection icon should sit beside
  `pressed()`. The classic miss is creating the handler function by hand but never actually
  connecting the signal.
- `Identifier "Dice" not declared` → the autoload registration from 1.1 is missing or misspelled
  (Project Settings → Globals → Autoload; it's `Dice`, capital D).
- Later, when the tray shows notation rolls (`2d6+3`), players will want to see the *individual*
  dice too — your `roll_notation` Dictionary already carries them in `"rolls"`. Nothing to do
  today; just notice that past-you already packed for this trip.

## ✅ Done when

F6 on `dice_tray.tscn` shows the tray, and every click of **Roll d20** puts a number from 1 to
20 in the label. That's the whole Milestone 1 loop: dice bag built, dice bag on screen. 🎲

Tell Claude **"done with 1.4"**.

---
**Next:** Lesson 2.1 — A hero as data: your first custom Resource.
