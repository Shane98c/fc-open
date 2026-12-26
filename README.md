# fc-open

Open databases behind [Flyover Country](https://flyovercountry.app). All are published under
the [Open Database License (ODbL) 1.0](LICENSE) except the mountain ranges, which are under
[CC BY-SA 4.0](LICENSE-CC-BY-SA-4.0). The files are attached to this repo's
[releases](../../releases), one release per dataset version.

## Route paths

`route_paths.parquet`: the paths airliners fly between two airports, as a centerline and a
band around it, for more than 13,000 airport pairs. Flyover Country uses the rows marked `served`.

Contains information from [ADSB.lol](https://adsb.lol), made available under the Open
Database License (ODbL). Built from a rolling window of ADSB.lol's daily `globe_history`
archives, filled over oceans from filed flight plans, oceanic position reports and North
Atlantic track messages. Airport coordinates are from
[vrs-standing-data](https://github.com/vradarserver/standing-data) (CC0).

One row per unordered pair. `pair_undirected` is `A|B` in IATA order, and every profile runs
from A (`a_lonlat`, `icao[0]`) to B (`b_lonlat`, `icao[1]`):

| Column | Meaning |
|---|---|
| `center_km`, `lo_km`, `hi_km` | 65 cross-track offsets in km at evenly spaced points along the A→B great circle; positive is left of travel from A to B. `lo_km` and `hi_km` are the `band_q` and `1 − band_q` quantiles of flown tracks at each point |
| `center_fwd_km`, `center_rev_km` | Per-direction centerlines, where served |
| `n_flights`, `n_fwd`, `n_rev`, `n_days` | Flights and days in the window |
| `window_start`, `window_end`, `end` | The window the row was fitted on, and the run date |
| `cfull_gc`, `cfull_env` | Share of held-out flights fully inside a great-circle corridor and inside this one |
| `center_err_km`, `gc_err_km` | Median distance of held-out flights from this centerline and from the great circle |
| `modelled_frac`, `planned_frac` | Share of the route filled in where no flight was seen, and share standing in from filed routes |
| `packs_gc`, `packs_env` | Map tiles an offline save needs for each corridor |
| `served`, `refused` | Whether the app uses the row, and why not |

## Usual flights

`usual_flights.parquet`: the passenger flights that usually run between two airports, seen on
at least 2 days of a 28-day window. The 2026-12-22 release has 92,249 flights between 21,365
airport pairs, counting each direction separately. Flyover Country uses it to suggest flight
numbers.

Contains information from [ADSB.lol](https://adsb.lol), made available under the Open
Database License (ODbL). Built from
[adsb-geoparquet](https://github.com/Shane98c/adsb-geoparquet), the daily flights in
ADSB.lol's archive. These are flights as observed, not an airline schedule, and flights
outside receiver coverage can be missing. Cargo, military and privacy-listed aircraft are
left out.

One row per airport pair, direction and flight number:

| Column | Meaning |
|---|---|
| `from_airport`, `to_airport` | IATA codes |
| `flight_number` | The number the flight is sold under |
| `operator_flight_number` | For a regional flight sold under another airline's code, the number under its operator's own code. Otherwise empty |
| `callsign` | The callsign seen most often |
| `airline` | The airline operating the flight |
| `departs_local` | Median departure time, in the departure airport's time zone |
| `weekdays` | Days of the week it was seen, 1 for Monday to 7 for Sunday |
| `days_seen`, `last_seen` | Days it was seen in the window, and the latest, by local date |
| `window_start`, `window_end` | The window, as UTC days |

Airline names are from [vrs-standing-data](https://github.com/vradarserver/standing-data)
(CC0). US regional flights are matched to the airline that sells them with the Bureau of
Transportation Statistics' on-time performance data (public domain).

## Waterbodies

`waterbodies.parquet`: lakes, rivers, seas and bays matched to their Wikipedia articles,
8,214 features with GeoParquet geometry.

Geometry © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL, with
[Natural Earth](https://www.naturalearthdata.com) 1:10m (public domain) where OpenStreetMap
draws no shape (`geometry_source = 'ne'`). Article titles and short descriptions are from
English Wikipedia (CC BY-SA 4.0), identifiers from Wikidata (CC0), and image links point to
Wikimedia Commons files under their own licenses.

## Landscape shapes

`landscape_shapes.parquet`: outlines of 21,228 wide natural places matched to their Wikipedia
articles, with GeoParquet geometry: parks, reserves and forests, islands, lakes and bays not
in Waterbodies, glaciers, reefs, and landforms such as mountains, valleys and craters. Each
is at least 2 km across. Outlines are simplified to about 100 m, some more coarsely, and
very small pieces are dropped.

| Column | Meaning |
|---|---|
| `page_id`, `wiki_title`, `wiki_url` | The English Wikipedia article |
| `kind` | Park, forest, isle, waterbody, bay, glacier, mountain and so on |
| `source` | Where the outline comes from: `osm`, `physiographic`, `marine_regions`, `geography_regions` or `ecoregions` |
| `osm_source` | The OpenStreetMap object, or objects, the outline comes from. Empty for the other sources |
| `rep_lon`, `rep_lat` | A point inside the outline |
| `extent_km`, `area_km2`, `pieces` | Width, area and number of separate parts |
| `simplify_deg` | How far the outline was simplified, in degrees |

Geometry © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL, for
21,134 places. The other 94 have no outline in OpenStreetMap and use:

- `physiographic` (38): Fenneman and Johnson 1946, US Geological Survey, and Bostock 1970,
  which contains information licensed under the
  [Open Government Licence – Canada](https://open.canada.ca/en/open-government-licence-canada)
- `marine_regions` (35) and `geography_regions` (16): [Natural Earth](https://www.naturalearthdata.com), public domain
- `ecoregions` (5): [RESOLVE Ecoregions 2017](https://ecoregions.appspot.com), CC BY 4.0

Article titles and short descriptions are from English Wikipedia (CC BY-SA 4.0), identifiers
from Wikidata (CC0), and image links point to Wikimedia Commons files under their own
licenses.

## Mountain ranges

`mountain_ranges.parquet`: outlines of 1,432 mountain ranges matched to their Wikipedia
articles, with the same columns as the landscape shapes. `source` is `gmba` on every row.

Adapted from the [GMBA Mountain Inventory v2](https://www.earthenv.org/mountains), and
licensed under [CC BY-SA 4.0](LICENSE-CC-BY-SA-4.0). Changes from the original: ranges were
matched to articles, outlines were simplified to about 400 m, and very small
pieces were dropped. Please cite the inventory:

> Snethlage, M.A., Geschke, J., Spehn, E.M., Ranipeta, A., Yoccoz, N.G., Körner, Ch., Jetz, W.,
> Fischer, M. & Urbach, D. GMBA Mountain Inventory v2. GMBA-EarthEnv (2022).
> [doi:10.48601/earthenv-t9k2-1407](https://doi.org/10.48601/earthenv-t9k2-1407)

GMBA divides all rugged ground into units, so an outline can take in lower country around its
range. Outlines more than twice as wide as the length given by the article or Wikidata were
left out. Most ranges have no such length to check against.

## License

`mountain_ranges.parquet` is licensed under [CC BY-SA 4.0](LICENSE-CC-BY-SA-4.0), and the
other databases under the [ODbL 1.0](LICENSE). Individual contents keep the
licenses named above.
