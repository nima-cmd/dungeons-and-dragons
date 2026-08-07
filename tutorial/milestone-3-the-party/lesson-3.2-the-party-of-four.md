# Lesson 3.2 — The party of four: Stark, Frieren, Fern, Sein

> **Milestone 3 · Lesson 2 of 4**

## 🎯 Goal
Put the whole party on disk as JSON character sheets in `data/party/`, and teach `hero.py` to
load them — one file per hero, readable by you *and* the game.

## 🧠 New idea: `**` dict-unpacking — pouring JSON straight into a dataclass

You know JSON from tablet-tool, and 3.1 made `Hero` a class that's mostly fields. Here's the
bridge between them. `json.load` gives you a dict:

```python
data = {"name": "Stark", "character_class": "Fighter", ...}
```

and `Hero(**data)` **unpacks** that dict into keyword arguments — exactly as if you'd typed
`Hero(name="Stark", character_class="Fighter", ...)`. One line turns a file into a hero. This
is config-vs-code paying rent: rebalance HP by editing a text file, no code changes.

**The sharp edge:** `**` matches dict keys to field names **exactly**. A JSON key of `"class"`
or `"hitpoints"` doesn't get politely ignored — you get
`TypeError: unexpected keyword argument`. The flip side is friendly, though: keys you *omit*
fall back to the dataclass defaults from 3.1 — so the JSON files can skip `skills` and
`personality` entirely until M6 and M9 fill them in.

The canonical sheets (same table as 0.3 — a starting point; final balancing happens at the
table in M6/M7 when these numbers meet real dice):

| Hero | Class | STR | DEX | CON | INT | WIS | CHA | HP | AC | Speed |
|---|---|---|---|---|---|---|---|---|---|---|
| Stark | Fighter | 16 | 12 | 15 | 8 | 10 | 11 | 13 | 15 | 6 |
| Frieren | Wizard | 8 | 12 | 12 | 17 | 14 | 10 | 8 | 12 | 6 |
| Fern | Wizard (apprentice) | 8 | 14 | 10 | 15 | 12 | 10 | 7 | 12 | 6 |
| Sein | Cleric | 12 | 10 | 14 | 10 | 16 | 12 | 10 | 14 | 6 |

## 👀 See it

What one hero file looks like, shape-wise (fields mirror the dataclass, one key per field):

```json
{
  "name": "Stark",
  "character_class": "Fighter",
  "scores": {"STR": 16, "DEX": 12, "CON": 15, "INT": 8, "WIS": 10, "CHA": 11},
  ...
}
```

`token` points at `assets/tokens/stark.png` — the file doesn't exist yet (you draw it in 3.4);
a path now, art later is fine. `portrait` is `null` for everyone until portrait art exists.

## ⌨️ Your turn

1. Create `data/party/` and write `stark.json` by hand from the table: `name`,
   `character_class`, `scores`, `max_hp` and `hp` (equal — everyone starts fresh), `ac`,
   `speed`, `token`, `portrait` (null).
2. Write the other three the same way — `frieren.json`, `fern.json`, `sein.json`.
3. In `src/hero.py`, add `load_hero(path)`: open the file, `json.load` it, return
   `Hero(**data)`.
4. Add `load_party()` returning all four heroes as a list. **Your call:** hardcode the four
   paths (explicit, ordered, four lines) or glob `data/party/*.json` (automatic, but the order
   is the filesystem's). Either is defensible — pick one and know why.
5. Grow the self-test: after the 3.1 checks, `load_party()` and print each hero's name, HP,
   AC, and one derived modifier (say, their DEX mod — you'll want it for initiative in M6).
   Run `python3 -m src.hero`.

**Hints**
- JSON spells things its own way: `null` not `None`, `false` not `False`, double quotes only,
  and no trailing commas. `json.load` hands you Python types on the way in (`null` → `None`).
- Misspell one key on purpose (`"clas"`) and run it — meet the `TypeError` now, in a two-second
  experiment, instead of mid-campaign. Then fix it.
- Cross-check one modifier against your 0.3 homework: Fern's DEX 14 should come out **+2**.

## ✅ Done when

`python3 -m src.hero` prints four heroes — names, HP, AC, and a modifier each — all matching
the table, loaded from four JSON files you could hand to anyone who's read lesson 0.3.

Tell Claude **"done with 3.2"**.

---
**Next:** Lesson 3.3 — The character sheet panel: a hero rendered on screen.
