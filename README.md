# Guinea-Bissau — OpenStreetMap places and cities

The named places and the cities of **Guinea-Bissau** (GW), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 2,237 places in 1 part(s) of this repository
- 1,078 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 46 transport stops and 4 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **3 cities**, **39 towns** and 1,036 smaller settlements, 1,078 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Bafatá | city | 12.1723 | -14.6555 |
| Bissau | city | 11.8613 | -15.5831 |
| Gabu | city | 12.2820 | -14.2261 |
| Bambadinca | town | 12.0235 | -14.8606 |
| Bigene | town | 12.4393 | -15.5354 |
| Bijine | town | 12.1030 | -14.6869 |
| Binar | town | 12.0947 | -15.6233 |
| Bissorã | town | 12.2235 | -15.4507 |
| Bolama | town | 11.5776 | -15.4753 |
| Boé | town | 11.7474 | -14.2109 |
| Buba | town | 11.5920 | -14.9948 |
| Bubaque | town | 11.3001 | -15.8312 |
| Bula | town | 12.1086 | -15.7110 |
| Cacheu | town | 12.2743 | -16.1649 |
| Cacine | town | 11.1291 | -15.0201 |
| Caió | town | 11.9307 | -16.2001 |
| Canchungo | town | 12.0664 | -16.0319 |
| Catió | town | 11.2836 | -15.2547 |
| Contuboel | town | 12.3755 | -14.5603 |
| Cufar | town | 11.2717 | -15.1800 |
| Cuntuba | town | 12.2280 | -14.7080 |
| Empada | town | 11.5412 | -15.2275 |
| Farim | town | 12.4824 | -15.2196 |
| Fulacunda | town | 11.7749 | -15.1721 |
| Galomaro | town | 11.9529 | -14.6371 |
| Gã-Mamudo | town | 12.2713 | -14.7265 |
| Huda | town | 12.3754 | -14.2359 |
| Ingoré | town | 12.4077 | -15.7987 |
| Jabicunda | town | 12.3218 | -14.5490 |
| Mansabá | town | 12.2950 | -15.1713 |
| Mansoa | town | 12.0666 | -15.3163 |
| Nhacra | town | 11.9589 | -15.5379 |
| Pirada | town | 12.6635 | -14.1547 |
| Pitche | town | 12.3261 | -13.9550 |
| Prabis | town | 11.8005 | -15.7402 |
| Quebo | town | 11.5389 | -14.7678 |
| Quinhamel | town | 11.8942 | -15.8513 |
| Safim | town | 11.9319 | -15.6154 |
| Sonaco | town | 12.3952 | -14.4838 |
| São Domingos | town | 12.4026 | -16.1966 |
| Tite | town | 11.7803 | -15.3995 |
| Xitole | town | 11.7349 | -14.8145 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
