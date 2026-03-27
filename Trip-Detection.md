# Trip Detection

Trips are consecutive sequences of check-ins outside `home_city`. After the raw sequence is found, eight extension passes are applied in order.

---

## Extension Pass Order

### 1. Transport Hub Departure (backward scan)

Scans backward from the first non-home check-in through home-city and blank-city rows within 24h.

Finds the **earliest** transport hub — chaining multiple different hubs (e.g. Bus Station → Airport) up to 3h apart:

- `Rail Station`, `Train Station`, `Airport`, `Light Rail Station`
- `Bus Station`, `Bus Terminal`, `Ferry Terminal`

Same venue repeated: keeps only the later occurrence. Respects `prev_end_idx` (won't scan into the previous trip's arrival rows).

### 2. Same-Day Departure (if no hub found)

Scans backward on the same UTC day as trip start through home-city and blank-city rows:

| Category | Strategy |
|----------|----------|
| `Transportation Service`, `Bus Line`, `Parking` | Find **earliest** (keep scanning) |
| `Fuel Station` | Find **nearest** (stop at first) |

Gap filter: if chosen departure is >4h before trip start, treated as previous-day activity and discarded.

### 3. Arrival Hub Scan (forward scan)

Scans forward up to 24h after the last trip check-in through all rows (including intermediate non-home cities — e.g. fuel stops on return leg).

Finds the **nearest** (first) home-city transport hub and includes all rows up to it.

### 4. Neighborhood Arrival Fallback

If no transport hub found on arrival, looks for a `Neighborhood` check-in in home city within 24h.

Aborts if `Home (private)` is found first. Also stops at any non-home, non-blank city.

### 5. Home Arrival Extension

Scans forward from the current trip end looking for a `Home (private)` check-in in home_city.

- Window: **5h** if an arrival hub was found, **12h** otherwise
- Stops at: non-home non-blank city (unless roadside: `Fuel Station`, `Gas Station`, `Rest Stop`, `Truck Stop`, `Road`, `Highway`), or a nightlife category (bar, pub, etc.), or the time cap

### 6. Forced End Override (`trip_end_overrides.json`)

Key = `ext_start_ts`. Value = timestamp to extend to.

### 7. Forced Start Override (`trip_start_overrides.json`)

Key = `ext_start_ts`. Value = earlier timestamp to prepend from.

> **`_name_ts` is recorded here** (= `int(ext[0]["date"])`) — used as key in `trip_names.json` and `trip_tags.json`.

### 8. Bicycle Departure Extension

For trips where `trip_tags[_name_ts]` contains `"bicycle"`:

- Scans backward up to 4h from trip start through home-city rows (blank-city rows skipped)
- Finds the **earliest** row with a bicycle passthrough category as anchor
- Includes all rows from anchor to trip start (including non-passthrough intermediates)

**Bicycle passthrough categories:** `Sports and Recreation`, `Road`, `Bridge`, `River`, `Lake`, `Waterfall`, `Park`, `Trail`, `Bike Trail`, `Other Great Outdoors`, `Beach`, `Reservoir`, `Bike Rental`

---

## `_name_ts` Key

The key used across all five trip config files.

`_name_ts` = `int(ext[0]["date"])` — the Unix timestamp of the **first check-in in the extended trip**, evaluated after passes 1–7 but **before** the bicycle extension (pass 8).

If a `trip_start_override` prepends earlier rows, `_name_ts` shifts to the new first row's timestamp. Update keys in `trip_names.json` and `trip_tags.json` accordingly.

---

## Debugging Tips

Run the build and inspect `trips.html` — trip start/end timestamps are visible in the Gantt timeline. Use those timestamps as keys when adding config overrides.

To dump all raw category strings seen in your data:
```bash
python scripts/build.py --input data/checkins.csv --config-dir config --output-dir . --cat-list
```
