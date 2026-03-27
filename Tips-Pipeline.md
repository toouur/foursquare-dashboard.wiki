# Tips Pipeline

Tips are fetched from Foursquare and displayed on `tips.html` (with the 30 most recent also shown on `index.html`).

---

## Fetching Tips

### Incremental fetch (default)

```bash
python scripts/fetch_tips.py --token "$FOURSQUARE_TOKEN" --out data/tips.json
```

Fetches only tips newer than the most recent tip in `tips.json`.

### Full re-fetch

```bash
python scripts/fetch_tips.py --full --token "$FOURSQUARE_TOKEN" --out data/tips.json
```

Re-fetches all tips from `/users/self/tips` via paginated sweep.

### Venue sweep (for closed/deleted venues)

The Foursquare API silently omits tips on closed or deleted venues from `/users/self/tips`. The `--sweep` flag probes each venue in `checkins.csv` that isn't already in `tips.json`:

```bash
python scripts/fetch_tips.py --full --sweep --token "$FOURSQUARE_TOKEN" --out data/tips.json --csv data/checkins.csv
```

Tips found only via sweep are automatically marked `closed=True` in `tips.json`.

### Recovering tips via browser cookies (one-time)

For venues so deeply closed that even the sweep misses them:

```bash
python scripts/find_closed_venue_tips.py --token "$FOURSQUARE_TOKEN" --cookies cookies.txt --csv data/checkins.csv --tips data/tips.json
```

---

## tips.json Format

```json
[
  {
    "id": "tip_id",
    "text": "Tip text here",
    "createdAt": 1609459200,
    "venue": {
      "id": "venue_id",
      "name": "Venue Name",
      "city": "Minsk",
      "country": "Беларусь",
      "lat": 53.9,
      "lng": 27.56,
      "category": "Coffee Shop"
    },
    "closed": true
  }
]
```

`closed: true` is added automatically for tips discovered via venue sweep.

---

## Name Normalisation

### Country names

Foursquare returns country names in the local language (e.g. `Беларусь`, `Republica Moldova`, `المغرب`). `gen_tips.py` has a `CTRY_NORM` dict that maps these to English. The same dict is imported by `build.py` for the TIPS_RECENT section on `index.html`.

### City names

`city_merge.yaml` (same as the checkins pipeline) is applied to `tip.city` → `tip.nci` (normalised city).

---

## tips.html Features

- **Country tabs** — horizontally scrollable with ◀/▶ arrow buttons
- **City tabs** — toggle per country
- **Map** — all tipped venues plotted on a Leaflet map
- **Closed venue badge** — red `CLOSED` pill next to venue name
- **Client-side filtering** — `TABS_DATA` JS constant `{country: {total, cities: [[city, count], …]}}`

---

## Syncing Venue Metadata

After a full check-in re-fetch, `sync_venue_changes.py` diffs the old and new `checkins.csv` and patches matching `tips.json` entries with updated venue metadata (name, city, country, lat/lng, category):

```bash
python scripts/sync_venue_changes.py --old data/checkins_old.csv --new data/checkins.csv --tips data/tips.json
python scripts/sync_venue_changes.py ... --dry-run   # preview only
```
