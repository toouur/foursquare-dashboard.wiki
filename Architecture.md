# Architecture

## Data Flow

```
Foursquare API
  → scripts/fetch_checkins.py     # writes/updates data/checkins.csv
  → scripts/fetch_tips.py         # writes/updates data/tips.json
  → scripts/build.py              # orchestrator:
      ├── scripts/transform.py    # normalise city/country names
      ├── scripts/metrics.py      # compute all aggregations + trip detection
      ├── templates/index.html.tmpl  → index.html
      ├── templates/trips.html.tmpl  → trips.html
      ├── scripts/gen_companions.py  → companions.html
      ├── scripts/gen_feed.py        → feed.html
      ├── scripts/gen_tips.py        → tips.html
      ├── scripts/gen_venues.py      → venues.html
      └── scripts/gen_worldcities.py → world_cities.html
```

All HTML output is **pre-built and committed** — the site is purely static with client-side JS.

---

## Template System

- `templates/*.html.tmpl` use simple `{{PLACEHOLDER}}` substitution (not Jinja2)
- `gen_*.py` scripts embed their templates as **base64-encoded strings** (`_TMPL_B64`)
- To modify an embedded template: base64-decode the string → edit the HTML/CSS/JS → re-encode

---

## Key Scripts

| Script | Role |
|--------|------|
| `fetch_checkins.py` | Incremental or full Foursquare API fetch |
| `fetch_tips.py` | Fetch tips; optional venue sweep for closed venues |
| `transform.py` | Apply city_merge.yaml, city_fixes.json, country_fixes.json |
| `metrics.py` | All aggregations, trip detection, timezone-aware timestamps |
| `build.py` | CLI entry point; loads config → transform → metrics → renders |
| `gen_companions.py` | Builds companions.html from CSV `with_name`/`with_id` fields |
| `gen_feed.py` | Builds feed.html (recent check-ins with weather) |
| `gen_tips.py` | Builds tips.html from tips.json |
| `gen_venues.py` | Builds venues.html (venue ranking + search) |
| `gen_worldcities.py` | Builds world_cities.html |
| `sync_venue_changes.py` | Diffs two checkins.csv snapshots; patches tips.json with updated venue metadata |
| `refresh_venue.py` | Re-fetch a single renamed or merged venue from the API |

---

## City / Country Name Normalisation

Three layers (each overrides the previous):

1. `city_merge.yaml` — bulk normalisation of raw Foursquare city strings (Cyrillic, transliterations, district names)
2. `city_fixes.json` — per-check-in city override, keyed by Unix timestamp string
3. `country_fixes.json` — per-check-in country override, keyed by Unix timestamp string

---

## JavaScript Architecture

All pages are self-contained HTML files. Key JS patterns:

- **Checkins IIFE** — processes `S` (the injected data object), renders all charts and maps
- `window._catIcon` — exported from checkins IIFE so the tips IIFE can reuse it
- `S.city_centroids` — all visited cities with lat/lng (computed by metrics.py)
- `S.countries` — totals by country; `S.cities` — grouped by primary country
- **Chart.js** — all bar/line/donut charts
- **Leaflet** — all maps

---

## `fetch_checkins.py` Fetch Modes

| Mode | Trigger | Strategy |
|------|---------|----------|
| Incremental | CSV exists, no `--full` | `afterTimestamp=<max_ts>` |
| Full (local) | `--full` outside CI | `?offset=N` pagination (caps ~2,500 rows) |
| Full (CI) | `--full` inside CI | `?beforeTimestamp=T` walking backwards — no cap |

---

## Data Quality Files

| File | Purpose |
|------|---------|
| `duplicate_checkins.csv` | Rows with duplicate `(venue_id, date)` keys |
| `checkins_anomalies.json` | Accumulated duplicates + missing check-ins across full re-fetches |
