# Lesson 10.1 — One file to run: PyInstaller and the art of bundling data

> **Milestone 10 · Lesson 1 of 2**

## 🎯 Goal
Turn "activate the venv, then `python3 -m src.main`" into **one file**: `dist/adventurers-table`,
an executable that runs on a machine that has never heard of your venv — or of Python.

## 🧠 New idea: packaging — what an executable of a Python game even is

Right now your game only runs if three things line up: Python 3.12 is installed, the venv with
pygame is activated, and you're standing in the repo root. You know the incantation. Nobody
else does.

A **packaged executable** removes all three requirements by *bringing everything along*. It's
not magic and it's not compilation-to-machine-code — it's a bundle: a Python interpreter + your
`src/` code + the libraries (pygame and friends) + whatever data files you tell it about, all
packed into one file. Run it, and it quietly unpacks itself into a temporary folder and starts
your program. **PyInstaller** is the tool that assembles that bundle — it reads your entry
script, follows every `import` to find what to pack, and writes the result to `dist/`.

Two wrinkles, and they're the real substance of this lesson:

- **PyInstaller wants a *script*, not a module.** We run our game as `python3 -m src.main`;
  PyInstaller wants a file to point at. The fix is a thin launcher script at the repo root
  that imports the game and starts it — which forces a small, genuinely good refactor: the
  game loop in `src/main.py` must live inside a proper `main()` function (guarded by
  `if __name__ == "__main__":`), not run loose at module level. A module you can *import
  without side effects* is a module you can package — and test, and reuse. Payoff beyond
  packaging.
- **The bundle doesn't know about `data/` and `assets/` — twice over.** Imports get followed
  automatically; plain files don't. You must (1) tell PyInstaller to pack them, and (2) teach
  your code to *find* them at runtime — because a frozen app isn't running from your repo
  anymore. When PyInstaller unpacks itself, it sets `sys._MEIPASS` to the temporary folder it
  unpacked into. The unguessable syntax, so here it is:

  ```python
  base = Path(getattr(sys, "_MEIPASS", REPO_ROOT))
  ```

  Frozen → `_MEIPASS` exists, files live there. In dev → it doesn't, `getattr` falls back to
  the repo root, everything works exactly as before. Wrap that in a tiny
  `resource_path(relative)` helper and route every file-load through it.

## 👀 See it

The best teacher here is the *failure*. After your first bare build (step 4 below), you'll run
the executable and it will crash on startup or show a black, empty window — no party JSON, no
tiles, no campaign. That's not a mistake; that's the executable honestly telling you it only
brought the *code*. Read the traceback: it's a file-not-found, and the path it wanted tells
you exactly what got left behind.

## ⌨️ Your turn

1. In the venv: `pip install pyinstaller`. This is a *dev tool*, not a game dependency — the
   game never imports it; it's the machine that builds the game.
2. The refactor: open `src/main.py` and check — does anything *run* at module level (the
   pygame init, the loop)? Move it all inside a `main()` function, called from an
   `if __name__ == "__main__":` guard. `python3 -m src.main` must behave exactly as before,
   and `--smoke` must still work.
3. Create `run_game.py` at the repo root: two lines — import `main` from `src.main`, call it.
   Sanity check: `python3 run_game.py` starts the game.
4. First build, deliberately naive: `pyinstaller --onefile run_game.py`, then run
   `./dist/run_game`. Watch it fail (see 👀). Read *which* file it couldn't find.
5. The two-part fix:
   - Write `resource_path(relative)` — about six lines using the `getattr` trick above.
     **Your call:** where does it live? A new tiny `src/paths.py`, or tucked into `src/ui.py`?
     Argue it out with Claude — but a central helper beats editing twenty call sites twice.
   - Route every place the game opens a file — party JSON, maps, campaign, monsters, rule
     cards, tokens, tiles, portraits — through it. `grep` for `data/` and `assets/` in `src/`
     to find them all. Verify in dev: `python3 -m src.main --smoke` still passes.
6. The real build:
   ```bash
   pyinstaller --onefile --windowed --name adventurers-table \
     --add-data "data:data" --add-data "assets:assets" run_game.py
   ```
   `--add-data "data:data"` means "pack the `data` folder, unpack it as `data`" — which is
   exactly where `resource_path` will look. `--windowed` declares this a GUI app (no console
   window — matters most for a future Windows build). `--name` picks the output filename.
7. Verify independence: open a **fresh terminal**, do *not* activate the venv, and run
   `./dist/adventurers-table`. Then close it and double-click the file in the file manager.

**Hints**
- Step 2's telltale that something still runs at import: `python3 -c "import src.main"` should
  do *nothing* — no window, no sound of a game loop. If a window flashes, the loop is loose.
- `resource_path` needs the repo root for dev mode. From `src/paths.py`, that's
  `Path(__file__).resolve().parent.parent` — resist hardcoding `/home/nima-cmd/...`.
- Builds leave droppings: add `build/` and `dist/` to `.gitignore`. But **keep**
  `adventurers-table.spec` in git — it's the recorded build recipe (config, not code — the old
  tablet-tool distinction), and `pyinstaller adventurers-table.spec` rebuilds from it.
- The binary understands your flags too — `./dist/adventurers-table --smoke` is a cheap
  no-venv verification before you reach for the mouse.
- Honest note: executables are **per-OS**. This build runs on Linux machines. A Windows build
  needs PyInstaller run *on Windows* — parked for later, as DESIGN.md says. Fine for v1.

## ✅ Done when

`./dist/adventurers-table` launches from a terminal with no venv active *and* from a
double-click in the file manager, and all three modes load with their art, maps, and
campaign data intact.

Tell Claude **"done with 10.1"**.

---
**Next:** Lesson 10.2 — A real app: your own icon, a desktop entry, and something to show people.
