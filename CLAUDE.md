# DSA Weekly (logica-minijuegos)

LeetCode-style static site: 100 Java problems across 12 topics, 5 unlocking every Monday from
9 Nov 2026 (easy first, then medium, then hard). Users write Java in the browser and it compiles
and runs client-side (javac + JVM in WebAssembly via CheerpJ). No backend; progress and code live
in the browser's localStorage. Live at https://akiramoss.github.io/logica-minijuegos/ (GitHub Pages).

## Stack
- Plain HTML/CSS/JavaScript, no framework and no bundler (`index.html`, `css/app.css`, `js/*.js`)
- CodeMirror 5 vendored in `vendor/codemirror/`
- CheerpJ for in-browser Java
- Authoring tools: Node 18+ and JDK 17+; optional Playwright (Python) end-to-end test
- `.nojekyll` so GitHub Pages serves files as-is

## Structure
- `js/app.js` -> UI, weekly unlock logic (date-based), localStorage progress
- `js/harness.js` -> builds the Java test runner around the user's solution
- `js/runner.js` -> talks to CheerpJ; `js/starter.js` -> starter code
- `data/problems.json` -> GENERATED problem data shipped to the site (no reference solutions). Never edit by hand.
- `authoring/src/problems/<topic>.js` -> problem sources: `id`, `title`, `difficulty`, `description` (HTML),
  `constraints`, `hint`, `method`, `params`, `returnType`, reference `solution`, `tests`
- `authoring/tools/verify.js` -> compiles with a real JDK: every reference passes all tests, every starter fails at least one
- `authoring/tools/build.js` -> regenerates `data/problems.json`
- `authoring/tools/ui_test.py` -> Playwright end-to-end UI test

## Commands (from `authoring/`)
```bash
node tools/verify.js        # must pass before committing problem changes
node tools/build.js         # regenerate ../data/problems.json
python3 tools/ui_test.py    # optional end-to-end check
```
Local preview from the repo root: `python3 -m http.server 8000`, then open http://localhost:8000.

## Conventions
- Add or change problems only in `authoring/src/problems/*.js`, then run `verify.js` and `build.js`
  and commit the regenerated `data/problems.json` in the same commit.
- Reference solutions must never reach `data/problems.json` or any file the site loads.
- Problem ids are kebab-case and stable: renaming one loses users' saved progress for it.
- Tests cover edge cases (empty input, single element, duplicates, limits from `constraints`).
- Keep the site dependency-free and static: no build step for the site itself, nothing that needs a server.
- Changing unlock order or dates affects every user: treat it as a `critical/` change.

## Workflow
- New feature -> `feature-planning` skill (`docs/specs/`, `docs/architecture/`) before code; new
  problems in a batch need only a short spec (topic, difficulty mix, week).
- One branch per change (`feature/`, `refactor/`, `critical/`, `docs/`) from `main`; Conventional Commits.
- Before saying "done": `verify.js` and `build.js` pass, and the page works in a local preview.
