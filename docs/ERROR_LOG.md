# Error log

Every mistake, whoever made it or found it, gets an entry here before the work moves on: what happened, root
cause, fix, lesson, and a check that would catch it next time. Dated entries are frozen; append corrections.

## Standing checks

| # | Check | Kind |
|---|---|---|
| C-1 | Every `read_text` / `write_text` / `open` in `scripts/` names `encoding="utf-8"` (writes also `newline="\n"`). Grep: `grep -n 'read_text()\|write_text(' scripts/*.py` must show no call without `encoding=`. | Habit |
| C-2 | After any script change, rebuild with unchanged inputs: `git diff --ignore-cr-at-eol --stat -- data Apartment-Search-2027.html` must be empty except for the build date. | Habit |
| C-3 | No `strftime` codes that only work on Linux/macOS (`%-d`, `%-m`). | Habit |
| C-5 | Before a merge step writes to an existing field, count its value types across all of `data/buildings.json` (e.g. `Counter(type(b.get(k)).__name__ for b in buildings)`). | Habit |
| C-6 | Every geocode: the matched house number and street direction (N/S/E/W) equal the input's, when the input has them. | Habit |
| C-7 | Before committing owner-supplied listings, every `listing_url` and `sources` entry is a string seen in the screenshot, paste or a tool result. | Habit |
| C-8 | Before adding a top-level `const`/`function` to `src/app.js`, grep for the name; after every rebuild, open the HTML and read the console for errors. | Habit |
| C-9 | After each build: no listing has "RULED OUT" in `red_flags` without a `ruled_out` field (`build_data.py` now enforces this for the "RULED OUT:" form). | Enforced in code (partly) |
| C-4 | Ad-hoc Python on Windows runs as `python -I -X utf8`, never relying on `PYTHONIOENCODING` with `-I`. | Habit |

C-9 is enforced by `apply_text_ruled_out()` in `build_data.py` for notes that start "RULED OUT:"; other wordings still need the habit.

## Entries

### E-1 · 2026-12-18 · Build scripts fail on Windows (caught by Claude Code on first rebuild)
- **What happened:** after cloning to Windows, `build_data.py` crashed with `TypeError: 'NoneType' object is not
  subscriptable` in `apply_december`, and `build_html.py` crashed with `ValueError: Invalid format string`.
- **Root cause:** the scripts were written on Linux. `Path.read_text()` with no encoding uses the Windows code page
  (cp1252), so non-ASCII neighborhood names (dashes, accents) did not match and the area lookup returned `None`.
  `strftime("%-d")` is a glibc extension that Windows does not support. Writes would also have turned LF into CRLF.
- **Fix:** every read and write in `scripts/` now passes `encoding="utf-8"` (writes also `newline="\n"`); the
  build date formats the day without `%-d`; `.gitattributes` sets `eol=lf`. A rebuild then reproduced the
  committed `data/` and HTML exactly (no diff beyond line endings).
- **Lesson:** scripts here run on more than one OS; never rely on platform defaults for text encoding or dates.
- **Check:** C-1, C-2, C-3.

### E-2 · 2026-12-18 · Console output garbled, then a crash, in ad-hoc Python checks (caught by Claude Code)
- **What happened:** inspection one-liners printed `�` for accented and dash characters, and one crashed with
  `UnicodeEncodeError: 'charmap' codec can't encode character`.
- **Root cause:** `PYTHONIOENCODING=utf-8` was set, but `python -I` (isolated mode, used on purpose here) ignores
  every `PYTHON*` environment variable, so stdout stayed cp1252.
- **Fix:** run ad-hoc scripts as `python -I -X utf8`; `-X` options still apply in isolated mode.
- **Lesson:** isolated mode drops env-var configuration; pass interpreter options as `-X` flags instead.
- **Check:** C-4.

### E-3 · 2026-12-18 · `apply_refresh` crashed on list-shaped `red_flags` (caught by Claude Code on the first build)
- **What happened:** the first build with the Dec 18 refresh stopped with `TypeError: can only concatenate str (not
  "list") to str` while prepending red-team warnings.
- **Root cause:** I assumed `red_flags` is always a string. Older research rounds stored some as lists.
- **Fix:** list values are joined with "; " before the warning is prepended; the field is a string afterwards.
- **Lesson:** fields in `buildings.json` come from several research rounds with different shapes; check the shapes
  in the data before writing to a field, not the shape of one sample record.
- **Check:** C-5.

### E-4 · 2026-12-18 · Geocoder offered the wrong street direction (caught by Claude Code before use)
- **What happened:** for "154 S Occidental Blvd, Los Angeles, CA" (no ZIP) the Census geocoder returned
  154 **N** Occidental Blvd, 90026, about 0.3 km from the real building, with no warning.
- **Root cause:** the building is new construction and not in the Census address ranges, so the geocoder fell back to
  the nearest same-numbered address and dropped the "S". The earlier check (C-2 era) compared house numbers only.
- **Fix:** placed Onyx154 at 150 S Occidental (exact match, next door) and said so in its location note. Re-checked all
  70 earlier geocodes for a direction or number change: none was wrong (Avant's address range; W Barris and N Gaviota
  only added a direction the input lacked).
- **Lesson:** a geocoder "match" can change the street direction; compare direction and house number, not just "matched".
- **Check:** C-6.

### E-5 · 2026-12-18 · Made-up listing URL for 422 South Lake (caught by Claude Code before commit)
- **What happened:** while entering the owner's Apartments.com screenshots, I wrote
  `https://www.apartments.com/422-south-lake-los-angeles-ca/` as the listing URL. That URL appears nowhere in the
  screenshots or any source; I guessed its shape.
- **Root cause:** filling every field of the record template instead of leaving unknowns empty.
- **Fix:** set to null before committing; the listing keeps the Zillow URL from the Dec 18 re-check.
- **Lesson:** a URL is data. It is never written unless it was read from a page, a screenshot or a tool result.
- **Check:** C-7.

### E-6 · 2026-12-18 · Duplicate `const hostOf` blanked the app (caught by Claude Code in the browser check)
- **What happened:** adding listing links, I declared `const hostOf` in `src/app.js`; one already existed further down.
  The page stopped at "Loading…" with `SyntaxError: Identifier 'hostOf' has already been declared`.
- **Root cause:** I wrote a helper without searching `app.js` (2,800+ lines, one scope) for the name first.
- **Fix:** removed mine and reused the existing `hostOf`, which also rejects non-http links.
- **Lesson:** `app.js` is one big closure; any new top-level name can collide.
- **Check:** C-8.

### E-7 · 2026-12-18 · 22 listings marked "RULED OUT" in a note still counted as passing (found by Claude Code)
- **What happened:** the Nov 5 Downtown search wrote "RULED OUT: <reason>" into `red_flags` for 22 listings but never
  set `ruled_out`, which is the field the app uses to fail a listing. They showed as "needs checks", and the studio-only
  Pacific Electric Lofts became the app's Top pick (match 100). Found while answering a question about its unit 715.
- **Root cause:** the find8 merge in `build_data.py` copies `red_flags` text as-is; nothing turned a verdict written as
  prose into the structured field. No check compared the two.
- **Fix:** `apply_text_ruled_out()` runs after every other merge and sets `ruled_out` from a "RULED OUT[ (likely)]:"
  note (dated by batch: Nov 5). All 22 are now excluded; Seattle and New York had none.
- **Lesson:** a verdict must live in the field the app reads, never only in free text.
- **Check:** C-9.
