# Due diligence brief (sweep 3, wave 2)

Context: renter works from home all day, gets many Amazon packages, has a cat, wants to sign a lease starting ~Jan 10–Feb 1, 2027. Requirements are in BRIEF3.md (same folder). Wave-1 candidate data: s3_*.json (same folder) — find each assigned building there for address, unit, price and listing URLs.

For EACH assigned building, research and report:

1. **Reviews** — Google, Yelp, ApartmentRatings, Apartments.com/ApartmentFinder reviews, RentCafe, Zillow building reviews. Prioritize 2025–2026 reviews. Report rating(s) with counts, and the recurring themes (good and bad). Quote short snippets (≤ 20 words) for the most important complaints. Note whether management replies.
2. **Reddit** — search r/LosAngeles, r/AskLosAngeles, r/LArentals, r/DTLA, r/Koreatown, r/longbeach, r/orangecounty, r/irvine, r/Anaheim etc. via WebSearch (e.g. `"<building name>" reddit`, `site:reddit.com "<building name>"`). Summarize what residents say. If nothing found, say so.
3. **Legal / regulatory** — lawsuits involving the building or its owner/management (habitability, rent overcharge, discrimination, security-deposit, wrongful eviction, wage, data); LA Housing Department (LAHD) code-enforcement cases or RSO/REAP status (housing.lacity.gov property activity report if reachable); Long Beach / OC city code enforcement; news coverage of fires, shootings, elevator outages, flooding, pest/mold; CA Attorney General / DFEH; BBB complaints for the management company. Name the management company and summarize its reputation. Be factual and cite; distinguish an allegation from a judgment.
4. **Crime / safety around the building** — use official or reputable sources: LAPD crime data (Crosstown LA neighborhood reports, LAPD COMPSTAT area profiles, crimemapping/LAPD maps), LBPD, city PDs in OC, LA Times Mapping LA, news reports of incidents at or next to the address. Focus on the immediate area (~¼ mile) and on what affects someone home all day: car break-ins in garages, package theft, robbery, nearby encampments or drug markets if well documented. Report factually without stereotyping; note data limits.
5. **Practical red flags** — package theft or mailroom problems, garage break-ins, elevator outages, pests, mold, noise (freeway, nightlife, trains, construction), utility billing complaints, hidden fees, deposit disputes, cat-specific problems (pet fees, pet restrictions in practice).
6. **Quick requirement re-check** if cheap: cats allowed and in-unit W/D for this unit (flag any contradictions you see).

Method: WebSearch (standard mode first) + WebFetch. If a site blocks or rate-limits, don't work around it — note it and move on. Don't contact anyone or submit forms. Never invent ratings, quotes or cases; mark "not found" where applicable. Budget: roughly equal effort per building.

Output JSON to the path in your task:
{"checked_date":"2026-12-15","buildings":[{"name","address","management_company","reviews":{"summary","ratings":[{"source","rating","count","date_range"}],"top_complaints":["..."],"top_praise":["..."]},"reddit":"...","legal":"...","crime_area":"...","practical_red_flags":["..."],"requirement_recheck":"...","dd_verdict":"green|yellow|red","dd_reason":"one sentence","sources":[{"title","url"}]}]}
Final message: one line per building — verdict + the single most important finding.
