# Lesson 4.1 — The DM's voice: a narration log with a typewriter effect

> **Milestone 4 · Lesson 1 of 5**

## 🎯 Goal
Give the DM a voice: a panel at the bottom of the battle map where narration types itself out
character by character, like a DM speaking at the table.

Back in 0.1 you learned the loop of play: *the DM describes → you say what you attempt → the dice
decide → the DM narrates what happens.* Milestones 1–3 built the table — dice, party, map. This
milestone builds the person behind the screen, and it starts with the voice.

## 🧠 New ideas: RichTextLabel, and animating `visible_characters`

**RichTextLabel** is `Label`'s fancier sibling: it can mix styles inside one block of text using
**bbcode** — little square-bracket tags, like `[b]DM:[/b] You enter the ruin.` renders **DM:** in
bold. That's all the bbcode you need today: bold for speaker names. Two setup notes:

- Turn on **BBCode Enabled** in the Inspector, and add text with `append_text(...)` (it parses
  the tags; plain `text +=` would print them literally).
- Turn on **Scroll Following** — the label keeps itself scrolled to the newest line, like a chat.

**The typewriter trick** is one property: `visible_characters`. Set it to `-1` and all the text
shows; set it to `0` and none does; set it to `N` and only the first N characters show (bbcode
tags don't count). So: append the new line invisible, then animate `visible_characters` climbing
to the end — the text types itself.

**Animate with a Tween** — refresher from the Frieren project:

```gdscript
create_tween().tween_property(self, "visible_characters", target, duration)
```

One craft rule: measure speed in **characters per second**, not a fixed duration — a long
paragraph should take longer than "You miss." A constant like `CHARS_PER_SECOND := 30.0` and
`duration = chars_to_reveal / CHARS_PER_SECOND` keeps every line feeling like the same voice.

## 👀 See it

Trace one `say()` call by hand. The log already holds 120 visible characters. `say("[b]DM:[/b]
The door creaks open.")` appends ~22 printable characters, so `get_total_character_count()` is
now 142. You set `visible_characters = 120` (the new line vanishes), then tween it to 142 over
`22 / 30.0 ≈ 0.73` seconds. Twenty-two characters tick into view. That's the whole effect.

## ⌨️ Your turn

1. In `scenes/adventure.tscn`, add a **PanelContainer** anchored across the bottom of the screen
   (your UI layer from M3). Inside it, a **RichTextLabel** named `NarrationLog`. In the
   Inspector: **BBCode Enabled** on, **Scroll Following** on, and give it a minimum height that
   fits three or four lines.
2. Attach a new script `scripts/narration_log.gd` to the RichTextLabel.
3. Write `func say(text: String) -> void:` —
   - remember `get_total_character_count()` *before* appending,
   - `append_text(text + "\n")`,
   - set `visible_characters` to the remembered count,
   - tween it to the new `get_total_character_count()`, duration from characters-per-second.
4. Add a temporary `_ready()` that says two test lines (put `[b]DM:[/b]` in front of each), with
   a pause between them:
   ```gdscript
   await get_tree().create_timer(3.0).timeout   # refresher: await = wait here, without freezing
   ```
5. Run `scenes/adventure.tscn` and watch the DM speak. This one is genuinely visual — no
   headless run today.

**Hints**
- Two `say()` calls at once means two tweens fighting over one property. Simplest fix: keep the
  tween in a member variable (`var _tween: Tween`), and at the top of `say()` kill any running
  one (`_tween.kill()`) and snap `visible_characters` to `-1` — the old line finishes instantly,
  the new one types. Test it by removing the timer between your two test lines.
- **Your call — one small self-directed design decision:** a "skip" — clicking the log while
  it's typing reveals the rest instantly (players *will* want this during a second playthrough).
  `_gui_input` on the label plus the same snap-to-`-1` trick does it. Now or a `# TODO`.
- If bold isn't rendering and you see literal `[b]` on screen, you used `text +=` or forgot
  BBCode Enabled.

## ✅ Done when

Running the adventure scene types out two narration lines character by character, **DM:** shows
in bold, and the log scrolls itself as lines are added.

Tell Claude **"done with 4.1"**.

---
**Next:** Lesson 4.2 — The adventure as data: scenes in a campaign JSON file.
