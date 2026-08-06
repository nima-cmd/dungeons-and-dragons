# Lesson 2.2 — The party of four: Stark, Frieren, Fern, Sein as `.tres` files

> **Milestone 2 · Lesson 2 of 4**

## 🎯 Goal
Turn the `Hero` type into four actual heroes — one saved `.tres` file each in `data/party/` —
then load one in code to prove data and code meet.

## 🧠 New idea: resource *files* — filling a sheet in the Inspector

Lesson 2.1 made a blank character-sheet *template*. Now you fill in four sheets — without writing
a line of GDScript. Because `class_name Hero` registered your type, Godot's editor can create
Hero resources directly:

- **FileSystem dock → right-click a folder → Create New → Resource… → pick `Hero`** — a fresh,
  empty Hero opens in the Inspector, every `@export` var as an editable field.
- Fill in the fields, save, and you get a **`.tres`** file — a *text* resource file. It's data,
  not code: you could open it in any text editor and read the stats right there.

Loading one back in code is one call:

```gdscript
var stark: Hero = load("res://data/party/stark.tres")
print(stark.hero_name)
```

`load()` reads the file and hands you a real `Hero` object — every field filled with what you
typed in the Inspector, every function (like `modifier()`) ready to call. Change the `.tres`,
and every script that loads it sees the new numbers. Data files are the game's dials.

Here are the four sheets — level 1, and a *starting point*: final balancing happens with Claude
at the table once combat exists (M5/M6).

| Hero | Class | STR | DEX | CON | INT | WIS | CHA | HP | AC | Speed |
|---|---|---|---|---|---|---|---|---|---|---|
| Stark | Fighter | 16 | 12 | 15 | 8 | 10 | 11 | 13 | 15 | 6 |
| Frieren | Wizard | 8 | 12 | 12 | 17 | 14 | 10 | 8 | 12 | 6 |
| Fern | Wizard (apprentice) | 8 | 14 | 10 | 15 | 12 | 10 | 7 | 12 | 6 |
| Sein | Cleric | 12 | 10 | 14 | 10 | 16 | 12 | 10 | 14 | 6 |

Read a sheet like a DM would: Stark is all STR and HP (front line), Frieren's 17 INT powers her
spells, Fern trades power for DEX (she acts fast — that matters at initiative time, M5), and Sein's
16 WIS fuels healing. Speed is in map squares.

## 👀 See it

After you save your first hero, click the `.tres` file in the FileSystem dock and look at the
Inspector: that's a character sheet rendered by the editor. Then open the same file with a text
editor (or `cat` it in the terminal) — same stats, plain text. Nothing hidden.

## ⌨️ Your turn

1. In the FileSystem dock, create the folder `data/party/` (folders inside folders: make `data`
   first if it doesn't exist).
2. Create New → Resource… → `Hero`. Fill in Stark's row from the table. Save as
   `data/party/stark.tres`.
3. Repeat for `frieren.tres`, `fern.tres`, `sein.tres` — lowercase filenames, exact stats.
4. In the dice tray script's `_ready()`, replace 2.1's test prints with a temporary loop: load
   all four `.tres` files and, for each hero, print their name, HP, AC, and one derived modifier
   (say, `modifier(strength)`).
5. Run headless and check every line against the table by hand.

**Hints**
- `hp` and `max_hp` both get the HP value — a fresh hero is unhurt. (In play, `hp` drops and
  `max_hp` doesn't; that gap is what healing heals.)
- Leave `skills` empty and `is_player_controlled` **off** — the player picks their hero at the
  start of a campaign, so no sheet hard-codes it.
- For the loop: an array of the four paths, then `for path in ...` with `load(path)` inside beats
  four copy-pasted blocks.
- A printed modifier lets you verify against the table: Stark STR 16 → `3`, Frieren STR 8 → `-1`.
  If a number's off, check the `.tres` in the Inspector before suspecting the code.

## ✅ Done when

The headless run prints four heroes — name, HP, AC, and a STR modifier each — and every value
matches the table (including Frieren's `-1`). Data you clicked into the Inspector just flowed
through code you wrote.

Tell Claude **"done with 2.2"**.

---
**Next:** Lesson 2.3 — The character sheet panel — a hero rendered as UI.
