# StatCAN Network Traffic Analysis

> Completed: February 9, 2026
> Method: Playwright MCP network monitoring on live statcan.gc.ca pages

## Executive Summary

StatCAN's website is **overwhelmingly server-side rendered**. The faceted search, data tables, census profiles, and PUMF catalogue pages generate complete HTML on the server -- no client-side data API calls are made for these page types. The primary programmatic data access channel is the **WDS REST API** (`/t1/wds/rest/`), which is the only live JSON API observed. Data visualizations are the sole page type that makes live AJAX calls, using a combination of static JSON data files and WDS API calls.

---

## 1. Search & Filter System

**URL:** `https://www150.statcan.gc.ca/n1/en/type/data`

### Architecture
- **Rendering:** Fully server-side. No AJAX/XHR data calls.
- **Filtering:** URL query parameters trigger full page reloads.
- **Pagination:** URL parameter `p={page}-{tab}` (e.g., `p=1-All#all`).

### URL Parameter Schema

| Parameter | Example | Purpose |
|-----------|---------|---------|
| `subject_levels` | `32` | Filter by subject code |
| `geoname` | `A0000` | Filter by geographic level |
| `freq` | `6` | Filter by frequency code |
| `sourcecode` | `3701` | Filter by survey/program code |
| `portlet_levels` | `98P` | Census of Population filter |
| `archived` | `2` | Content freshness (2 = latest only) |
| `p` | `1-All` | Pagination: `{page_offset}-{tab_name}` |

### Sort Options
- `date` (default), `most popular`, `relevance`, `title`
- Applied via form submission (full page reload)

### Result Tabs (with counts as of 2026-02-09)
| Tab | Count | URL Fragment |
|-----|-------|-------------|
| All | 13,131 | `#all` |
| Tables | 12,378 | `#tables` |
| Profiles | 284 | `#profiles` |
| Thematic maps | 71 | `#maps` |
| Public use microdata | 157 | `#publc` |
| Data Visualization | 246 | `#dataviz` |

### Key Finding
The search system has no API. All filtering, sorting, and pagination are URL-driven server-side renders. To programmatically access the catalog, use the **WDS `getAllCubesList`** or **`getAllCubesListLite`** endpoints instead.

---

## 2. Vector Search

**URL:** `https://www150.statcan.gc.ca/t1/tbl1/en/sbv.action`

### Architecture
- **Rendering:** Server-side. Form submission triggers full page reload.
- **HTTP Method:** GET

### URL Parameters
| Parameter | Example | Purpose |
|-----------|---------|---------|
| `vectorNumbers` | `v2` | Comma-separated vector IDs |
| `searchOption` | `2` | Filter mode (2 = latest N periods, 3 = date range) |
| `latestN` | `1` | Number of most recent reference periods |
| `startDate` / `endDate` | ISO date | Date range (when searchOption=3) |

### Response
Server-rendered HTML table with columns: Vector, Title, Frequency, Description, Reference Period, Unit of Measure, Value, Source (table PID link).

---

## 3. Data Tables (Table Viewer)

**URL Pattern:** `https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid={10-digit-PID}`

### Architecture
- **Rendering:** Server-side. Table data is embedded directly in HTML.
- **No AJAX data calls.** Console logs confirm: `TIME TO LOAD DATA: 0ms` (data is already in the DOM).
- **Client-side:** Uses DataTables.js for sorting/filtering the pre-rendered data.

### URL Parameters
| Parameter | Example | Purpose |
|-----------|---------|---------|
| `pid` | `1710000901` | 10-digit Product ID |
| `pickMembers[0]` | `1.1` | Dimension member selection |
| `cubeTimeFrame.startMonth` | `10` | Start month |
| `cubeTimeFrame.startYear` | `2024` | Start year |
| `cubeTimeFrame.endMonth` | `10` | End month |
| `cubeTimeFrame.endYear` | `2025` | End year |
| `referencePeriods` | `20241001,20251001` | Comma-separated ref period codes |

