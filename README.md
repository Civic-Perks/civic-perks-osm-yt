# Mayotte — OpenStreetMap places and cities

The named places and the cities of **Mayotte** (YT), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 11,224 places in 1 part(s) of this repository
- 223 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **0 cities**, **16 towns** and 207 smaller settlements, 223 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Acoua | town | -12.7243 | 45.0589 |
| Bandraboua | town | -12.7045 | 45.1222 |
| Bandrélé | town | -12.9123 | 45.1939 |
| Bouéni | town | -12.9107 | 45.0801 |
| Chiconi | town | -12.8323 | 45.1150 |
| Dzaoudzi | town | -12.7821 | 45.2557 |
| Kani-Kéli | town | -12.9565 | 45.1053 |
| Kawéni | town | -12.7727 | 45.2248 |
| Koungou | town | -12.7357 | 45.2067 |
| M'Tsangamouji | town | -12.7602 | 45.0877 |
| Majicavo-Koropa | town | -12.7442 | 45.2191 |
| Mamoudzou | town | -12.7804 | 45.2280 |
| Ouangani | town | -12.8498 | 45.1399 |
| Pamandzi | town | -12.7983 | 45.2747 |
| Sada | town | -12.8518 | 45.0993 |
| Tsingoni | town | -12.7897 | 45.1038 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
