# Setup

## Prerequisites

- Python 3.9+ (3.12 recommended — Windows Store Python 3.14 lacks PyYAML)
- A Foursquare / Swarm account with check-in history
- A Foursquare API token (OAuth or personal)

## Install Dependencies

```bash
pip install requests pyyaml timezonefinder
```

## Get Your Foursquare Token

1. Go to [foursquare.com/developers](https://foursquare.com/developers)
2. Create an app and generate a **User token** (OAuth)
3. Store it as an environment variable:

```bash
export FOURSQUARE_TOKEN=your_token_here   # Linux/macOS
set FOURSQUARE_TOKEN=your_token_here      # Windows CMD
$env:FOURSQUARE_TOKEN="your_token_here"   # PowerShell
```

## Fetch Your Check-ins

```bash
# First run — full fetch
python scripts/fetch_checkins.py --full --token "$FOURSQUARE_TOKEN" --csv data/checkins.csv

# Subsequent runs — incremental (new check-ins only)
python scripts/fetch_checkins.py --token "$FOURSQUARE_TOKEN" --csv data/checkins.csv
```

## Build the Dashboard

```bash
python scripts/build.py --input data/checkins.csv --config-dir config --output-dir .
```

On Windows with Python 3.12:
```bash
/c/Users/<you>/AppData/Local/Programs/Python/Python312/python.exe scripts/build.py --input data/checkins.csv --config-dir config --output-dir .
```

## Preview Locally

```bash
python -m http.server 8000
# open http://localhost:8000
```

## Fetch Tips (optional)

```bash
# Incremental
python scripts/fetch_tips.py --token "$FOURSQUARE_TOKEN" --out data/tips.json

# Full re-fetch + sweep for closed-venue tips
python scripts/fetch_tips.py --full --sweep --token "$FOURSQUARE_TOKEN" --out data/tips.json --csv data/checkins.csv
```

## Data Files

`data/checkins.csv` and `data/tips.json` are **not committed** to the public repo. Keep them in a private repository or local directory and point the scripts at them via `--csv` and `--out` flags.