### Download Endpoints (from Download Options dialog)

#### 1. CSV -- As Displayed
- **Pattern:** Client-side generated from DOM data
- **Trigger:** `#?pid={8-digit}&file={10-digit}-eng.csv`

#### 2. CSV -- For Database Loading
- **URL:** `/t1/tbl1/en/dtl!downloadDbLoadingData-nonTraduit.action`
- **Method:** GET
- **Parameters:**
  - `pid` -- 10-digit PID
  - `latestN` -- Number of periods
  - `startDate` / `endDate` -- Date range (empty = use latestN)
  - `csvLocale` -- `en` or `fr`
  - `selectedMembers` -- JSON array of member indices, e.g., `[[1,2,3,4,...]]`
  - `checkedLevels` -- (optional)
- **Response:** CSV file download

#### 3. CSV -- Cube Metadata
- **URL:** `/t1/tbl1/en/dtl!downloadCubeMetaData-nonTraduit.action`
- **Method:** GET
- **Parameters:** `pid`, `csvLocale`
- **Response:** CSV with dimension/member metadata (~50kB per table)

#### 4. Full Table CSV (Pre-packaged ZIP)
- **URL:** `https://www150.statcan.gc.ca/n1/tbl/csv/{8-digit-PID}-eng.zip`
- **Method:** GET (direct download, no auth)
- **Example:** `https://www150.statcan.gc.ca/n1/tbl/csv/17100009-eng.zip`
- **Note:** Uses 8-digit PID (without trailing view identifier)

#### 5. Full Table SDMX (Pre-packaged ZIP)
- **URL:** `https://www150.statcan.gc.ca/n1/tbl/sdmx/{8-digit-PID}-SDMX.zip`
- **Method:** GET (direct download, no auth)
- **Example:** `https://www150.statcan.gc.ca/n1/tbl/sdmx/17100009-SDMX.zip`

### Map Integration
- **URL:** `https://www150.statcan.gc.ca/g1/datatomap/index.html`
- **Parameters:** `action=wf_identify&value={'layers':[{'values':['{DGUID}'],'id':'{GeoLevel}'}]}`
- **DGUIDs follow format:** `2021A000011124` (year + geo type + geo code)
- **GeoLevel codes:** `A0000` (Canada), `A0002` (Province), etc.

---

## 4. WDS REST API

**Base URL:** `https://www150.statcan.gc.ca/t1/wds/rest/`

This is the **only live JSON API** for StatCAN data. All methods return JSON. No authentication required.

### Rate Limits
- **50 requests/second** overall
- **25 requests/second** per IP
- **Update window:** 12:00 AM -- 8:30 AM EST (some methods return HTTP 409)
- **Data release:** Business days at 8:30 AM EST

### Catalog Methods

#### getAllCubesList
- **Method:** GET
- **URL:** `/t1/wds/rest/getAllCubesList`
- **Response:** Full inventory with dimension-level details (~6MB JSON)
- **Schema per entry:**
```json
{
  "productId": 10100002,
  "cansimId": "191-0002",
  "cubeTitleEn": "Central government debt",
  "cubeTitleFr": "Dette du gouvernement central",
  "cubeStartDate": "2009-04-01T04:00:00Z",
  "cubeEndDate": "2025-11-01T04:00:00Z",
  "releaseTime": "2026-02-02T13:30:00Z",
  "archived": "2",
  "subjectCode": ["10"],
  "surveyCode": ["7514"],
  "frequencyCode": 6,
  "corrections": [],
  "issueDate": "2014-06-09T04:00:00Z",
  "nbSeriesCube": 107,
  "nbDatapointsCube": 21400,
  "archiveStatusCode": "2",
  "dimension": [...],
  "footnote": [...]
}
```

