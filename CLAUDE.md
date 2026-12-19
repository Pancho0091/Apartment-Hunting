# CLAUDE.md — Apartment Hunting

Front door for any agent working here. Read this, then `HANDOFF.md` (current state and deadlines), then
`docs/ERROR_LOG.md` (standing checks), then `README.md` (files and ranking) and `DESIGN_BRIEF.md` before any UI work.

## What this is
A personal decision tool for choosing a 1BR in LA / Long Beach / Signal Hill / Orange County (plus Seattle and
New York tabs). It ships as ONE standalone file, `Apartment-Search-2027.html`, opened locally. No hosting, no server.

## Hard rules
- **The repo is public** (`github.com/Pancho0091/Apartment-Hunting`). Never commit income, phone numbers, email
  addresses, application details or anything else personal. Statuses and notes the owner types in the app live in
  their browser's storage, not in the repo.
- **Never invent data.** Missing values show as "—" or "not confirmed". Every listing fact traces to a source in
  `data/research/`.
- **Never edit `Apartment-Search-2027.html` by hand.** It is generated: change `src/` or `data/`, then rebuild.
- **Light theme only**, standalone (Google Fonts is the only network use), works at 390 px with no sideways scroll.
  `DESIGN_BRIEF.md` holds the rest.
- Log every mistake in `docs/ERROR_LOG.md` before moving on.

## Build and check (Windows, from this folder)
```
python -I scripts/build_data.py data/research     # merges research into data/buildings.json + neighborhoods.json
python -I scripts/build_timing.py                 # timing, concessions, DTLA guide
python -I scripts/build_html.py                   # inlines src/ + data/*.json into the standalone file
```
Then open the HTML in the browser pane and check the console. `scripts/check.mjs` (Playwright screenshots + checks)
needs Playwright installed globally: `PW=$(npm root -g)/playwright/index.mjs node scripts/check.mjs <scratch dir>`.

Every script reads and writes UTF-8 with LF line endings explicitly (see E-1); `.gitattributes` keeps LF in git.
A clean rebuild of unchanged inputs must produce no diff in `data/` or the HTML.

## Git
- `main` is the working branch. Commit, then push only when the owner says so (pushing to a public repo publishes).
- The GitHub default branch is still `ccr-45d5e85d-c568lv`, an old feature branch; it equals `main` as of 2026-12-18.
