# Astro-Seek Birth Chart Calculator — Reverse-Engineered SKILL.md

> Reverse-engineered from https://horoscopes.astro-seek.com/birth-chart-horoscope-online

---

## Overview

Astro-Seek is a free online birth chart (natal horoscope) calculator. It accepts birth data
via a URL-encoded GET form and renders an interactive SVG wheel chart, planet/house tables,
aspect grid, and interpretive text.

The site is built in PHP and uses a Czech-language internal variable naming convention
(e.g. `narozeni` = "born", `hodina` = "hour", `minuta` = "minute", `mesto` = "city").

---

## Base URL

```
https://horoscopes.astro-seek.com/birth-chart-horoscope-online
```

All parameters are appended as a query string via GET.

---

## URL Parameters — Complete Reference

### Required: Date & Time of Birth

| Parameter          | Type    | Description                                 | Example     |
|--------------------|---------|---------------------------------------------|-------------|
| `narozeni_den`     | integer | Day of birth (1–31)                         | `15`        |
| `narozeni_mesic`   | integer | Month of birth (1–12)                       | `6`         |
| `narozeni_rok`     | integer | Year of birth (4-digit)                     | `1990`      |
| `narozeni_hodina`  | integer | Hour of birth, 24h format (0–23)            | `14`        |
| `narozeni_minuta`  | integer | Minute of birth (0–59)                      | `30`        |

### Required: Location of Birth

| Parameter                   | Type   | Description                                          | Example              |
|-----------------------------|--------|------------------------------------------------------|----------------------|
| `narozeni_mesto_hidden`     | string | City name (URL-encoded, used for display)            | `New+York`           |
| `narozeni_stat_hidden`      | string | Country code (ISO 2-letter)                          | `US`                 |
| `narozeni_mesto_lat`        | float  | Latitude in decimal degrees (positive = N)           | `40.7128`            |
| `narozeni_mesto_lng`        | float  | Longitude in decimal degrees (negative = W)          | `-74.0060`           |
| `narozeni_mesto_timezone`   | string | IANA timezone string (URL-encoded)                   | `America%2FNew_York` |

> ⚠️ **Always use decimal coordinates**, not degree notation (e.g. `40.7128` not `40°42'N`).
> Coordinates are more reliable than city name alone — "St. Louis" can resolve to Senegal.

### Optional: Display & Chart Settings

| Parameter           | Type   | Description                                                  | Default     |
|---------------------|--------|--------------------------------------------------------------|-------------|
| `house_sys`         | string | House system code (see table below)                          | `P` (Placidus) |
| `zodiac`            | integer | `0` = symbols+names, `1` = glyphs-only mode               | `0`         |
| `narozeni_jmeno`    | string | Person's name (URL-encoded, shown on chart header)           | (empty)     |
| `planets_asp`       | string | Aspect orb preset (`1`=tight, `2`=medium, `3`=wide)         | `2`         |

### House System Codes (`house_sys`)

| Code | House System     |
|------|-----------------|
| `P`  | Placidus         |
| `K`  | Koch             |
| `O`  | Porphyry         |
| `R`  | Regiomontanus    |
| `C`  | Campanus         |
| `A`  | Equal (ASC)      |
| `W`  | Whole Sign       |
| `X`  | Axial Rotation   |
| `H`  | Horizon / Azimuth|
| `T`  | Topocentric      |
| `B`  | Alcabitius       |
| `M`  | Morinus          |

---

## Example — Complete Birth Chart URL

**Birth data:** Jane Doe, June 15 1990, 2:30 PM, New York City, USA

```
https://horoscopes.astro-seek.com/birth-chart-horoscope-online?narozeni_jmeno=Jane+Doe&narozeni_den=15&narozeni_mesic=6&narozeni_rok=1990&narozeni_hodina=14&narozeni_minuta=30&narozeni_mesto_hidden=New+York&narozeni_stat_hidden=US&narozeni_mesto_lat=40.7128&narozeni_mesto_lng=-74.0060&narozeni_mesto_timezone=America%2FNew_York&house_sys=P
```

---

## Synastry / Compatibility Chart (Two People)

