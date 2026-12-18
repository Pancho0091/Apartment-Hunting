# Apartment search — sweep 4 (Dec 15, 2026): SOURCE-BY-SOURCE exhaustive sweep

Requirements, areas, schema and method are exactly as in BRIEF3.md (same folder) — READ IT FIRST. Key points: cats allowed (non-negotiable), in-unit washer AND dryer in that unit, enclosed 1BR, 700+ sq ft, parking (not street-only), ≤ $2,300/mo, not income/age restricted. Ignore dishwasher/AC. Areas: LA proper, Long Beach, Signal Hill, Orange County; NOT San Fernando Valley, San Gabriel Valley, Glendale, Burbank, Pasadena.

This sweep is organized by SOURCE rather than region, to catch listings that earlier region-based sweeps missed. Your job is to find NEW units.

- Already-known units and ruled-out buildings are listed in r2/KNOWN4.txt (same folder). Skip ruled-out ones. For shortlisted ones, report only if you see a price drop, new special, or it's gone (as an "update" object with field "update_of").
- Small landlords and duplex/fourplex owners matter: they often allow cats and have W/D but are only on Zillow/HotPads/Craigslist/Westside Rentals/property-manager portals.
- Scam hygiene: flag listings with prices far below market, personal Gmail contacts, "owner abroad", requests to wire money, mismatched unit numbers, or reposted photos. Put flags in notes and set confidence "low".
- Do not contact anyone, submit forms, sign in, or enter personal info. If a site blocks fetching, note it and move on — never work around blocks (no curl, mirrors, caches, archive.org).
- Budget: you have limited WebSearch/WebFetch calls (rate limits hit often). Be efficient; when rate-limited, write what you have.

## Output
Write a JSON array to the output file given in your task (candidates using the BRIEF3 schema, plus "source_site" and "update_of" if applicable), and a short coverage note as the LAST element: {"coverage_note": "which sites/searches worked, which were blocked, rough count of listings screened"}.
Final reply: ≤150 words — count of new qualifying finds, the best 3, and what was blocked.