#### getAllCubesListLite
- **Method:** GET
- **URL:** `/t1/wds/rest/getAllCubesListLite`
- **Response:** Simplified inventory (same as above minus dimensions/footnotes)

### Change Detection

#### getChangedCubeList
- **Method:** GET
- **URL:** `/t1/wds/rest/getChangedCubeList/{YYYY-MM-DD}`
- **Response:** `[{"responseStatusCode":0, "productId":..., "releaseTime":...}]`

#### getChangedSeriesList
- **Method:** GET
- **URL:** `/t1/wds/rest/getChangedSeriesList`
- **Response:** All series changed since last release

### Metadata Methods

#### getCubeMetadata
- **Method:** POST
- **URL:** `/t1/wds/rest/getCubeMetadata`
- **Body:** `[{"productId": 17100009}]`
- **Response:** Full metadata including title (EN/FR), dimensions, members, footnotes

#### getSeriesInfoFromCubePidCoord
- **Method:** POST
- **URL:** `/t1/wds/rest/getSeriesInfoFromCubePidCoord`
- **Body:** `[{"productId": 17100009, "coordinate": "1.1"}]`

#### getSeriesInfoFromVector
- **Method:** POST
- **URL:** `/t1/wds/rest/getSeriesInfoFromVector`
- **Body:** `[{"vectorId": 2}]`
- **Response:** Series metadata with productId, coordinate, vectorId, frequencyCode, scalarFactorCode, decimals, memberUomCode

### Data Retrieval Methods

#### getDataFromCubePidCoordAndLatestNPeriods
- **Method:** POST
- **URL:** `/t1/wds/rest/getDataFromCubePidCoordAndLatestNPeriods`
- **Body:** `[{"productId": 17100009, "coordinate": "1.1", "latestN": 5}]`
- **Response:** Data points with `refPer`, `value`, `decimals`, `scalarFactorCode`, `symbolCode`, `statusCode`, `releaseTime`, `frequencyCode`

#### getDataFromVectorsAndLatestNPeriods
- **Method:** POST
- **URL:** `/t1/wds/rest/getDataFromVectorsAndLatestNPeriods`
- **Body:** `[{"vectorId": 2, "latestN": 5}]`

#### getChangedSeriesDataFromCubePidCoord
- **Method:** POST
- **URL:** `/t1/wds/rest/getChangedSeriesDataFromCubePidCoord`
- **Body:** `[{"productId": 17100009, "coordinate": "1.1"}]`

#### getChangedSeriesDataFromVector
- **Method:** POST
- **URL:** `/t1/wds/rest/getChangedSeriesDataFromVector`
- **Body:** `[{"vectorId": 2}]`

#### getBulkVectorDataByRange
- **Method:** POST
- **URL:** `/t1/wds/rest/getBulkVectorDataByRange`
- **Body:** `{"vectorIds": ["2","3"], "startDataPointReleaseDate": "2015-12-01T08:30", "endDataPointReleaseDate": "2026-02-01T08:30"}`

#### getDataFromVectorByReferencePeriodRange
- **Method:** GET
- **URL:** `/t1/wds/rest/getDataFromVectorByReferencePeriodRange`
- **Parameters:** `vectorIds`, `startRefPeriod` (YYYY-MM-DD), `endReferencePeriod` (YYYY-MM-DD)

### Bulk Download Methods

#### getFullTableDownloadCSV
- **Method:** GET
- **URL:** `/t1/wds/rest/getFullTableDownloadCSV/{productId}/{lang}`
- **Example:** `/t1/wds/rest/getFullTableDownloadCSV/17100009/en`
- **Response:** `{"status":"SUCCESS","object":"https://www150.statcan.gc.ca/n1/tbl/csv/17100009-eng.zip"}`

#### getFullTableDownloadSDMX
- **Method:** GET
- **URL:** `/t1/wds/rest/getFullTableDownloadSDMX/{productId}`
- **Response:** `{"status":"SUCCESS","object":"https://www150.statcan.gc.ca/n1/tbl/sdmx/17100009-SDMX.zip"}`

