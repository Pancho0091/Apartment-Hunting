# Apartment Search 2027

Markets: **Los Angeles** (317 listings, 46 neighborhoods), **Seattle** (20 / 15) and **New York** (11 / 17),
switchable with the tabs at the top of the tool. Same requirements everywhere.

A web app for finding a 1BR in LA, Long Beach and Orange County before The Jayne lease ends on
2027-01-29 (written notice due 2026-12-30).

**Requirements (updated Dec 18 2026):** cats allowed (non-negotiable), in-unit washer and dryer, 700+ sq ft, parking, ≤ $2,300 a month after specials, no income or age limits. Central AC,
dishwasher, package handling and (since Dec 18) an enclosed bedroom are no longer requirements; studios and lofts
of 700+ sq ft count.

**Open `Apartment-Search-2027.html` in any browser.** It is one self-contained file: all listing and
neighborhood data is embedded, nothing is hosted. Each listing has **Save** and **No** buttons (tap again to clear); sort by "Saved first, No last" or use the
"Saved" and "Hide No" chips. Statuses, notes and listings you add are saved in that
browser; use Export / Import at the bottom of the page to back them up or move them.

## How it ranks
- **Neighborhood score** (0–10): freeway + traffic 30%, coffee + walkability 30%, quiet 15%,
  safety 15%, LAX 5%, nightlife/gyms/errands 5%. Adjustable in the app.
- **Building reputation** (0–10): resident reviews of management, maintenance, cleanliness, noise,
  security, pests and fees. Default weight 20% on top of the neighborhood factors.
- **Requirements** are shown as confirmed / not confirmed / fails. "Not confirmed" means the
  research could not find evidence either way — ask the leasing office.

## Files
- `Apartment-Search-2027.html` — the standalone tool (generated; do not edit by hand).
- `src/` — the tool's source (`index.html`, `styles.css`, `app.js`, `map.js`, `illustrations.js`);
  `scripts/build_html.py` inlines it with `data/*.json`. Design direction: `DESIGN_BRIEF.md`.
- `data/geo.json` — map layers, built by `scripts/build_geo.py` (OSM coastline, L.A. Times neighborhoods,
  Natural Earth freeways/rail). `scripts/check.mjs` screenshots and checks the built file.
- `screenshots/` — current look of every view.
- `data/buildings.json`, `data/neighborhoods.json` — merged data the app loads.
- `data/prior/` — the Oct 14 2026 search from the earlier chat.
- `data/research/dec2026/` — the Dec 2026 sweeps (cats + in-unit W/D required): `apartments.json`
  (50 vetted candidates with tier, estimated monthly cost, cat policy, reviews, legal records, LAPD crime
  within ¼ mile and what to ask before touring), `ruled_out.json` (80 buildings with neighborhood, price,
  missing requirements and reason) and `raw/` (search, due-diligence and red-team outputs). `build_data.py`
  merges them last: matching listings are updated, new ones added near their neighborhood's center, and
  ruled-out buildings fail with the reason. The "December picks" chip shows only these listings.
- `data/research/refresh-2026-12-18/` — the Dec 18 re-check: 211 listings (the 50 December picks and every older
  listing at $2,600 or less that had not failed cats or laundry) re-checked by five agents, a second pass that
  re-verified every changed or passing claim, and a red team (`refresh.json`, `redteam.json`); 20 new finds from
  HotPads, Trulia and Realtor.com, geocoded (`finds.json`); which sites could be read (`sites.json` — Reddit was
  blocked, Facebook Marketplace gave nothing new). `build_data.py` applies it after the December merge: a cat or
  laundry "yes" counts only when the second pass confirmed it; refuted, delisted and red-team "kill" listings are
  ruled out; red-team warnings go to "Watch out for". Listing drawers show a "Re-check, Dec 18" section and the
  "Recent finds" chip shows the new finds.
- `data/research/requirement-changes-2026-12-18.json` — the enclosed-bedroom requirement was dropped: listings ruled
  out only for lacking one are back in (old verdict kept under "Watch out for"); others get an updated reason.
- `data/research/owner-adds.json` — listings the owner found and pasted in (same fields as the Dec 18 finds, with
  `verdict: "from listing"`). They show under "Recent finds" with a "Added by you" verdict.
- `data/research/dec2026/geocoded.json` — street-address coordinates for the 50 December listings (US Census geocoder).
- `data/research/` — raw research: neighborhood reports (`out_*`), requirement checks (`verified_*`),
  resident reviews (`reviews_out_*`).
- `scripts/build_data.py` — merges the above: `python3 -I scripts/build_data.py data/research`.
- Seattle / New York: research in `data/research/<market>/`, merged by `scripts/build_market_data.py <market>`
- Rent timing and specials history: research in `data/research/timing/`, assembled by `python3 -I scripts/build_timing.py` into `data/timing-la.json` and `data/concessions-la.json` (shown in the Timeline view and listing drawers).
  into `data/buildings-<market>.json` and `data/neighborhoods-<market>.json`; maps from `scripts/build_geo_market.py`.
- Rebuild the tool after any data change: `python3 -I scripts/build_html.py`.

## Data limits (Oct 15 2026; Dec 2026 notes below)
Research came from web-search snippets; page fetches and Reddit were blocked. Building coordinates are
hand-placed estimates, drive times are estimates, and per-capita crime rates are missing for most areas.
Unit prices and specials date from Oct 14 and will change before a January move.

Dec 2026: sources were the Zillow connector, Apartments.com, Zumper, Redfin, RentCafe, Apartment List,
Westside Rentals, Craigslist, property-manager portals and owners' sites. HotPads, Trulia, Realtor.com,
Reddit and Facebook could not be read. New listings are placed at their neighborhood's center (no geocoder),
and (until Dec 18) most "enclosed bedroom" values were not confirmed; that requirement was dropped on Dec 18 2026.