For two-person charts (synastry, composite), the second person's parameters use the `_2` suffix
or `n2`/`d2` shorthand depending on the specific calculator endpoint.

**Synastry URL base:**
```
https://horoscopes.astro-seek.com/synastry-horoscope-online
```

| Parameter              | Person 1         | Person 2         |
|------------------------|------------------|------------------|
| Name                   | `narozeni_jmeno` | `narozeni_jmeno2`|
| Day                    | `narozeni_den`   | `narozeni_den2`  |
| Month                  | `narozeni_mesic` | `narozeni_mesic2`|
| Year                   | `narozeni_rok`   | `narozeni_rok2`  |
| Hour                   | `narozeni_hodina`| `narozeni_hodina2`|
| Minute                 | `narozeni_minuta`| `narozeni_minuta2`|
| City name              | `narozeni_mesto_hidden` | `narozeni_mesto_hidden2` |
| Latitude               | `narozeni_mesto_lat` | `narozeni_mesto_lat2` |
| Longitude              | `narozeni_mesto_lng` | `narozeni_mesto_lng2` |
| Timezone               | `narozeni_mesto_timezone` | `narozeni_mesto_timezone2` |

---

## Other Calculator Endpoints (Same Parameter Pattern)

| Tool                        | URL slug                                    |
|-----------------------------|---------------------------------------------|
| Birth chart (main)          | `/birth-chart-horoscope-online`             |
| Sidereal / Vedic chart      | `/sidereal-astrology-chart-calculator`      |
| Traditional / Hellenistic   | `/traditional-astrology`                    |
| Solar return                | `/solar-return-chart-horoscope-online`      |
| Transit chart               | `/transit-chart-horoscope-online`           |
| Synastry compatibility      | `/synastry-horoscope-online`                |
| Composite chart             | `/composite-chart-astrology-online`         |
| Custom chart layout         | `/natal-chart-online-custom-graphic-layout-calculator` |
| Dominant planet             | `/dominant-planet-astrology-online`         |
| Moon sign calculator        | `/moon-sign-astrology-calculator`           |

---

## Output — What the Page Returns

The calculator renders:

1. **SVG Birth Chart Wheel** — Zodiac wheel with planet glyphs, aspect lines, house divisions
2. **Planet Positions Table** — Each planet's sign, degree°minute', retrograde status (℞), house placement
3. **House Cusps Table** — Degree of each of the 12 house cusps
4. **Aspect Grid** — Major/minor aspects between all planets (conjunction, opposition, trine, square, sextile, etc.)
5. **Element/Modality Summary** — Fire/Earth/Air/Water and Cardinal/Fixed/Mutable tallies
6. **Dominant Planets/Signs** — Weighted scoring summary
7. **Interpretive Text** — Short written delineations for Sun/Moon/ASC and aspects (on full chart pages)

---

## Coordinate Lookup Helper

If you only have a city name, you can get coordinates from:
- **Google Maps** → right-click on city → coordinates shown
- **GeoNames API** (free): `https://api.geonames.org/searchJSON?q=CITY&country=CC&maxRows=1&username=demo`
- **OpenStreetMap Nominatim**: `https://nominatim.openstreetmap.org/search?q=CITY,COUNTRY&format=json`

IANA timezone strings can be derived from the coordinates using:
- **TimeZoneDB API**: `https://api.timezonedb.com/v2.1/get-time-zone?key=KEY&format=json&by=position&lat=LAT&lng=LNG`
- Or a bundled timezone lookup library (e.g. `luxon`, `moment-timezone`, `tzwhere`)

---

## URL Builder Function (JavaScript)

