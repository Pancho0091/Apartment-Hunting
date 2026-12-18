# Apartment search — sweep 3 (Dec 14, 2026) — shared brief

Renter: works remotely full-time, gets many Amazon packages, works from specialty cafés, has a cat. Must move out of his current place by **Fri Jan 29, 2027**; target lease start ~**Jan 10 – Feb 1, 2027** ("available now" units are fine to report — note the date).

## NON-NEGOTIABLE requirements (fail any one → ruled out)
1. **Cats allowed.** Record cat policy: max pets, pet deposit, monthly pet rent, any weight/breed limits that matter for a cat. "No pets" / "service animals only" / "dogs only" = fail. Unknown = "unverified" (cannot be a top pick until confirmed).
2. **In-unit washer AND dryer** installed in that specific unit (not hookups, not shared/community laundry, not "select units" unless this unit is confirmed). Note if it is a single all-in-one combo machine.
3. True 1 bedroom with a separate enclosed bedroom (not studio, junior 1BR, alcove, open loft, or "den" posing as a bedroom).
4. **700+ sq ft.**
5. **Parking available** (record monthly cost; street-only = fail).
6. **≤ $2,300/month.** Record base rent, mandatory monthly fees (trash, internet/tech package, utility billing, amenity, pet rent separately), and concessions separately. Watch for listed prices that ALREADY include a concession (common in Koreatown/DTLA — "specials applied to advertised price", "net effective"). Qualifies if base ≤ $2,300; "near_miss" if base ≤ $2,450 and a real concession for a ≤15-month lease starting in January brings net ≤ $2,300; "stretch" if base > $2,450 but net incl. fees ≤ $2,300 with a real current special.
7. Not income-restricted (market-rate only); not age-restricted (55+).

**Dishwasher and AC: ignore completely.** Do not filter or score on them.

## Areas
LA proper (incl. downtown and downtown-adjacent, NE LA like Highland Park/Eagle Rock/Atwater), Long Beach, Signal Hill, Orange County. EXCLUDED: San Fernando Valley, San Gabriel Valley (Pasadena, Alhambra, etc.), Glendale/Burbank.

## Preferences (record, don't filter)
Newer or renovated buildings; package lockers/front desk; fiber internet; coworking lounge; walkable cafés.

## Method
WebSearch ("extended" mode for listing searches) + WebFetch. Prefer the building's own floor-plan/pet-policy page and December 2026 listings. If a fetch is declined or rate-limited, do NOT work around it (no curl, mirrors, caches) — use another source. Don't contact anyone, submit forms, or enter personal info. Never guess; use "unverified". Budget searches — prefer WebFetch on known URLs.

Prior research (useful leads, NOT verified for cats): /tmp/claude-0/-home-claude/71ff9866-6b60-5cdb-be91-720cf9ee9fd1/scratchpad/dash/apartments_dec.json and ruled_out_dec.json; raw files r2/p1_*.json, r2/p2_*.json, r2/redteam_*.json. Known NO-PETS buildings (skip): Da Vinci, Arancia, 616 Kenmore, The Orsini, Fedora Flats, Ferrante.

## Candidate object schema (JSON)
{"name","address","neighborhood","city","year_built","unit","floorplan","sqft","base_rent","mandatory_fees_monthly","fees_detail","concession","concession_terms","net_effective_monthly","price_includes_concession":true|false|"unverified","available_date","parking_monthly","cats_allowed":true|false|"unverified","pet_policy":"deposit/rent/limits","in_unit_wd":true|false|"unverified","wd_type":"stacked full-size|side-by-side|combo|unverified","true_1br":true|false|"unverified","income_or_age_restricted":"no|yes: ...|unverified","management_company","package_handling","internet","wfh_amenities","listing_url","second_source_url","photo_url","listing_updated","tier":"candidate|near_miss|stretch","confidence":"high|medium|low","notes"}
