# Lesson 1.4 — The dice REPL: a tiny terminal dice tower

> **Milestone 1 · Lesson 4 of 4**

## 🎯 Goal
Wrap the dice bag in a tiny interactive tool: type `2d6+3` at a prompt, see the full roll story,
repeat until you type `q`. A real dice tower you can keep beside actual paper play — forever.

## 🧠 New idea: the `input()` loop (and surviving bad input)

You *met* a REPL in tablet-tool (lesson 0.2 — Python's own `>>>` prompt: Read, Evaluate, Print,
Loop). Today you find out there's no magic in it — a REPL is just four lines of shape:

```python
while True:
    text = input("roll> ")
    # ... do something with text ...
    # ... print the result ...
```

`input(prompt)` prints the prompt, then **waits** — the program stops until the human types a
line and presses Enter, and that line comes back as a string. Wrap it in `while True:` (a loop
that never ends on its own) and you have the eternal prompt. The way out is on purpose: check
for a quit word first, and `break` — the keyword that exits the current loop immediately.

One more thing, and it's a first: **exception handling.** Type `banana` at your prompt and
`int("banana")` inside `roll_notation` will raise a `ValueError` — and an unhandled error kills
the whole program. Rude, for a tool a human is talking to. Python's answer:

```python
try:
    result = dice.roll_notation(text)
except ValueError:
    print("That doesn't look like dice notation. Try 2d6+3, or q to quit.")
```

`try` means "attempt this"; `except ValueError` means "and if *that specific error* happens,
do this instead of dying." The loop then simply comes back around to the prompt. That's the
whole lesson of it for now (exceptions go deeper — we'll meet them again with files and HTTP):
**programs that talk to humans must survive humans.**

Where does this loop live? In the module's own `if __name__ == "__main__":` block — the
self-test from 1.1–1.3 *becomes* the REPL (a smarter test rig: now you can probe any notation
on demand). Toolbox on import, dice tower when run. Same file, two hats — this is exactly why
the dunder-main pattern earns its keep.

## 👀 See it

The tool you're about to have:

```
$ python3 -m src.dice
Dice tower ready. Notation like 2d6+3, or q to quit.
roll> d20
d20: rolled [14]  -> total 14
roll> 2d6+3
2d6+3: rolled [4, 3] +3  -> total 10
roll> banana
That doesn't look like dice notation. Try 2d6+3, or q to quit.
roll> q
$
```

## ⌨️ Your turn

1. In `src/dice.py`, rework the `if __name__ == "__main__":` block into the REPL. (The 1.3
   statistics check can stay above the loop as a startup self-check, or move behind a secret
   command like `stats` — **your call**, it's your tower.)
2. The loop body, in order: read with `input("roll> ")` → if it's `"q"`, `break` → otherwise
   `try` to `roll_notation` it and print the story, `except ValueError` print a friendly
   nudge.
3. Print the *full* story from the dict — the individual `rolls`, the `modifier` if there is
   one, the `total`. You built that dict in 1.2 precisely so this line could be good.
4. Run `python3 -m src.dice` and play: a few notations, a nonsense word, then `q`.
5. **Your call (stretch):** a check command — `c 3 15` meaning `check(modifier=3, dc=15)`,
   maybe `c 3 15 adv`. `text.split()` gives you the words; route to `check()` and print
   success or fail with the kept die. Now the tower does everything the DM will.

**Hints**
- Order matters: test for `"q"` **before** parsing, or the tower will try to roll a "q".
- `.strip()` the input first — a stray space (`"q "`) shouldn't dodge your quit check. A
  `.lower()` is kind too.
- Empty input (just Enter) also crashes a naive parse — the `except` catches it, or skip empty
  strings explicitly with a `continue`. Try both; keep the one you like.
- If `banana` still kills the program, the crash line will name the exception — make sure the
  parsing happens *inside* the `try`, and that you're catching the error actually raised.

## ✅ Done when

`python3 -m src.dice` gives you a prompt that rolls any notation with its full story, shrugs
politely at nonsense, and quits on `q` — and you've rolled a few dice for the fun of it. The
dice bag is complete: `roll`, `roll_notation`, `check`, and a tower to carry them in.

Tell Claude **"done with 1.4"**.

---
**Next:** Lesson 2.1 — The heartbeat: events, update, draw, and the clock (+ the `--smoke` flag).
