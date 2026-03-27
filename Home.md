# Foursquare Check-in Dashboard

A self-updating personal dashboard for your Foursquare/Swarm check-in history — fully static, pre-built HTML committed to git and deployed via Cloudflare Pages.

---

## Features

- **Heatmap + dot map + country flag map** — every check-in on a world map
- **Charts** — by year, month, hour of day, day of week
- **GitHub-style activity heatmap** — see check-in streaks at a glance
- **Travel timeline (Gantt)** — all trips on a single scrollable timeline
- **Trip journal** — per-trip pages with map, category breakdown, and stats
- **Searchable cities & venues** — find any place instantly
- **Category Explorer** — browse check-ins by category group, with Foursquare venue links
- **Recent check-ins feed** — last 30 with historical weather
- **Tips page** — country/city tab filtering, map, closed-venue detection
- **Companions page** — who you check in with most
- **World Cities explorer** — all visited cities on a world map

---

## Wiki Pages

| Page | Description |
|------|-------------|
| [[Setup]] | Get running locally in ~10 minutes |
| [[Architecture]] | Data flow, scripts, template system |
| [[Configuration]] | All config files explained |
| [[Trip-Detection]] | How trips are detected and extended |
| [[Tips-Pipeline]] | Fetching, sweeping, and displaying tips |
| [[Deployment]] | Cloudflare Pages, Netlify, GitHub Actions |
| [[Roadmap]] | Planned features and known issues |

---

## Quick Start

```bash
pip install requests pyyaml timezonefinder
export FOURSQUARE_TOKEN=your_token_here
python scripts/fetch_checkins.py --token "$FOURSQUARE_TOKEN" --csv data/checkins.csv
python scripts/build.py --input data/checkins.csv --config-dir config --output-dir .
python -m http.server 8000
# open http://localhost:8000
```
