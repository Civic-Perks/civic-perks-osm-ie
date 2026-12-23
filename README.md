# Ireland — OpenStreetMap places and cities

The named places and the cities of **Ireland** (IE), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 448,028 places in 34 part(s) of this repository
- 18,157 cities, towns, villages and hamlets in 2 file(s) under `cities/`
- 16,900 transport stops and 1,174 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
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
| Barry | town | 53.5961 | -7.7623 |
| Bearna | town | 53.2519 | -9.1514 |
| Belturbet | town | 54.1007 | -7.4440 |
| Birr | town | 53.0961 | -7.9109 |
| Blanchardstown | town | 53.3845 | -6.3829 |
| Blessington | town | 53.1726 | -6.5331 |
| Borrisokane | town | 52.9951 | -8.1275 |
| Boyle | town | 53.9723 | -8.3013 |
| Bray | town | 53.2015 | -6.1105 |
| Bunclody | town | 52.6551 | -6.6521 |
| Buncrana | town | 55.1354 | -7.4531 |
| Bundoran | town | 54.4789 | -8.2782 |
| Buttevant | town | 52.2332 | -8.6705 |
| Béal an Mhuirthead | town | 54.2241 | -9.9872 |
| Cahersiveen | town | 51.9472 | -10.2238 |
| Cahir | town | 52.3750 | -7.9242 |
| Callan | town | 52.5446 | -7.3901 |
| Cappoquin | town | 52.1462 | -7.8498 |
| Carlingford | town | 54.0411 | -6.1865 |
| Carlow | town | 52.8408 | -6.9261 |
| Carndonagh | town | 55.2513 | -7.2611 |
| Carrick-on-Shannon | town | 53.9442 | -8.0953 |
| Carrick-on-Suir | town | 52.3492 | -7.4131 |
| Carrickfergus | town | 54.7136 | -5.8073 |
| Carrickmacross | town | 53.9770 | -6.7194 |
| Carrigaline | town | 51.8150 | -8.3923 |
| Carrigtwohill | town | 51.9095 | -8.2612 |
| Carryduff | town | 54.5185 | -5.8875 |
| Cashel | town | 52.5168 | -7.8879 |
| Castlebar | town | 53.8568 | -9.2980 |
| Castleblayney | town | 54.1201 | -6.7389 |
| Castlecomer | town | 52.8061 | -7.2106 |
| Castlederg | town | 54.7088 | -7.5931 |
| Castledermot | town | 52.9105 | -6.8410 |
| Castledermot | town | 52.9119 | -6.8368 |
| Castlefinn | town | 54.8034 | -7.5932 |
| Castleisland | town | 52.2312 | -9.4637 |
| Castlemaine | town | 52.1686 | -9.7012 |
| Castlepollard | town | 53.6797 | -7.2982 |
| Castlerea | town | 53.7665 | -8.4871 |
| Castletownbere | town | 51.6514 | -9.9105 |
| Castlewellan | town | 54.2574 | -5.9435 |
| Cavan | town | 53.9911 | -7.3603 |
| Celbridge | town | 53.3383 | -6.5396 |
| Charlestown | town | 53.9642 | -8.7942 |
| Charleville | town | 52.3546 | -8.6829 |
| Clane | town | 53.2912 | -6.6861 |
| Clara | town | 53.3425 | -7.6139 |
| Claremorris | town | 53.7197 | -8.9988 |
| Clifden | town | 53.4885 | -10.0211 |
| Cloghan | town | 53.2249 | -7.8826 |
| Clonakilty | town | 51.6232 | -8.8914 |
| Clondalkin | town | 53.3220 | -6.3943 |
| Clones | town | 54.1792 | -7.2321 |
| Clonmel | town | 52.3550 | -7.7039 |
| Cloughjordan | town | 52.9429 | -8.0392 |
| Cloughjordan | town | 52.9446 | -8.0379 |
| Cloyne | town | 51.8633 | -8.1209 |
| Coalisland | town | 54.5395 | -6.7005 |
| Cobh | town | 51.8502 | -8.2951 |
| Coleraine | town | 55.1316 | -6.6719 |
| Collooney | town | 54.1837 | -8.4925 |
| Comber | town | 54.5498 | -5.7454 |
| Cookstown | town | 54.6437 | -6.7416 |
| Cootehill | town | 54.0725 | -7.0823 |
| Craigavon | town | 54.4507 | -6.3922 |
| Croom | town | 52.5192 | -8.7172 |
| Crossmaglen | town | 54.0772 | -6.6074 |
| Crossmolina | town | 54.1000 | -9.3167 |
| Crumlin | town | 54.6206 | -6.2149 |
| Currow | town | 52.1852 | -9.4931 |
| Delvin | town | 53.6120 | -7.0923 |
| Dingle / Daingean Uí Chúis | town | 52.1408 | -10.2687 |
| Donabate | town | 53.4864 | -6.1486 |
| Donaghadee | town | 54.6425 | -5.5376 |
| Donegal | town | 54.6538 | -8.1103 |
| Downpatrick | town | 54.3279 | -5.7165 |
| Drogheda | town | 53.7150 | -6.3524 |
| Dromahair | town | 54.2299 | -8.3015 |
| Dromcollogher | town | 52.3393 | -8.9088 |
| Dromore | town | 54.4153 | -6.1495 |
| Drumshanbo | town | 54.0449 | -8.0399 |
| Drumshanbo | town | 54.0467 | -8.0402 |
| Dunboyne | town | 53.4194 | -6.4760 |
| Dundalk | town | 54.0046 | -6.4009 |
| Dundonald | town | 54.5947 | -5.8105 |
| Dunfanaghy | town | 55.1834 | -7.9718 |
| Dungannon | town | 54.5039 | -6.7704 |
| Dungarvan | town | 52.0898 | -7.6210 |
| Dungiven | town | 54.9266 | -6.9237 |
| Dunleer | town | 53.8316 | -6.3951 |
| Dunmanway | town | 51.7202 | -9.1127 |
| Dunshaughlin | town | 53.5125 | -6.5394 |
| Durrow | town | 52.8457 | -7.3957 |
| Dún Laoghaire | town | 53.2923 | -6.1360 |
| Edenderry | town | 53.3434 | -7.0489 |
| Edgeworthstown | town | 53.6967 | -7.6097 |
| Elphin | town | 53.8458 | -8.1907 |
| Enfield | town | 53.4141 | -6.8291 |
| Ennis | town | 52.8435 | -8.9838 |
| Enniscorthy | town | 52.5012 | -6.5675 |
| Enniskillen | town | 54.3448 | -7.6389 |
| Ennistimon | town | 52.9401 | -9.2934 |
| Ferbane | town | 53.2716 | -7.8278 |
| Fermoy | town | 52.1382 | -8.2752 |
| Ferns | town | 52.5898 | -6.4953 |
| Fethard | town | 52.4672 | -7.6911 |
| Foxford | town | 53.9833 | -9.1167 |
| Foynes | town | 52.6111 | -9.1110 |
| Gob an Choire | town | 53.9296 | -9.9275 |
| Gorey | town | 52.6761 | -6.2927 |
| Gort | town | 53.0670 | -8.8195 |
| Graiguenamanagh | town | 52.5406 | -6.9554 |
| Granard | town | 53.7794 | -7.4910 |
| Greystones | town | 53.1449 | -6.0632 |
| Headford | town | 53.4693 | -9.1070 |
| Holywood | town | 54.6405 | -5.8362 |
| Howth | town | 53.3858 | -6.0651 |
| Inishcrone | town | 54.2132 | -9.0935 |
| Irvinestown | town | 54.4720 | -7.6335 |
| Kanturk | town | 52.1775 | -8.9065 |
| Keady | town | 54.2484 | -6.7051 |
| Kells | town | 53.7272 | -6.8768 |
| Kenmare | town | 51.8791 | -9.5839 |
| Kilbeggan | town | 53.3673 | -7.4984 |
| Kilbeggan | town | 53.3681 | -7.4980 |
| Kilcock | town | 53.4004 | -6.6673 |
| Kilcormac | town | 53.1759 | -7.7273 |
| Kilcullen | town | 53.1306 | -6.7456 |
| Kildare | town | 53.1568 | -6.9117 |
| Kilkee | town | 52.6792 | -9.6442 |
| Kilkeel | town | 54.0627 | -6.0060 |
| Killala | town | 54.2139 | -9.2209 |
| Killaloe | town | 52.8058 | -8.4479 |
| Killarney | town | 52.0596 | -9.5053 |
| Killenaule | town | 52.5682 | -7.6731 |
| Killorglin | town | 52.1062 | -9.7868 |
| Killybegs | town | 54.6362 | -8.4443 |
| Killyleagh | town | 54.3991 | -5.6505 |
| Kilmacthomas | town | 52.2060 | -7.4247 |
| Kilmaine | town | 53.5800 | -9.1219 |
| Kilmallock | town | 52.3993 | -8.5745 |
| Kilrush | town | 52.6397 | -9.4833 |
| Kiltimagh | town | 53.8500 | -9.0000 |
| Kingscourt | town | 53.9050 | -6.8047 |
| Kinnegad | town | 53.4548 | -7.1012 |
| Kinsale | town | 51.7057 | -8.5230 |
| Knock | town | 53.7918 | -8.9197 |
| Knock | town | 53.7948 | -8.9193 |
| Larne | town | 54.8509 | -5.8183 |
| Leixlip | town | 53.3645 | -6.4897 |
| Letterkenny | town | 54.9518 | -7.7354 |
| Lifford | town | 54.8327 | -7.4835 |
| Limavady | town | 55.0505 | -6.9505 |
| Lisdoonvarna | town | 53.0294 | -9.2895 |
| Lismore | town | 52.1368 | -7.9330 |
| Lisnaskea | town | 54.2519 | -7.4425 |
| Listowel | town | 52.4472 | -9.4847 |
| Longford | town | 53.7251 | -7.7949 |
| Longford | town | 53.7278 | -7.7964 |
| Loughrea | town | 53.1982 | -8.5691 |
| Louisburgh | town | 53.7635 | -9.8085 |
| Lucan | town | 53.3567 | -6.4501 |
| Lurgan | town | 54.4608 | -6.3293 |
| Lurgan | town | 54.4634 | -6.3353 |
| Lusk | town | 53.5247 | -6.1675 |
| Lusk | town | 53.5256 | -6.1658 |
| Macroom | town | 51.9050 | -8.9599 |
| Maghera | town | 54.8448 | -6.6719 |
| Magherafelt | town | 54.7545 | -6.6078 |
| Maigh Cuilinn | town | 53.3377 | -9.1791 |
| Malahide | town | 53.4508 | -6.1537 |
| Mallow | town | 52.1374 | -8.6450 |
| Manorhamilton | town | 54.3040 | -8.1754 |
| Maynooth | town | 53.3790 | -6.5931 |
| Maynooth | town | 53.3830 | -6.5923 |
| Midleton | town | 51.9143 | -8.1701 |
| Milford | town | 55.0879 | -7.6989 |
| Millstreet | town | 52.0602 | -9.0640 |
| Milltown | town | 52.1453 | -9.7172 |
| Milltown Malbay | town | 52.8556 | -9.4010 |
| Mitchelstown | town | 52.2662 | -8.2708 |
| Moate | town | 53.3962 | -7.7241 |
| Mohill | town | 53.9200 | -7.8681 |
| Mohill | town | 53.9218 | -7.8653 |
| Moira | town | 54.4793 | -6.2302 |
| Monaghan | town | 54.2486 | -6.9689 |
| Monasterevin | town | 53.1382 | -7.0629 |
| Mooncoin | town | 52.2909 | -7.2515 |
| Mountbellew | town | 53.4695 | -8.5019 |
| Mountmellick | town | 53.1175 | -7.3252 |
| Mountrath | town | 53.0012 | -7.4743 |
| Moville | town | 55.1889 | -7.0405 |
| Muine Bheag | town | 52.7018 | -6.9567 |
| Mullinavat | town | 52.3678 | -7.1713 |
| Mullingar | town | 53.5248 | -7.3414 |
| Mullingar | town | 53.5258 | -7.3413 |
| Mulranny | town | 53.9074 | -9.7701 |
| Na Forbacha | town | 53.2489 | -9.2079 |
| Naas | town | 53.2215 | -6.6574 |
| Navan | town | 53.6531 | -6.6840 |
| Nenagh | town | 52.8619 | -8.1967 |
| New Ross | town | 52.3956 | -6.9446 |
| Newbridge | town | 53.1801 | -6.7982 |
| Newcastle | town | 54.2118 | -5.8897 |
| Newcastle West | town | 52.4489 | -9.0529 |
| Newmarket | town | 52.2149 | -8.9989 |
| Newmarket on Fergus | town | 52.7606 | -8.8962 |
| Newport | town | 53.8848 | -9.5467 |
| Newtown Forbes | town | 53.7651 | -7.8332 |
| Newtown Forbes | town | 53.7667 | -7.8349 |
| Newtownabbey | town | 54.6779 | -5.9249 |
| Newtownards | town | 54.5934 | -5.6961 |
| Oldcastle | town | 53.7692 | -7.1625 |
| Omagh | town | 54.5992 | -7.3030 |
| Oranmore | town | 53.2683 | -8.9284 |
| Oughterard | town | 53.4258 | -9.3225 |
| Oughterard | town | 53.4284 | -9.3226 |
| Passage West | town | 51.8711 | -8.3354 |
| Portadown | town | 54.4242 | -6.4412 |
| Portarlington | town | 53.1622 | -7.1911 |
| Portlaoise | town | 53.0340 | -7.3001 |
| Portlaw | town | 52.2883 | -7.3205 |
| Portrush | town | 55.2045 | -6.6529 |
| Portstewart | town | 55.1829 | -6.7187 |
| Portumna | town | 53.0923 | -8.2193 |
| Prosperous | town | 53.2882 | -6.7520 |
| Ramelton | town | 55.0374 | -7.6437 |
| Randalstown | town | 54.7499 | -6.3198 |
| Raphoe | town | 54.8734 | -7.5972 |
| Raphoe | town | 54.8735 | -7.5995 |
| Rathdowney | town | 52.8554 | -7.5838 |
| Rathdrum | town | 52.9316 | -6.2314 |
| Rathfriland | town | 54.2382 | -6.1603 |
| Rathkeale | town | 52.5236 | -8.9377 |
| Ratoath | town | 53.5073 | -6.4641 |
| Roscommon | town | 53.6312 | -8.1907 |
| Roscrea | town | 52.9552 | -7.7990 |
| Rosscahill | town | 53.3872 | -9.2460 |
| Roundstone | town | 53.3963 | -9.9187 |
| Rush | town | 53.5220 | -6.0909 |
| Saintfield | town | 54.4604 | -5.8326 |
| Sallins | town | 53.2490 | -6.6657 |
| Shannon | town | 52.7093 | -8.8782 |
| Shannon | town | 52.7105 | -8.8788 |
| Shrule | town | 53.5200 | -9.0878 |
| Skerries | town | 53.5806 | -6.1067 |
| Skibbereen | town | 51.5478 | -9.2662 |
| Sligo | town | 54.2721 | -8.4751 |
| Strabane | town | 54.8261 | -7.4628 |
| Stradbally | town | 53.0160 | -7.1500 |
| Strandhill | town | 54.2700 | -8.5943 |
| Stranorlar | town | 54.8045 | -7.7692 |
| Strokestown | town | 53.7766 | -8.1022 |
| Swinford | town | 53.9435 | -8.9498 |
| Swords | town | 53.4595 | -6.2192 |
| Tallaght | town | 53.2878 | -6.3624 |
| Tallow | town | 52.0932 | -8.0078 |
| Tarbert | town | 52.5726 | -9.3745 |
| Templemore | town | 52.7947 | -7.8339 |
| Thomastown | town | 52.5252 | -7.1383 |
| Thurles | town | 52.6801 | -7.8151 |
| Tinahely | town | 52.7995 | -6.4636 |
| Tipperary | town | 52.4735 | -8.1614 |
| Tobercurry | town | 54.0539 | -8.7306 |
| Tralee | town | 52.2693 | -9.7065 |
| Tramore | town | 52.1607 | -7.1494 |
| Trim | town | 53.5556 | -6.7914 |
| Tuam | town | 53.5148 | -8.8513 |
| Tullamore | town | 53.2744 | -7.4928 |
| Tullow | town | 52.8032 | -6.7377 |
| Urlingford | town | 52.7206 | -7.5825 |
| Virginia | town | 53.8351 | -7.0832 |
| Warrenpoint | town | 54.1000 | -6.2513 |
| Watergrasshill | town | 52.0111 | -8.3433 |
| Watergrasshill | town | 52.0116 | -8.3436 |
| Westport | town | 53.8001 | -9.5202 |
| Wexford | town | 52.3368 | -6.4601 |
| Wicklow | town | 52.9802 | -6.0414 |
| Youghal | town | 51.9495 | -7.8432 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
