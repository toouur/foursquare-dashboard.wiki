# Configuration

All config files live in the `config/` directory.

---

## settings.yaml

Core dashboard settings:

```yaml
home_city: "Your City"   # used for trip detection
min_checkins: 3          # minimum check-ins to count as a trip
```

---

## city_merge.yaml

Bulk normalisation of raw Foursquare city strings to canonical names.

Use this for:
- Cyrillic / transliterated city name variants
- District names that should map to the main city
- Multiple spellings of the same place

```yaml
"Минск": "Minsk"
"Мінск": "Minsk"
"Brest-Litovsk": "Brest"
```

---

## city_fixes.json

Per-check-in city overrides, keyed by **Unix timestamp string**. Highest priority — wins over `city_merge.yaml`.

```json
{
  "1609459200": "Minsk",
  "1612137600": "Brest"
}
```

Use this when a specific check-in was incorrectly geocoded by Foursquare.

---

## country_fixes.json

Per-check-in country overrides, same format as `city_fixes.json`:

```json
{
  "1609459200": "Belarus"
}
```

---

## categories.json

Two-level grouping of raw Foursquare category strings:

```
raw category → category_groups → explorer_groups
```

Controls how check-ins appear in the Category Explorer.

---

## Trip Config Files

All five trip config files use `_name_ts` as their key — the Unix timestamp of the **first check-in in the extended trip**, evaluated after all extension passes but before the bicycle departure extension. See [[Trip-Detection]] for full details.

### trip_names.json

Override the auto-generated trip name:

```json
{
  "1609459200": "New Year in Warsaw ✈️"
}
```

Supported emoji suffixes: ✈️ 🚂 🚌 🚗 ⛺ 🛁

### trip_tags.json

Add tags to a trip (currently used for bicycle trip detection):

```json
{
  "1609459200": ["bicycle"]
}
```

### trip_exclude.json

Exclude a trip entirely from the dashboard:

```json
[1609459200, 1612137600]
```

### trip_end_overrides.json

Force a trip to end at a specific timestamp. Key = `ext_start_ts`:

```json
{
  "1609459200": 1609545600
}
```

### trip_start_overrides.json

Force a trip to start at an earlier timestamp. Key = `ext_start_ts`, value = timestamp to prepend from:

```json
{
  "1609459200": 1609372800
}
```

> **Note:** After applying a start override, `_name_ts` shifts to the new first row's timestamp. Update keys in `trip_names.json` and `trip_tags.json` accordingly.

---

## Timezone Handling

`metrics.py` has a `_COUNTRY_TZ` dict mapping country names to IANA timezone IDs. This overrides lat/lng-based lookup (`timezonefinder`) and is required for countries that don't observe DST (e.g. Belarus → `Europe/Minsk` = UTC+3 year-round).
