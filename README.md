<p align="center"><img src="assets/banner.svg" width="100%" alt="Libraries: 6,645 API endpoints for AI agents. agentpopulation.com."></p>

# Libraries API endpoints

**6,645 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1,341 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Libraries_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 6,645.

Selection rule: rows whose title contains one of these words: `library, libraries`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Libraries_API_Endpoints_AgentPopulation_part01.csv.gz` | 6,645 |
| `data/Libraries_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Libraries_API_Services_AgentPopulation.csv` | 1,341 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| europe-west3-open-data-bayern.cloudfunctions.net | europe-west3-open-data-bayern.cloudfunctions.net | 1,555 |
| data.cityofchicago.org | data.cityofchicago.org | 477 |
| data.wa.gov | data.wa.gov | 128 |
| Foursquare ITP (ArcGIS Online) | services8.arcgis.com | 82 |
| ArcGIS organization 9NvE8jKNWWlDGsUJ | services1.arcgis.com | 67 |
| ArcGIS organization lqRTrQp2HrfnJt8U | services.arcgis.com | 60 |
| www.hkpl.gov.hk | www.hkpl.gov.hk | 56 |
| ArcGIS organization xH8UmTNerx1qYfXM | services5.arcgis.com | 55 |
| URSpatial (ArcGIS Online) | services.arcgis.com | 55 |
| data.montgomerycountymd.gov | data.montgomerycountymd.gov | 54 |

## Examples

- [Library Customer Service Survey](https://performance.fultoncountyga.gov/resource/552i-znr4.json?$limit=5) · performance.fultoncountyga.gov · 2026-12-16
- [Special libraries: SERVICE / PRODUCTS in 2017](https://europe-west3-open-data-bayern.cloudfunctions.net/dbs-downloader?bibtype=Spezbib&year=2017&format=csv&attrib=f01_oeffstd%2Cf02_benutzer%2Cf03_entleihungen%2Cf04_dauerleih%2Cf05_fernl_geb%2Cf06_erwerb%2Cf07_fernl_nehm%2Cf08_ausk%2Cf09_zeitschr%2Cf10_dienste%2Cf11_veroeff%2Cf12_akti) · europe-west3-open-data-bayern.cloudfunctions.net · 2026-12-25
- [Libraries](https://opendata.maryland.gov/api/v3/views/gf92-mnx2/query.xml?accessType=DOWNLOAD) · opendata.maryland.gov · 2026-12-16
- [Little Libraries](https://services6.arcgis.com/wv9mHoqblhTsnqdG/arcgis/rest/services/PVD_AssetEssentials/FeatureServer/19/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · City of Providence (ArcGIS Online) · 2026-12-19
- [WALevel4 Library](https://services5.arcgis.com/LtKK0bbgiII9cWQ0/arcgis/rest/services/STEMCamp_Layers/FeatureServer/17/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization LtKK0bbgiII9cWQ0 · 2026-12-20

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 4,438, csv 1,840, xml 289, geojson 78.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
