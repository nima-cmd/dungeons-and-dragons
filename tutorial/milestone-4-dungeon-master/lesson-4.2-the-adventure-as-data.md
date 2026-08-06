# Lesson 4.2 — The adventure as data: scenes in a campaign JSON file

> **Milestone 4 · Lesson 2 of 5**

## 🎯 Goal
Create the DM engine: a campaign file made of scenes, and a `dm.gd` script that walks them —
narrating each one through the voice you built in 4.1. This is the biggest idea in the project;
we'll take it slow.

## 🧠 New idea: a state machine driven by data

**The tabletop side first.** A published D&D adventure is a book of numbered scenes: *"1. The
village gate — read this aloud, then go to 4 or 7."* The human DM's real job at the table is
small and precise: keep a finger on the current page, run what it says, move to the next one.
The *adventure* lives in the book; the DM is the machinery that walks it.

That machinery has a name in programming: a **state machine**. Three parts:

- **states** — the scenes an adventure can be in,
- **the current state** — which scene we're in *right now* (one variable!),
- **transitions** — each scene names what comes `next`.

The engine you write today knows nothing about any particular story. It just does: *look up the
current scene → do what it says → move to `next`.* All the adventure itself lives in a **data
file**:

```json
[
    { "id": "intro",    "narration": "Rain hammers the ruin's gate...", "next": "corridor" },
    { "id": "corridor", "narration": "A torch-lit corridor stretches ahead.", "next": "end" },
    { "id": "end",      "narration": "That's all the DM knows... for now." }
]
```

**Why data, not code?** Because this file *is* the adventure module. Milestone 6 will write the
real three-act campaign — no engine changes, just a richer file. And Milestone 7's generator will
**write files of this exact shape** from random tables. One engine, endless adventures. Decisions
that live in data are decisions you can generate.

**One reshape on load.** The file is an Array (it reads top-to-bottom like a script), but the
engine's most common question is "give me the scene called `corridor`" — a Dictionary keyed by
id answers that instantly, no searching. So load the Array, then reshape it with a plain loop:

```gdscript
for scene in scene_list:
    scenes[scene["id"]] = scene
```

You've reshaped data like this in Python; same move, new language.

**How the DM speaks.** Here's the part to savor: `dm.gd` will *not* reach for the narration log.
It declares `signal narrate(text)` and emits it. Whoever is listening — your log, a debug print,
nothing at all — that's the listener's business. Exactly like a DM at a real table: they speak
*to the table*, not to one player's ear. This decoupling is why the same engine will later drive
rule cards, dice trays, and combat without `dm.gd` knowing any of those exist.

## 👀 See it

Trace the engine by hand with the JSON above. `_ready()` loads the file, reshapes 3 scenes into
a Dictionary, calls `enter_scene("intro")`. That looks up `scenes["intro"]`, remembers it as
current, and emits `narrate` with the rain line — your 4.1 log types it out. You click
**Continue**: the handler reads the current scene's `"next"` (`"corridor"`) and calls
`enter_scene` again. Same three steps, forever. The `end` scene has no `"next"` — the engine
checks before following.

## ⌨️ Your turn

1. Create `data/campaign/tutorial_campaign.json`: an Array of **3 scenes**, each with `id`,
   `narration`, `next` — last one without `next`. Placeholder story is fine (M6 writes the real
   one); make the three narrations obviously different so you can watch transitions.
2. In `scenes/adventure.tscn`, add a plain **Node** named `DM` with a new script
   `scripts/dm.gd`.
3. In `dm.gd`: declare `signal narrate(text: String)`, a `var scenes: Dictionary = {}`, and a
   variable for the current scene. In `_ready()`, load and parse the JSON (same
   `FileAccess.open()` + `get_as_text()` + `JSON.parse_string()` you used in 3.4), reshape the
   Array into `scenes`, then `enter_scene("intro")`.
4. Write `func enter_scene(id: String) -> void:` — look up the scene, store it as current, emit
   `narrate` with its narration. Add a temporary `print("→ scene: ", id)` at the top.
5. Connect the signal: the DM's `narrate` → the NarrationLog's `say`. Do it in the editor's
   Node dock (or from the adventure root's script) — **not** inside `dm.gd`. The DM must stay
   ignorant of the log.
6. Add a **Continue** button to the UI; its handler asks the DM to advance: if the current scene
   `has("next")`, `enter_scene` it.
7. Verify headless first:
   ```bash
   flatpak run org.godotengine.Godot --headless --path . --quit-after 5 scenes/adventure.tscn
   ```
   You should see `→ scene: intro` (buttons can't be clicked headless — that's fine, this proves
   load/parse/lookup). Then run visually: click Continue twice and watch all three scenes type.

**Hints**
- `JSON.parse_string()` returns `null` when the file is malformed — check for it and print
  something loud. The classic killer is a trailing comma after the last scene (you met this in
  tablet-tool; JSON never forgives it).
- The file path is `"res://data/campaign/tutorial_campaign.json"`.
- Emitting is `narrate.emit(scene["narration"])` in Godot 4.
- Clicking Continue on the last scene: your `has("next")` check makes it a quiet no-op. Good
  enough for today — 4.3 replaces this button anyway.

## ✅ Done when

Headless run prints `→ scene: intro`; a visual run types the first scene's narration, and two
Continue clicks walk you through all three scenes in order.

Tell Claude **"done with 4.2"**.

---
**Next:** Lesson 4.3 — Choices: the DM offers options, the player picks.
