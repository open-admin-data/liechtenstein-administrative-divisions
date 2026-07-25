# Liechtenstein Administrative Divisions / Liechtenstein



## Overview

| Item | Details |
|------|---------|
| Municipality | 11 |
| Locality | 56 |
| Coordinates | ✅ Included (all levels) |
| Formats | JSON, NDJSON, CSV |
| License | CC-BY-4.0 |
| Last Updated | 2026-07-25 |
| Website | [openadmindata.org/li](https://openadmindata.org/li/) |
| API | [openadmindata.org/api/li](https://openadmindata.org/api/li/) |

## Browse by Municipality

| # | Municipality | Localitys | Link |
|---|----|----|------|
| 1 | Vaduz | 3 | [Browse](divisions/vaduz-li01/) |
| 2 | Triesen | 2 | [Browse](divisions/triesen-li02/) |
| 3 | Balzers | 1 | [Browse](divisions/balzers-li03/) |
| 4 | Triesenberg | 35 | [Browse](divisions/triesenberg-li04/) |
| 5 | Schaan | 1 | [Browse](divisions/schaan-li05/) |
| 6 | Planken | 3 | [Browse](divisions/planken-li06/) |
| 7 | Eschen | 1 | [Browse](divisions/eschen-li07/) |
| 8 | Mauren | 2 | [Browse](divisions/mauren-li08/) |
| 9 | Gamprin | 3 | [Browse](divisions/gamprin-li09/) |
| 10 | Ruggell | 4 | [Browse](divisions/ruggell-li10/) |
| 11 | Schellenberg | 1 | [Browse](divisions/schellenberg-li11/) |

## Data Files

| File | Format | Description |
|------|--------|-------------|
| [all-municipality.json](data/all-municipality.json) | JSON | All 11 municipality records |
| [all-locality.json](data/all-locality.json) | JSON | All 56 locality records |
| [all-flat.json](data/all-flat.json) | JSON | Levels 1-1 flat array |
| [all-flat.ndjson](data/all-flat.ndjson) | NDJSON | Streaming format |
| [all-flat.csv](data/all-flat.csv) | CSV | Spreadsheet format |
| [hierarchy.json](data/hierarchy.json) | JSON | Nested tree |
| [schema.json](data/schema.json) | JSON Schema | Data schema |

## Quick Start

### Python

```python
import json

with open("data/all-municipality.json", "r", encoding="utf-8") as f:
    data = json.load(f)

for r in data:
    print(f"{r['name']['local']} ({r['name']['en']}) — {r['children_count']['locality']} localitys")
```

### JavaScript

```javascript
import { readFileSync } from "fs";

const data = JSON.parse(readFileSync("data/all-municipality.json", "utf-8"));
console.log(`Total: ${data.length} municipalitys`);
```

## Schema

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `level` | integer | 1=municipality, 2=locality |
| `level_name` | object | Level label (local + English) |
| `name.local` | string | Name in local script |
| `name.en` | string | English name |
| `name.slug` | string | URL-safe slug |
| `parent` | object/null | Parent division reference |
| `ancestors` | array | Full ancestor chain |
| `children_count` | object | Count of children per level |
| `zip_codes` | array | Postal codes (where available) |
| `geo.lat` | string | Latitude (WGS84) |
| `geo.lon` | string | Longitude (WGS84) |

Full schema: [data/schema.json](data/schema.json)

## Hierarchy Browse

```
divisions/{municipality-slug}/
```

Localitys are listed inline in each municipality's README.

## AI Integration

- [llms.txt](docs/llms.txt) — Quick reference for AI agents
- [llms-full.txt](docs/llms-full.txt) — Summary with per-municipality links
- [Per-municipality data](docs/llms-full/) — Full data by municipality

## Citation

```
Liechtenstein Administrative Divisions Dataset (CC-BY-4.0)
URL: https://github.com/open-admin-data/liechtenstein-administrative-divisions
```

See [CITATION.cff](CITATION.cff) for machine-readable citation.

## License

- **Data**: [CC-BY-4.0](LICENSE)

## Related

- [Open Admin Data](https://openadmindata.org) — Browse, search and explore administrative divisions for every country
- [open-admin-data](https://github.com/open-admin-data) — GitHub organization with all country repos
- [ListBase](https://www.listbase.org) — Structured reference data for every country
