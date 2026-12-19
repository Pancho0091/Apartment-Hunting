# Handoff — Dec 18, 2026

State of the apartment search when this work moved from a claude.ai chat to Claude Code.

## Deadlines
- **Dec 30, 2026:** written 30-day notice to The Jayne, signed by all leaseholders (renewal offer lapsed Nov 13).
- **Jan 29, 2027:** lease ends.

## Requirements (current)
Cats allowed (non-negotiable), in-unit washer AND dryer, 700+ sq ft (studio, loft or 1BR — the enclosed
bedroom was dropped Dec 18), parking, ≤ $2,300/mo all-in
after specials, not income- or age-restricted. AC and dishwasher dropped. Areas: LA proper, Long Beach, Signal Hill,
Orange County — not the San Fernando or San Gabriel valleys.

## Where things are
- This repo, `main` (PR #6 merged): app + data with the December sweeps merged. Local copy since 2026-12-18:
  `Claude Code Projects/Apartment Hunting/` (front door `CLAUDE.md`).
  Rebuild: `python -I scripts/build_data.py data/research && python -I scripts/build_html.py`;
  check: `PW=$(npm root -g)/playwright/index.mjs node scripts/check.mjs /tmp/shots`.
- `data/research/dec2026/`: 50 vetted candidates, 80 ruled-out buildings, raw sweep / due-diligence / red-team files.
- claude.ai artifacts (snapshots, not synced with the repo): "Apartment Search 2027" dashboard and
  "Apartment Search 2027 app" (this app as of Dec 18).
- A standalone summary page was saved to the Desktop (OneDrive) as `Apartment-Search-2027.html` — not this app.

## Top picks (Dec 15; every one still needs a phone check)
Rosemont Heights #204 (Echo Park), 3430 11th Ave front (West Adams), Lyman Place 1118-A (East Hollywood),
Avant C217 (South Park), The Hamilton #304 (Boyle Heights — apply only via the official portal),
1809 S Manhattan #6, 406 S St Andrews #2, Kingsley Diplomat #1D, 201 S Alexandria #202 (Koreatown),
La Pat Apartments #17 (Westminster). Rosemont and Lyman are managed by North Oak (BBB F) — get terms in writing.

## Open items
- ~~Merge PR #6.~~ Done (main b44cd38). 2026-12-18: build scripts fixed for Windows (E-1 in `docs/ERROR_LOG.md`).
- Dec 18: enclosed bedroom no longer required; 5 listings ruled out only for that are back in. December listings now
  sit at their street address.
- Dec 18 re-check done (README → `data/research/refresh-2026-12-18/`): 211 listings re-checked, two passes + red team,
  17 ruled out, 25 warnings, 20 new finds (HotPads, Trulia, Realtor.com). Reddit was blocked in the browser.
  Still open from the red team: no BBB / LAHD / LADBS check on the survivors; cat limits
  (one-cat caps), parking and pet rent are unread for most near-budget units; special lease lengths unchecked.
- The built file is ~2.57 MB, over the 2.4 MB budget in UI_PASS_5 (the re-check text added ~180 KB).
- Offered but not done: notice letter to The Jayne and leasing-office inquiry emails as Gmail drafts.
- The repo is public: keep income and other personal details out of committed files.
