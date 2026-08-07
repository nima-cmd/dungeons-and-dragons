# Lesson 3.3 — The character sheet panel: a hero rendered on screen

> **Milestone 3 · Lesson 3 of 4**

## 🎯 Goal
Create `src/character_sheet.py` with `draw_sheet(surface, hero, rect)` — one function that
paints a whole character sheet (name, abilities, HP bar, AC, speed, portrait slot) from a
`Hero`, into any rectangle you hand it.

## 🧠 New idea: layout by arithmetic — and UI as a projection of data

In Godot you'd drop labels into a VBoxContainer and let the engine arrange them. We have no
engine — so **layout is arithmetic**: every position is a number *you* compute as an offset
from the panel's rect. Name at `rect.y + 12`; each ability line at
`start_y + i * line_height`; the right-hand column at `rect.x` plus half the width. That's the
whole lesson: containers are just someone else's offset math, and today you're the someone.

Two applications of it:

- **Two columns of abilities.** STR/DEX/CON down the left, INT/WIS/CHA down the right — same
  `i * line_height` for the rows, different starting x. Loop over
  `["STR", "DEX", "CON"]`, don't write six copies.
- **The HP bar is width math.** Two rects: a dark full-width back, then a filled front whose
  width is the *fraction* — `int(bar_width * hero.hp / hero.max_hp)`. That one multiplication
  IS the progress bar; there is nothing else to it.

And the principle worth saying out loud: **UI is a projection of data.** `draw_sheet` takes a
`Hero` and repaints *everything* from it, every frame. It holds no state of its own — so when
combat in M6 changes `hero.hp`, the bar shrinks with **zero** extra UI code. One direction of
flow: data → pixels.

## 👀 See it

The panel you're building, as a sketch (portrait square top-right):

```
┌──────────────────────────────┐
│ Stark              ┌───────┐ │
│ Fighter            │ (art) │ │
│                    └───────┘ │
│ STR 16 +3      INT  8 -1     │
│ DEX 12 +1      WIS 10 +0     │
│ CON 15 +2      CHA 11 +0     │
│ HP ▓▓▓▓▓▓▓▓▓▓▓▓░░░  13/13    │
│ AC 15          Speed 6       │
└──────────────────────────────┘
```

## ⌨️ Your turn

1. Create `src/character_sheet.py`. It'll lean on your own toolbox: `draw_text` from `src.ui`,
   `Hero` + `modifier` + `load_party` from `src.hero`.
2. Write `draw_sheet(surface, hero, rect)`:
   - name (big font) and `character_class` (small) at the top left;
   - the **portrait slot**: reserve a square (say 96×96) at the top right. If
     `hero.portrait` is set, `pygame.image.load` it and blit it there; otherwise draw an empty
     frame with `pygame.draw.rect(..., width=2)`. Your hand-drawn likenesses will live here —
     see DESIGN.md's "Character likenesses & art" section for the standing rule;
   - the six abilities in two columns — score and modifier both, via your `modifier()`;
   - the HP bar (two rects + the fraction) with `13/13`-style text beside it;
   - AC and speed on one last line.
3. Give it a standalone preview: a `run()` with its own small loop (the 0.5 skeleton: events,
   fill, `draw_sheet`, flip) drawing one hero from `load_party()` in a panel rect, and a
   dunder-main that calls it. Run:
   ```bash
   python3 -m src.character_sheet
   ```
4. Now the proof it's data-driven: change **which** hero `run()` passes in — index 0 → 2 —
   and rerun. Fern's whole sheet, and only that one argument changed. Then try editing
   `hp` in a JSON file and watch the bar obey the config.

**Hints**
- Signed modifiers read like D&D if you format them with `f"{mod:+d}"` — that `+` flag prints
  `+3` *and* `-1` correctly for free.
- Work in offsets from `rect.x`/`rect.y` everywhere — resist absolute screen coordinates. The
  reward comes in M6, when this same function draws four small sheets in a party panel.
- `hero.hp / hero.max_hp` is float division on purpose (the fraction), then `int(...)` once
  for the pixel width. Full HP must give exactly the full bar width.
- Loading the portrait inside a draw function re-reads the file every frame — fine for today's
  preview; 3.4 fixes it properly for all images.

## ✅ Done when

`python3 -m src.character_sheet` shows a sheet matching the sketch — correct modifiers, a full
HP bar, an empty portrait frame — and swapping the hero in `run()` swaps the entire panel
without touching `draw_sheet`.

Tell Claude **"done with 3.3"**.

---
**Next:** Lesson 3.4 — Tokens: hand-drawn top-down art, loaded and blitted.
