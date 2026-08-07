# Lesson 8.5 — (Stretch) A DM that truly improvises: plugging in the Claude API

> **Milestone 8 · Lesson 5 of 5** · *Stretch lesson — entirely optional, and it costs real
> money (small: fractions of a cent per room). Skipping it? Jump straight to 9.1 — everything
> ahead works without this.*

## 🎯 Goal
Swap **one** piece of Mode 2 — the templated room narration — for a real language model over
HTTP, so the generated DM improvises fresh prose… while the game stays fully playable with the
API switched off.

## 🧠 New ideas: what an LLM API is, what an API key is, and key hygiene

**An LLM API is: text in, text out, over HTTP.** You send a request whose body says "here's who
you are and here's the situation — respond," and a large language model sends prose back. No SDK
required, no magic: it's `requests.post` to a URL, the same HTTP you'll use to fetch the crew
roster in 9.2. You pay per **token** (roughly, per word-piece) in and out. We'll use **Claude
Haiku** (`claude-haiku-4-5-20251001`) — the small, fast, cheap model — because 2–4 sentences of room
narration is exactly the kind of job it's for. A whole dungeon's narration costs less than a
gumball.

**An API key** is the password that ties requests to your account and its bill. You create one
in Anthropic's web console (a few dollars of credit is plenty for this project — likely forever,
at Haiku narration prices). It goes in every request as a header.

**Key hygiene comes FIRST — before the key exists.** The key will live in `data/secrets.cfg`
(config, not code — the tablet-tool rule, now with teeth). And the very first step of this
lesson is adding that filename to `.gitignore`, *before* you've even signed up. Why, in one grim
sentence: bots scrape public repos for leaked keys around the clock, and a key that touches even
one commit is compromised and quietly billing you within minutes — `.gitignore` first means the
mistake is impossible instead of merely unlikely.

The request itself, shape by shape (headers identify you and the API version; the body is JSON):

```python
resp = requests.post(
    "https://api.anthropic.com/v1/messages",
    headers={
        "x-api-key": api_key,
        "anthropic-version": "2023-06-01",
        "content-type": "application/json",
    },
    json={
        "model": "claude-haiku-4-5-20251001",
        "max_tokens": 300,
        "system": system_prompt,                       # who the model IS
        "messages": [{"role": "user", "content": scene_context}],  # what's happening
    },
    timeout=10,
)
text = resp.json()["content"][0]["text"]
```

Two fields matter most, and both are **yours to write**:

- **`system`** — the DM persona plus this campaign's facts (the quest picks from 8.3: villain,
  treasure, place). And **hard rules**, stated bluntly, because the model follows them:
  *"Narrate in 2–4 sentences. Never invent rules, numbers, or dice results. Never speak or
  decide for the heroes."* The mechanics stay in your code; the model only gets the microphone.
- **`messages`** — the user turn: this room's context (contents, whether the boss is near) and
  the instruction "narrate this room."

**Architecture rule — the API is a garnish, not a load-bearing wall.** `src/llm_dm.py` replaces
*only* 8.4's templated-narration step. Quest, dungeon, tables, encounters, combat: all stay
procedural and local. The app **must remain fully playable with the API off** — a settings
toggle, plus a graceful fallback: any network failure (`try/except requests.RequestException` —
one except clause catches timeouts, refusals, and DNS gremlins alike) falls back to the 8.4
template line. The player should never see an error; at worst they see slightly plainer prose.

One free lunch on latency: fire the request at the scene *transition*, and by the time the
typewriter effect has clacked out the first sentence, the response has long since arrived. Your
cozy UI aesthetic is accidentally a loading screen.

## 👀 See it

The same generated room, seed 48291, narrated twice:

> **API off (8.4 template):** "Dust hangs in the air here — nothing has breathed it for years."
>
> **API on (Haiku, your system prompt):** "The dust in this chamber lies thick and undisturbed,
> save for a single line of scratches leading toward the far door. Whatever the bandit-king
> dragged through here, it did not walk willingly."

Same dungeon, same fights, same math — different voice. That's the whole feature.

## ⌨️ Your turn

1. **Before anything else:** add `data/secrets.cfg` to `.gitignore`. Commit-proof first.
2. Sign up at Anthropic's console (console.anthropic.com), add a small credit, create an API
   key. Put it in `data/secrets.cfg` in the config format you know from tablet-tool
   (a section, a `key = ...` line — read it with `configparser`). Add an `enabled = true/false`
   line right next to it: that's your settings toggle.
3. Make sure `requests` is installed in the venv: `pip install requests`.
4. Create `src/llm_dm.py` with one job: `narrate(context, fallback)` → returns model prose, or
   `fallback` if the toggle is off or anything goes wrong. Inside: load config once; build the
   request as in 🧠; wrap the call in `try/except requests.RequestException` returning
   `fallback`; treat a non-200 status as failure too (`resp.raise_for_status()` inside the
   `try` — its error is a `RequestException` cousin, so the same except catches it).
5. Write your system prompt — persona, campaign facts, hard rules. This prompt is *yours* the
   same way the tables are: it's authoring, and it will take a few drafts.
6. Give the module a self-test: call `narrate` once with a hand-written room context and print
   the result, so you can debug the HTTP conversation in the terminal before it touches the game.
7. Wire it into 8.4's room-entry step: template line first (it's the fallback), then
   `llm_dm.narrate(context, template_line)` decides what the typewriter actually types.
8. Verify: same seed, one run with `enabled = false`, one with `true`. Same dungeon, same
   encounters, different narration. Then flip your wifi off mid-dungeon with the API on — the
   game shouldn't blink.

**Hints**
- `git status` must never list `data/secrets.cfg`. If it does, the `.gitignore` line has a typo —
  fix that before creating the key, not after.
- Debugging a failed call: print `resp.status_code` and `resp.text` in the self-test — the API's
  error messages are genuinely helpful (401 = key wrong/missing header, 400 = malformed body).
- The response JSON nests: `resp.json()["content"][0]["text"]`. Print the whole `resp.json()`
  once in the self-test to see the envelope with your own eyes.
- If the model narrates for the heroes or invents a dice roll anyway, don't code around it —
  sharpen the system prompt. Blunter rules work better: "Never" beats "please avoid."
- Keep `max_tokens` modest (300 is generous for 2–4 sentences) — it's a cost cap and a rambling
  cap in one.

## ✅ Done when

With the toggle on, generated rooms arrive in fresh, in-character prose that respects your hard
rules; with it off — or with the network gone — the very same dungeon plays flawlessly on
template narration; and `data/secrets.cfg` has never once appeared in `git status`. Your
generated DM can now truly improvise — and never *needs* to.

Tell Claude **"done with 8.5"**.

---
**Next:** Lesson 9.1 — What a DM actually does: rulings, pacing, and DMing a scene for Claude.
