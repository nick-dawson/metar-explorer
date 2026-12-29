# METAR Explorer

A one-page METAR viewer for US stations. No build step, no API key, no server.

## Use it

- Type a **city and state** (`Arvada, CO`) for the nearest METAR.
- Type an **ICAO** (`KBJC`) for that exact station.
- If a station has no METAR in the last 3 hours, the page moves to the next closest one and tells you.
- Links work: add `?q=KBJC` or `?q=Arvada, CO` to the page address.

## What it shows

- Latest conditions, with temperature and altimeter change from the same time yesterday
- 24-hour temperature, dewpoint, altimeter and wind, with the day before drawn in gray for temperature and altimeter
- 6-hour ceiling plot with flight category
- TAF, if the station has one
- Raw METARs and a decoded table for the last 24 hours

## Put it on GitHub Pages

1. Create a repo named `metar-explorer` and add `index.html` and this file.
2. Go to **Settings > Pages**. Under **Source**, pick **Deploy from a branch**, then `main` and `/ (root)`.
3. The page appears at `https://YOUR-USERNAME.github.io/metar-explorer/` after a minute or two.

## Notes

- Ceiling is the lowest BKN, OVC or VV layer.
- Values are decoded from the raw METAR text. The 5-minute ASOS records in the NWS feed are skipped because they carry no METAR text.
- The NWS API can run behind. The page shows the age of the latest report.
- `STALE_H` and `MAX_TRIES` near the top of the script set how old is too old and how many stations to try.

## Data

- METARs, TAFs and nearest stations: [National Weather Service API](https://www.weather.gov/documentation/services-web-api)
- City search: [Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api), free for non-commercial use, based on GeoNames (CC BY 4.0)

Not for flight planning.