### Reference Data

#### getCodeSets
- **Method:** GET
- **URL:** `/t1/wds/rest/getCodeSets`
- **Response:** Lookup tables for `scalar`, `frequency`, `symbol`, `status`, `securityLevel`, `scalarFactor`, `memberUom` with EN/FR descriptions

### Product ID Format
- **10 digits:** `XX-XX-XXXX-XX`
  - Digits 1-2: Subject code
  - Digits 3-4: Product type
  - Digits 5-8: Sequential number
  - Digits 9-10: View identifier (usually `01`)
- **API uses integer form:** `1710000901` (= table `17-10-0009-01`)
- **Download URLs use 8-digit form:** `17100009` (drops the view suffix)

---

## 5. Census Profiles

**Base URL:** `https://www12.statcan.gc.ca/census-recensement/2021/dp-pd/prof/`

### Architecture
- **Rendering:** Server-side (ColdFusion `.cfm` pages). No AJAX data calls.
- **Separate infrastructure** from `www150.statcan.gc.ca` (runs on `www12.statcan.gc.ca`).

### URL Patterns

#### Profile Search
```
/census-recensement/2021/dp-pd/prof/search-recherche/lst/results-resultats.cfm
  ?Lang=E
  &GEOCODE={2-digit province code}
```

#### Profile Detail
```
/census-recensement/2021/dp-pd/prof/details/page.cfm
  ?Lang=E
  &DGUIDList={DGUID}
  &GENDERList=1,2,3
  &STATISTICList=1,4
  &HEADERList=0
  &SearchText={place name}
```

#### DGUID Format
`2021A000011124` = `{census year}{geo type code}{geo code}`

### Bulk Downloads
- **URL Pattern:** `/census-recensement/2021/dp-pd/prof/details/download-telecharger/GetFile.cfm`
- **Formats:** CSV, TAB (tab-separated), IVT (Beyond 20/20)
- **Geographic levels:** 30+ levels from national to dissemination area
- **File sizes:** Range from 719KB (Canada) to 2.2GB (dissemination areas)

### Previous Census Years
Census profiles exist for 2021, 2016, 2011, 2006, and 2001. Each has its own URL hierarchy under `/census-recensement/{year}/`.

---

## 6. Data Visualizations

**URL Pattern:** `https://www150.statcan.gc.ca/n1/pub/{catalogue-id}/{catalogue-id}{issue}-eng.htm`
**Example:** `https://www150.statcan.gc.ca/n1/pub/71-607-x/71-607-x2017001-eng.htm`

### Architecture
- **Hybrid rendering.** Static HTML shell with **live AJAX data loading**.
- **This is the only page type that makes live API calls.**

### Network Requests Observed

#### Static JSON Data Files
- `/n1/pub/{cat-id}/{issue}/data/canada.json` -- National-level data
- `/n1/pub/{cat-id}/{issue}/data/cma3.json` -- CMA-level data
- `/n1/dai-quo/ssi/homepage/schedule-key_indicators-eng.json` -- Release schedule

#### Live WDS API Calls
- `POST /t1/wds/rest/getDataFromCubePidCoordAndLatestNPeriods`
- Visualization pages make **multiple WDS calls** to fetch current data points
- Source tables referenced in visualization metadata (e.g., table `14-10-0459-01`)

### Key Finding
Visualizations embed a mix of pre-generated static JSON (for historical/base data) and live WDS API calls (for current data points). Each visualization is custom-built with its own data source structure.

---

## 7. Public Use Microdata Files (PUMFs)

**Catalogue URL:** `https://www150.statcan.gc.ca/n1/en/catalogue/{catalogue-id}`
**Example:** `https://www150.statcan.gc.ca/n1/en/catalogue/71M0001X`

