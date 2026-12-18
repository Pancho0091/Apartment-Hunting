# Vet + due diligence for the Zillow finds (sweep 3, final wave)

The red-team search found 26 new candidates via the Zillow connector: /tmp/claude-0/-home-claude/71ff9866-6b60-5cdb-be91-720cf9ee9fd1/scratchpad/r2/rt3_missed.json (new_candidates and new_near_miss). They passed cats + in-unit W/D on Zillow but are otherwise unvetted. Requirements: BRIEF3.md (same folder). Due-diligence scope: DD_BRIEF.md (same folder).

For each assigned listing do BOTH:

A. **Vet the listing** (red-team mindset; assume Zillow data is incomplete):
- Still active this week? Note listed date / last update.
- Enclosed bedroom with a door (look at listing photos/description/floor plan; "open floor plan", loft, studio-ish = fail or flag).
- Cats allowed for THIS unit, and cat deposit/rent/fees.
- Washer AND dryer installed in the unit (not hookups/"select units"/shared).
- Parking: exists, assigned/garage vs street, monthly cost.
- True all-in monthly (base + mandatory fees + pet rent + parking). Is the price gross or net of a concession?
- Scam check for owner listings: price far below comparable units, address withheld, mismatched photos across sites, requests for wire/Zelle before viewing, duplicated listing text.
- Small building specifics: is it covered by LA Rent Stabilization (RSO) — built before Oct 1978 in LA city usually = RSO (good for renter: capped increases)?

B. **Due diligence** per DD_BRIEF.md: reviews (Google/Yelp/Apartments.com/ApartmentRatings/Zillow building reviews), Reddit, legal/regulatory (lawsuits, LAHD code cases, news), crime/safety within ~¼ mile (LAPD open data on data.lacity.org works — offenses within ¼ mile over the last 12 months; LBPD/OC PD for others), practical red flags (packages, noise, pests, garage break-ins).

You may use the Zillow connector (mcp__Zillow__* tools, load with ToolSearch) for listing/property details, plus WebSearch (standard) + WebFetch. Don't work around blocked sites; don't contact anyone or submit forms. Never invent ratings, quotes or cases.

Output JSON to the path in your task:
{"checked_date":"2026-12-15","listings":[{"name","address","unit","still_active":true|false|"unverified","listing_updated","sqft","base_rent","mandatory_fees","concession","net_effective","price_is_net":true|false|"unverified","parking":"type + $","cats":"policy + fees","in_unit_wd":true|false|"unverified","enclosed_bedroom":true|false|"unverified","rso":"yes|no|unverified","scam_flags":["..."],"reviews_summary","reddit","legal","crime_area","red_flags":["..."],"all_in_monthly","verdict":"top|keep with flags|confirm first|cut","reason":"one sentence","listing_url","photo_url","sources":[{"title","url"}]}]}
Final message: one line per listing — verdict + key finding.
