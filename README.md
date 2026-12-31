<p align="center"><img src="assets/banner.svg" width="100%" alt="Health: 18,907 API endpoints for AI agents. agentpopulation.com."></p>

# Health API endpoints

**18,907 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 2,238 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Health_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 18,907.

Selection rule: rows whose title contains one of these words: `health, disease, vaccine, vaccination, medical`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Health_API_Endpoints_AgentPopulation_part01.csv.gz` | 18,907 |
| `data/Health_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Health_API_Services_AgentPopulation.csv` | 2,238 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| data.cdc.gov | data.cdc.gov | 1,359 |
| malegislature.gov | malegislature.gov | 643 |
| data.ssb.no | data.ssb.no | 584 |
| statutoryinstruments-api.parliament.uk | statutoryinstruments-api.parliament.uk | 571 |
| ghoapi.azureedge.net | ghoapi.azureedge.net | 342 |
| ArcGIS organization HmwnYiJTBZ4UkySc | services1.arcgis.com | 339 |
| data.sa.gov.au | data.sa.gov.au | 300 |
| data.cityofchicago.org | data.cityofchicago.org | 209 |
| data.ct.gov | data.ct.gov | 189 |
| data.cms.gov | data.cms.gov | 188 |

## Examples

- [Health Protection and Food Branch (HPFB) - Summary Reports (SBD/RDS/SSR) API Dat](https://health-products.canada.ca/api/summary-report/api/basisdecision/?lang=en&type=json) · health-products.canada.ca · 2026-12-16
- [External health expenditure (EXT) per capita in US$](https://ghoapi.azureedge.net/api/GHED_EXT_pc_US_SHA2011?$top=5) · ghoapi.azureedge.net · 2026-12-16
- [US Vaccination weeklyEvanSchultz](https://services1.arcgis.com/1107UTfqeg4EWnbL/arcgis/rest/services/US_Vaccination_weeklyEvanSchultz/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization 1107UTfqeg4EWnbL · 2026-12-17
- [Medical](https://services2.arcgis.com/TSIJRCUq2X813XVI/arcgis/rest/services/medical1_WFL1/FeatureServer/34/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization TSIJRCUq2X813XVI · 2026-12-20
- [BCC/Parishes\_Members\_Map / Public Health - Pharmacies (2020)](https://maps.buckinghamshire.gov.uk/server/rest/services/BCC/Parishes_Members_Map/MapServer/28/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · maps.buckinghamshire.gov.uk · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 16,870, xml 1,006, csv 728, geojson 303.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
