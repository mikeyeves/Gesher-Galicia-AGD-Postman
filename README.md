# Gesher Galicia All Galicia Database (AGD) - Postman

Unofficial Postman collection for the JSON endpoints behind [Gesher Galicia's All Galicia Database](https://app.geshergalicia.org/agd/): indexed vital records, censuses, and tax and land records from former Galicia (southern Poland and western Ukraine).

Found in the site's own front end, December 2026. Undocumented, so it may change. No key needed.

## Import
In Postman: **Import > Link** and paste
`https://raw.githubusercontent.com/mikeyeves/Gesher-Galicia-AGD-Postman/main/Gesher_Galicia_AGD.postman_collection.json`

## Requests
| Folder | Requests |
|---|---|
| 1 Search records | Surname; surname + town + years; given name + surname; keyword |
| 2 Filter lists | Localities, record tags, repositories, record sets, recent uploads, stats |
| 3 Partner databases | JewishGen, JRI-Poland and IGRA match counts for a surname |
| 4 Website | Search page |

Main search: `GET /api/agd/search?surname=Hausman&phonetic=false&locality_id=178&from_year=1857&to_year=1876&page_size=100&page_number=1`

Each record's `properties` holds the indexed fields (given name, parents, dates, house number, record and scan numbers). `phonetic=true` searches sound-alikes.

## Please be polite
The server rate-limits (HTTP 429 "Too Many Attempts"). Wait 2-3 seconds between pages and 15 seconds after a 429. Please support Gesher Galicia and follow its terms of use.

Tested 2-3 Dec 2026. Not affiliated with Gesher Galicia.