```javascript
function buildAstroSeekURL({
  name = '',
  day,         // 1-31
  month,       // 1-12
  year,        // e.g. 1990
  hour = 12,   // 0-23
  minute = 0,  // 0-59
  city,        // display name
  countryCode, // ISO 2-letter
  lat,         // decimal, e.g. 40.7128
  lng,         // decimal, e.g. -74.0060
  timezone,    // IANA string, e.g. 'America/New_York'
  houseSystem = 'P',
  glyphsOnly = false,
} = {}) {
  const base = 'https://horoscopes.astro-seek.com/birth-chart-horoscope-online';
  const params = new URLSearchParams({
    narozeni_jmeno: name,
    narozeni_den: day,
    narozeni_mesic: month,
    narozeni_rok: year,
    narozeni_hodina: hour,
    narozeni_minuta: minute,
    narozeni_mesto_hidden: city,
    narozeni_stat_hidden: countryCode,
    narozeni_mesto_lat: lat,
    narozeni_mesto_lng: lng,
    narozeni_mesto_timezone: timezone,
    house_sys: houseSystem,
    zodiac: glyphsOnly ? '1' : '0',
  });
  return `${base}?${params.toString()}`;
}

// Example usage:
const url = buildAstroSeekURL({
  name: 'Jane Doe',
  day: 15, month: 6, year: 1990,
  hour: 14, minute: 30,
  city: 'New York',
  countryCode: 'US',
  lat: 40.7128,
  lng: -74.0060,
  timezone: 'America/New_York',
  houseSystem: 'P',
});
console.log(url);
```

---

## URL Builder Function (Python)

```python
from urllib.parse import urlencode

def build_astro_seek_url(
    day, month, year,
    hour=12, minute=0,
    city='', country_code='',
    lat=0.0, lng=0.0,
    timezone='UTC',
    name='',
    house_system='P',
    glyphs_only=False,
):
    base = 'https://horoscopes.astro-seek.com/birth-chart-horoscope-online'
    params = {
        'narozeni_jmeno': name,
        'narozeni_den': day,
        'narozeni_mesic': month,
        'narozeni_rok': year,
        'narozeni_hodina': hour,
        'narozeni_minuta': minute,
        'narozeni_mesto_hidden': city,
        'narozeni_stat_hidden': country_code,
        'narozeni_mesto_lat': lat,
        'narozeni_mesto_lng': lng,
        'narozeni_mesto_timezone': timezone,
        'house_sys': house_system,
        'zodiac': '1' if glyphs_only else '0',
    }
    return f"{base}?{urlencode(params)}"

# Example:
url = build_astro_seek_url(
    day=15, month=6, year=1990,
    hour=14, minute=30,
    city='New York', country_code='US',
    lat=40.7128, lng=-74.0060,
    timezone='America/New_York',
    name='Jane Doe',
)
print(url)
```

---

## Gotchas & Edge Cases

| Issue | Cause | Fix |
|-------|-------|-----|
| Wrong city resolved | Ambiguous city name | Always pass lat/lng coordinates explicitly |
| Wrong timezone offset | DST not accounted for | Use IANA timezone string, not UTC offset |
| Chart shows "unknown time" | Missing `narozeni_hodina`/`narozeni_minuta` | Always include both, even if `0` |
| Planets in wrong houses | Wrong house system | Confirm `house_sys` matches the tradition you want |
| Negative longitude for West | Americas, etc. | Longitudes west of prime meridian are negative (e.g. `-74.006`) |
| URL too long for some tools | Many params + long name | Keep name short or omit; all other params are small |

---

## Notes on the Calculation Engine

- Astro-Seek uses **Swiss Ephemeris** (same as astro.com) for planet positions
- Default zodiac is **Tropical** (Western); sidereal is available at a separate endpoint
- The page renders server-side — there is no public JSON/REST API exposed
- Scraping the output HTML is possible but the site may rate-limit or block bots
- For programmatic chart data, consider using the **Swiss Ephemeris** library directly
  (`pyswisseph` in Python, `sweph` in Node.js) or the **AstrologyAPI.com** REST service

---

## Related Free Ephemeris Libraries (for Local Calculation)

| Library          | Language   | Notes                                   |
|------------------|------------|-----------------------------------------|
| `pyswisseph`     | Python     | Python bindings for Swiss Ephemeris     |
| `sweph`          | Node.js    | Node bindings for Swiss Ephemeris       |
| `astropy`        | Python     | General astronomy; less astrology-specific |
| `kerykeion`      | Python     | High-level natal chart library using SE |
| `AstroChart.js`  | JavaScript | SVG wheel rendering (no ephemeris calc) |

---

*Skill reverse-engineered from https://horoscopes.astro-seek.com/birth-chart-horoscope-online*
*Last updated: March 2026*