### Architecture
- **Rendering:** Server-side HTML catalogue pages.
- **No API for PUMF discovery.** Must be found via the search/filter system or catalogue browsing.

### Download Mechanism
- **Direct ZIP downloads** (no authentication, no gating)
- **URL Pattern:** `/n1/pub/{cat-id-lower}/{issue}/{YYYY-MM}-{FORMAT}.zip`
- **Example:** `/n1/pub/71m0001x/2021001/2026-01-CSV.zip`

### Formats
- **CSV** (comma-separated values)
- **PRN** (fixed-width text)
- Each ZIP includes data file + documentation (user guides, codebooks, layout cards, syntax files)

### Coverage
- 157 PUMF products as of 2026-02-09
- Monthly files back to 2006 (for LFS); older periods via EFT request
- Licensed under Statistics Canada Open Licence Agreement

---

## 8. Geospatial Services

### Data-to-Map
- **URL:** `https://www150.statcan.gc.ca/g1/datatomap/index.html`
- **Parameters:** `action=wf_identify&value={'layers':[{'values':['{DGUID}'],'id':'{GeoLevel}'}]}`
- **Linked from:** Table viewer geography cells

### GeoSearch
- **URL:** `https://www12.statcan.gc.ca/census-recensement/2021/geo/maps-cartes/geosearch-georecherche/index2021-eng.cfm`
- **Parameters:** `LANG=E&client=census&DGUID={DGUID}`
- **Purpose:** Interactive map for locating census geographies

---

## 9. Auxiliary Endpoints Discovered

| Endpoint | Purpose | Method |
|----------|---------|--------|
| `/t1/wet-boew4b/ajax/sitemenu-en.html` | Site navigation menu (WET-BOEW framework) | GET |
| `/t1/wet-boew4b/invitation-manager/config.JSON` | User feedback/invitation config | GET |
| `https://www.statcan.gc.ca/en/json/im.json` | Invitation manager config | GET |
| `/t1/tbl1/resources/js/dataTable/plugins/i18n/English.json` | DataTables i18n | GET |
| `https://dpm.demdex.net/id?...` | Adobe Analytics tracking | GET |
| `https://canada.sc.omtrdc.net/b/ss/...` | Adobe Analytics beacon | POST |
| `https://livechat.prod.cloud.statcan.ca/script.php` | Live chat (currently 404) | GET |

---

## 10. Summary: Data Access Pathways

| Data Type | Programmatic Access | Recommended Approach |
|-----------|-------------------|---------------------|
| **Data Tables** (12,378) | WDS REST API | `getFullTableDownloadCSV` for bulk; WDS data methods for specific series |
| **Table Catalog** | WDS REST API | `getAllCubesListLite` returns full 12K+ table inventory as JSON |
| **Change Detection** | WDS REST API | `getChangedCubeList` + `getChangedSeriesList` for incremental updates |
| **Census Profiles** (284) | Bulk file download | Pre-packaged CSV/TAB files by geographic level |
| **PUMFs** (157) | Direct ZIP download | `/n1/pub/{cat-id}/{issue}/{date}-CSV.zip` |
| **Data Visualizations** (246) | Mixed | Static JSON + WDS API calls (each visualization is custom) |
| **Thematic Maps** (71) | Not API-accessible | Embedded in custom map viewer pages |
| **SDMX** | Direct download | `/n1/tbl/sdmx/{8-digit-PID}-SDMX.zip` per table |
| **Metadata** | WDS REST API | `getCubeMetadata` for per-table; `getCodeSets` for reference lookups |

### Traffic Patterns Observed
- **Zero authentication** required for any endpoint
- **No API keys** or tokens observed in any request
- **No CORS headers** observed (API is same-origin from statcan.gc.ca)
- **No rate-limit headers** in responses (documented limit: 25 req/s per IP)
- **Content-Type:** WDS API returns `application/json`; downloads return `application/zip`
