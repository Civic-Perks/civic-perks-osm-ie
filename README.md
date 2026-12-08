# Ireland — OpenStreetMap places and cities

The named places and the cities of **Ireland** (IE), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 446,115 places in 34 part(s) of this repository
- 18,157 cities, towns, villages and hamlets in 2 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **12 cities**, **328 towns** and 17,817 smaller settlements, 18,157 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Armagh | city | 54.3482 | -6.6540 |
| Bangor | city | 54.6626 | -5.6679 |
| Belfast | city | 54.5964 | -5.9302 |
| Cork | city | 51.8985 | -8.4726 |
| Derry/Londonderry | city | 54.9979 | -7.3213 |
| Dublin | city | 53.3494 | -6.2606 |
| Galway | city | 53.2744 | -9.0491 |
| Kilkenny | city | 52.6506 | -7.2514 |
| Limerick | city | 52.6613 | -8.6301 |
| Lisburn | city | 54.5113 | -6.0467 |
| Newry | city | 54.1775 | -6.3375 |
| Waterford | city | 52.2610 | -7.1119 |
| Abbeyfeale | town | 52.3848 | -9.3016 |
| Abbeyleix | town | 52.9145 | -7.3482 |
| An Cheathrú Rua | town | 53.2634 | -9.5998 |
| An Clochán Liath | town | 54.9507 | -8.3597 |
| An Fál Carrach | town | 55.1364 | -8.1040 |
| An Spidéal | town | 53.2441 | -9.3058 |
| Antrim | town | 54.7151 | -6.2192 |
| Ardara | town | 54.7636 | -8.4106 |
| Ardee | town | 53.8553 | -6.5389 |
| Arklow | town | 52.7982 | -6.1540 |
| Ashbourne | town | 53.5116 | -6.3982 |
| Askeaton | town | 52.5997 | -8.9756 |
| Athboy | town | 53.6228 | -6.9185 |
| Athenry | town | 53.2990 | -8.7466 |
| Athenry | town | 53.3023 | -8.7484 |
| Athlone | town | 53.4228 | -7.9426 |
| Athy | town | 52.9924 | -6.9836 |
| Aughrim | town | 52.8551 | -6.3290 |
| Baile Chláir | town | 53.3405 | -8.9462 |
| Bailieborough | town | 53.9169 | -6.9707 |
| Balbriggan | town | 53.6085 | -6.1829 |
| Ballaghaderreen | town | 53.9014 | -8.5789 |
| Ballina | town | 54.1143 | -9.1532 |
| Ballinamore | town | 54.0527 | -7.8003 |
| Ballinasloe | town | 53.3303 | -8.2214 |
| Ballinrobe | town | 53.6241 | -9.2221 |
| Ballybay | town | 54.1289 | -6.9030 |
| Ballybofey | town | 54.7991 | -7.7820 |
| Ballybunion | town | 52.5112 | -9.6701 |
| Ballycastle | town | 54.2788 | -9.3693 |
| Ballycastle | town | 55.2007 | -6.2503 |
| Ballyclare | town | 54.7525 | -6.0011 |
| Ballyconnell | town | 54.1167 | -7.5833 |
| Ballyhaunis | town | 53.7634 | -8.7652 |
| Ballyjamesduff | town | 53.8639 | -7.2062 |
| Ballymahon | town | 53.5617 | -7.7617 |
| Ballymena | town | 54.8663 | -6.2760 |
| Ballymoney | town | 55.0703 | -6.5173 |
| Ballymore Eustace | town | 53.1335 | -6.6152 |
| Ballymote | town | 54.0885 | -8.5155 |
| Ballynahinch | town | 54.4026 | -5.8960 |
| Ballyshannon | town | 54.5020 | -8.1898 |
| Baltinglass | town | 52.9402 | -6.7084 |
| Banagher | town | 53.1899 | -7.9868 |
| Banbridge | town | 54.3514 | -6.2715 |
| Bandon | town | 51.7462 | -8.7369 |
| Bangor Erris | town | 54.1444 | -9.7427 |
| Bantry | town | 51.6798 | -9.4524 |

The other 280 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
