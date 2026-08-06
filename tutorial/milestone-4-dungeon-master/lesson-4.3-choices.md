# Lesson 4.3 — Choices: the DM offers options, the player picks

> **Milestone 4 · Lesson 3 of 5**

## 🎯 Goal
Scenes can now offer real choices — *"Force the door, or search for another way?"* — as buttons
that appear when the scene needs them, and each choice leads somewhere different.

## 🧠 New idea: creating UI nodes from code

**The tabletop side first.** The DM's favorite sentence ends with a question: *"What do you do?"*
Sometimes it's open, but adventure modules often spell out the obvious options — and each option
points at a different numbered scene. In our data that's one new (optional) field:

```json
{
    "id": "locked_door",
    "narration": "The iron door is locked. The hinges look rusted through.",
    "choices": [
        { "text": "Force the door",      "next": "door_forced" },
        { "text": "Search for another way", "next": "hidden_passage" }
    ]
}
```

When a scene has `choices`, there's no Continue button — the *choices* are how you leave.

**Now the code side.** Every button you've ever made, you placed in the editor. But these buttons
are different for every scene — you can't lay them out by hand. So you **create nodes from
code**, one per choice:

```gdscript
var button := Button.new()
button.text = choice["text"]
choices_box.add_child(button)
button.pressed.connect(_on_choice_pressed.bind(choice))
```

That last line has new syntax: **`bind()`**. The `pressed` signal carries *no* arguments — every
button says only "I was pressed!" — so how does the handler know *which* choice? `bind(choice)`
staples an extra argument onto the connection: when this button fires, call
`_on_choice_pressed(choice)`. Each button carries its own choice like a name tag.

**And the cleanup.** Before building new buttons, the old ones must go — and here lives a classic
gotcha: deleting things from a container *while looping over it* skips elements. The safe move:

```gdscript
for child in choices_box.get_children():   # get_children() hands you a snapshot
    child.queue_free()
```

`queue_free()` marks the node for deletion at the end of the frame — safe to call mid-loop as
long as you loop over that snapshot.

## 👀 See it

Play it in your head: `enter_scene("locked_door")` narrates, sees `choices`, and emits a new
signal — `offer_choices` — carrying the Array. The UI side clears the choices box, builds two
buttons, binds each to its choice. You click **Force the door** → the handler clears the buttons
and asks the DM to `enter_scene(choice["next"])` → new narration types out. The DM still knows
nothing about buttons; it announced the options to the table and someone acted.

## ⌨️ Your turn

1. In `data/campaign/tutorial_campaign.json`, give your middle scene a `choices` Array with two
   entries pointing at **two different scenes** (add a fourth scene so each choice has its own
   destination, with clearly different narration).
2. In `dm.gd`, declare `signal offer_choices(choices: Array)`. In `enter_scene`, after
   narrating: if the scene `has("choices")`, emit it.
3. In `scenes/adventure.tscn`, add an **HBoxContainer** named `ChoicesBox` near the narration
   panel — empty in the editor; code fills it.
4. On the UI side (where you connected `narrate` in 4.2), connect `offer_choices` to a function
   that: clears `ChoicesBox` (snapshot loop), then for each choice makes a Button, sets its
   text, adds it, and connects `pressed` with `bind(choice)`.
5. The pressed-handler: clear the buttons, then send the player's decision back to the DM —
   `enter_scene(choice["next"])`.
6. Show the Continue button only when a scene has **no** choices (and hide it when one does) —
   `visible` is enough.
7. Run it: reach the choice scene, see two buttons, and check that **each** leads to its own
   narration (rerun, pick the other one).

**Hints**
- `bind()` goes on the **connect** call, not the emit: `pressed.connect(handler.bind(choice))`.
- If clicking a choice does nothing, print inside the handler first — a typo'd `next` id fails
  silently in the lookup. Worth a guard in `enter_scene`: if the id isn't in `scenes`, push a
  loud error (`push_error(...)` shows red in the debugger). Generated campaigns in M7 will thank
  you.
- Buttons stacking up instead of replacing? The clear-loop runs *before* the build-loop, both in
  the same function.
- **Your call — one small self-directed design decision:** VBox instead of HBox (choices as a
  vertical list, more like a dialogue menu), or keep them in a row. Whatever reads best on your
  battle map.

## ✅ Done when

The choice scene shows two buttons instead of Continue, each button leads to a different
narration, and the buttons vanish once you've picked.

Tell Claude **"done with 4.3"**.

---
**Next:** Lesson 4.4 — "Give me a Perception check": checks wired into scenes, results branch
the story.
