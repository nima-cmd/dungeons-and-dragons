# Lesson 7.5 — *(Stretch)* A DM that truly improvises: the Claude API

> **Milestone 7 · Lesson 5 of 5**

> **This lesson is optional, and it costs real money.** Small amounts — narration on the cheap
> model is fractions of a cent per room — but real. Everything before this line is a complete,
> finished game. Skip this lesson entirely and you lose nothing but a flourish. That's by
> design: DESIGN.md says the generator must be fully playable without it, and it is.

## 🎯 Goal
Swap the templated room narration — only that — for live narration from a real LLM, with the
API key kept safe and the game gracefully falling back to templates whenever the internet
doesn't cooperate.

## 🧠 New ideas: what an LLM API actually is, and how not to leak a key

**The honest version, no magic.** An LLM API is a web service: you POST text, a large language
model continues it, you get text back. You pay per **token** (roughly a short word) in and out.
You authenticate with an **API key** — a long secret string tied to your billing account. Three
consequences shape everything we build today:

- **The key is money.** Anyone who has it can spend as you. It must never enter git — one pushed
  commit and it's public forever (yes, even if you delete it after; git remembers).
- **It's slow** by game standards — a second or two per response. You don't freeze the game for
  that; you design *around* it: request the narration when the scene transition starts, and let
  the typewriter effect from 4.1 stall gracefully until the words arrive.
- **It fails sometimes** — no wifi, a timeout, a bad key. A shipped game degrades gracefully:
  your 7.4 templates are the fallback, so failure just means Mode 2 sounds like it did yesterday.

**The Godot side** is one new node: **HTTPRequest**. Add it to a scene, connect its
`request_completed` signal, call `request(url, headers, method, body)` — the response arrives by
signal later, exactly the asynchronous pattern signals have taught you all along. The call we're
making, concretely:

- URL: `https://api.anthropic.com/v1/messages`
- Headers: `x-api-key: <your key>` · `anthropic-version: 2023-06-01` ·
  `content-type: application/json`
- Body (a Dictionary through `JSON.stringify`):
  ```gdscript
  {
      "model": "claude-haiku-4-5-20251001",   # Haiku: narration is short — cheap + fast is right
      "max_tokens": 300,
      "system": dm_persona,                    # who the DM *is* — yours to write, see below
      "messages": [{ "role": "user", "content": scene_context + "\nNarrate this room." }],
  }
  ```

**The system prompt is the DM's soul, and you write it.** Two parts: the persona (your table's
tone — warm? dry? a little melancholy?) plus the campaign facts (the quest hook, the villain,
the treasure — so it narrates *this* adventure), and then **hard rules**, stated bluntly:
*"2–4 sentences. Never invent rules or numbers. Never speak for the heroes."* An LLM DM without
hard rules will cheerfully roll dice that don't exist and decide what Frieren says.

## 👀 See it

Before any code, do the safety step in the wrong-order-proof order:

1. Add `data/secrets.cfg` to `.gitignore` **now**, while the file doesn't exist. Commit that.
2. *Then* create an Anthropic account, get a key, and put it in `data/secrets.cfg`
   (`ConfigFile` format — `[api]` section, `key=...`).
3. Run `git status` and confirm the file is invisible to git.

Gitignore-before-key means there is no moment — not one commit — where the secret could slip in.
This ordering habit is the whole lesson in miniature: it costs nothing today and saves you the
worst class of mistake forever.

## ⌨️ Your turn

1. Do the 👀 sequence above first. Really first.
2. Create `scripts/llm_dm.gd`. Its one job: given the same room context 7.4's templater gets,
   return narration — by API when possible, by the 7.4 templates when not. It **replaces only
   the narration step**; quests, dungeon layout, tables, and combat stay procedural. (Why: those
   are *rules*, and rules must be exact. Narration is *flavor*, and flavor may improvise. Same
   division of labor as a real table — dice for truth, DM voice for color.)
3. Load the key with `ConfigFile` (`load()`, then `get_value("api", "key", "")`). Empty or
   missing → templates, silently.
4. Add the HTTPRequest node and build the call from 🧠. Parse the response JSON — the text lives
   at `body["content"][0]["text"]`. On any HTTP error, timeout, or weird shape: fall back to the
   template line. The player should never see a stack trace where a sentence belongs.
5. Write your system prompt: persona + campaign facts + the hard rules. **Your call and your
   voice** — this is authorship, the same craft as the 7.3 word lists, aimed at a stranger who
   improvises.
6. Add a settings toggle — "AI narration: on/off" on the main menu is plenty — default **off**.
7. Verify with the seed trick from 7.1: generate the **same dungeon** (same seed) twice, API off
   then on, and walk the same rooms. Compare the narrations side by side. Then kill your wifi
   and confirm the game shrugs and uses templates.

**Hints**
- `request()` returning `OK` only means the request *left* — success or failure arrives later in
  `request_completed`, whose arguments include the HTTP response code (200 = good). Check it.
- Set the node's `timeout` property (5–10s) so a dead connection fails fast into your fallback
  instead of hanging the scene transition.
- Getting a `401`: key not loading (print its *length*, never the key itself). A `400`: malformed
  body — print the `JSON.stringify` output and eyeball it against 🧠.
- Keep a `curl` sanity check in your pocket: if the same key + body works in curl but not in
  Godot, the bug is your headers array; if curl fails too, it's the account/key.

## ✅ Done when

The same seeded dungeon plays with templated narration (toggle off) and improvised narration
(toggle on), the two transcripts differ in voice but agree on facts — and with the network gone,
the game falls back without a hiccup.

Tell Claude **"done with 7.5"**.

---
**Next:** nothing — this was the last lesson. The Adventurer's Table teaches D&D, and now it
plays it forever. When the itch returns, DESIGN.md's "parked for iteration 2+" list (full
spellcasting, character creation, saving throws, the campaign of campaigns) is a menu of next
adventures — each one a project you now know how to start.
