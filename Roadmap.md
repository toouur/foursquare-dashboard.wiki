# Roadmap

## In Progress

- [ ] Ongoing data quality fixes (city/country remapping via city_fixes.json / country_fixes.json)
- [ ] Additional companion flag overrides as new companions appear in check-in data

---

## Planned Features

### Dashboard
- [ ] **Per-year stats page** — dedicated breakdown for each year (top cities, venues, companions, categories)
- [ ] **Country detail pages** — click a country flag → see all check-ins, cities, venues for that country
- [ ] **Streak tracker** — longest consecutive-day check-in streak, current streak
- [ ] **Distance travelled** — estimate total km/miles from check-in geo sequence

### Trips
- [ ] **Photo attachments** — attach photos to trips displayed in the trip journal
- [ ] **Trip comparison** — side-by-side stats for two trips
- [ ] **Trip export** — download a trip as GPX or GeoJSON

### Tips
- [ ] **Tips map clustering** — cluster markers at low zoom levels
- [ ] **Tips full-text search** — search across tip content

### Venues
- [ ] **Venue detail page** — all check-ins at a single venue on a timeline

### Data
- [ ] **Automatic closed-venue detection** — flag venues disappearing from the API without a manual sweep
- [ ] **Category mapping UI** — simple tool to map unmapped Foursquare category strings to explorer groups

### Infrastructure
- [ ] **Mobile-friendly layout** — responsive design across all pages for small screens
- [ ] **Incremental HTML rebuild** — only regenerate pages that changed (faster CI)
- [ ] **Last-updated timestamp** — show build time on dashboard footer

---

## Known Issues

- Foursquare API silently omits tips on closed/deleted venues — mitigated by `--sweep` but not 100% complete
- Foursquare API caps offset-based full fetch at ~2,500 rows — CI uses timestamp-walking to avoid this
- Sporadic HTTP 500 near certain `beforeTimestamp` values — mitigated by 120-retry nudge logic in `fetch_checkins.py`
- Windows Store Python 3.14 lacks PyYAML — use Python 3.12 explicitly on Windows

---

## Completed

- [x] Heatmap + dot map + country flag map
- [x] Year / month / hour / day-of-week charts + GitHub-style activity heatmap
- [x] Trip detection with 8-pass transport hub extension algorithm
- [x] Gantt timeline for all trips
- [x] Tips pipeline: incremental fetch, venue sweep, closed-venue detection
- [x] Companions page with country flags and Foursquare profile links
- [x] Category Explorer with Foursquare venue links
- [x] World Cities explorer
- [x] Data quality tracking (duplicate_checkins.csv, checkins_anomalies.json)
- [x] Cloudflare Worker for near-instant check-in deploys (~4–5 min latency)
- [x] Venue metadata sync between checkins.csv and tips.json
