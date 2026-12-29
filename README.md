# EUDR GeoJSON Validator

A free, browser-only validator for GeoJSON files of production plots under the EU Deforestation Regulation (Regulation (EU) 2023/1115, Article 2(28) and Article 9(1)(d)). Open `index.html` in any modern browser, drop in a `.geojson` or `.json` file, and see per feature whether it passes, gets a warning or has an error. Nothing is uploaded, stored or sent. The file works offline.

## Why this exists

Due diligence statements need geolocation of the plots where commodities were produced. Files are often rejected for simple reasons: a LineString instead of a polygon, a ring that is not closed, a self-intersection, coordinates in the wrong order, or a point used for a plot above 4 hectares. This tool shows those problems before you submit.

Deadlines: the EUDR applies from 30 December 2026. For micro and small operators established by 31 December 2024 it applies from 30 June 2027, except for products covered by the annex of the former EU Timber Regulation.

## Quick start

1. Download or clone this repository.
2. Open `index.html` in Chrome, Edge, Firefox or Safari.
3. Drop a file on the page, choose a file, or paste GeoJSON text.
4. No file at hand? Click **Valid EUDR Sample** or **Sample with EUDR Errors**.
5. Click **Download CSV Validation Report** to save the findings per feature.

For cattle, set **Commodity in this file** to cattle. Geolocation for cattle refers to the establishments where the cattle were kept, so a point above 4 ha is shown as a warning instead of an error.

## What it checks

| Area | Check |
|---|---|
| Structure and geometry | Valid JSON, a FeatureCollection or Feature, and geometry types Point, Polygon and MultiPolygon. LineString, MultiLineString, MultiPoint and GeometryCollection are flagged as errors. |
| WGS84 coordinates | Longitude between -180 and 180 and latitude between -90 and 90, in [longitude, latitude] order. Likely swapped latitude and longitude, missing values and elevation (Z) values are reported. |
| Six decimal places | Article 2(28) describes geolocation with at least six decimal digits. Positions with fewer decimals get a warning, because JSON drops trailing zeros. |
| Polygon rings | Each ring must be closed (first position equals last), have at least 4 positions and must not cross itself. Polygons with holes are rejected by the EUDR Information System. |
| Area and the 4 hectare rule | Polygon area is calculated on the WGS84 ellipsoid in hectares. Plots larger than 4 ha for commodities other than cattle must be polygons, so a point with an area above 4 ha is an error. |
| Properties | ProducerName, ProducerCountry (ISO 3166-1 alpha-2), ProductionPlace and Area. Area must be a number, and property names are case-sensitive in the EUDR Information System. |

## Files

| File | Contents |
|---|---|
| `index.html` | The validator. One file, no dependencies, no build step. |
| `samples/valid-eudr-sample.geojson` | Valid example with a coffee polygon above 4 ha, a cocoa point below 4 ha, a rubber MultiPolygon and a small cocoa polygon. |
| `samples/invalid-eudr-sample.geojson` | Example with typical errors: LineString, open ring, self-intersection, point above 4 ha, low precision, swapped coordinates, polygon with a hole and elevation values. |
| `LICENSE` | MIT License. |

The page header links to pages on klaarkracht.nl. Those links need an internet connection; the validation itself does not.

## Online version

The same validator runs online at:
https://klaarkracht.nl/check/eudr-geojson-validator/?utm_source=github&utm_medium=listing

## Limits

This tool checks file structure and geometry. It does not check whether a plot was deforested after 31 December 2020, and a pass is not an approval by the EUDR Information System or a competent authority. Practical guidance, not legal advice. Always check the consolidated text of Regulation (EU) 2023/1115 and the current specifications of the EUDR Information System.

## License

MIT, see [LICENSE](LICENSE). Made by KlaarKracht. Contact: info@klaarkracht.nl
