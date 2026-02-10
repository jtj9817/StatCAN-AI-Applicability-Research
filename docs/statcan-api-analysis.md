# StatCAN API & Method Analysis

> Completed: February 9, 2026
> Method: Live API testing via Playwright MCP (browser fetch calls against production endpoints)

## Executive Summary

StatCAN exposes **two independent API systems** and several direct download mechanisms:

1. **WDS REST API** (`www150.statcan.gc.ca/t1/wds/rest/`) -- 16 methods covering the full table catalog (8,073 cubes), data retrieval by coordinate or vector, change detection, bulk downloads, and reference code sets. JSON only. No authentication.

2. **Census Profile SDMX API** (`api.statcan.gc.ca/census-recensement/profile/sdmx/rest/`) -- SDMX-compliant REST API for 2021 Census Profile data across 15 geographic dataflows. Supports CSV, JSON, and XML output. No authentication.

3. **Direct download endpoints** -- Pre-packaged ZIP files for full table CSV/SDMX data and census profile bulk files. No authentication.

4. **Table viewer download actions** -- Struts action endpoints for filtered CSV downloads and metadata exports. No authentication.

There is **no API for search/discovery** beyond the WDS catalog methods. The website search system is entirely server-side rendered with URL parameters.

---

## 1. WDS REST API

**Base URL:** `https://www150.statcan.gc.ca/t1/wds/rest/`

### General Characteristics

| Property | Value |
|----------|-------|
| Authentication | None required |
| Content-Type (request) | `application/json` (POST methods) |
| Content-Type (response) | `application/json` |
| Rate limit | 25 req/s per IP, 50 req/s overall |
| Update window | 12:00 AM -- 8:30 AM EST (some methods return HTTP 409) |
| Data release | Business days at 8:30 AM EST |
| Batch requests | POST methods accept arrays of request objects |

### Response Wrapper Formats

The WDS API uses **two different response formats** depending on the method:

**Format A -- Raw Array** (catalog list methods):
```json
[{...}, {...}, ...]
```
Used by: `getAllCubesList`, `getAllCubesListLite`

**Format B -- Status Wrapper** (all other methods):
```json
{
  "status": "SUCCESS",
  "object": { ... }
}
```
Or for batch POST methods, an array of wrappers:
```json
[
  {"status": "SUCCESS", "object": { ... }},
  {"status": "FAILED", "object": { ... }}
]
```

### Error Handling

| Condition | HTTP Status | Response Body |
|-----------|-------------|---------------|
| Wrong HTTP method (GET on POST endpoint) | 405 | Empty |
| Wrong Content-Type | 415 | Empty |
| Missing required field in POST body | 500 | HTML error page |
| Empty array `[]` in POST body | 200 | `[]` |
| Invalid coordinate format (too short) | 406 | `{"message": "One or more co-ordinate(s) provided is not valid"}` |
| latestN = 0 or negative | 406 | `{"message": "vector id or latest N is negative or zero"}` |
| Invalid productId in data request | 200 | `{"status": "FAILED", "object": {"responseStatusCode": 2, ...}}` |
| Invalid vectorId | 200 | `{"status": "SUCCESS", "object": {"responseStatusCode": 4, ...}}` |
| No changed data found | 404 | `{"message": "No changed data found for ..."}` |
| Invalid PID in `getFullTableDownloadCSV` | 200 | Returns SUCCESS with URL that will 404 on download |

### Response Status Codes (in-body)

| Code | Meaning |
|------|---------|
| 0 | Success |
| 2 | Invalid productId |
| 3 | No data found |
| 4 | Invalid vectorId |

---

### 1.1 Catalog Methods

#### getAllCubesList

| Property | Value |
|----------|-------|
| URL | `/t1/wds/rest/getAllCubesList` |
| Method | GET |
| Parameters | None |
| Response format | Raw JSON array (Format A) |
| Response size | ~6 MB |
| Entry count | 8,073 (as of 2026-02-09) |

**Response schema per entry:**
```json
{
  "productId": 10100001,
  "cansimId": "183-0021",
  "cubeTitleEn": "...",
  "cubeTitleFr": "...",
  "cubeStartDate": "1999-01-01T05:00:00Z",
  "cubeEndDate": "2011-01-01T05:00:00Z",
  "releaseTime": "2012-08-01T12:30:00Z",
  "archived": "1",
  "subjectCode": ["10"],
  "surveyCode": ["1713"],
  "frequencyCode": 12,
  "corrections": [],
  "issueDate": "2012-08-01T04:00:00Z",
  "dimensions": [
    {
      "dimensionNameEn": "Geography",
      "dimensionNameFr": "Géographie",
      "dimensionPositionId": 1,
      "hasUOM": false
    }
  ]
}
```

**Key differences from `getAllCubesListLite`:**
- Includes `dimensions` array (plural) with dimension names and positions
- Does NOT include `nbSeriesCube`, `nbDatapointsCube`, `archiveStatusCode`, `footnote`

---

#### getAllCubesListLite

| Property | Value |
|----------|-------|
| URL | `/t1/wds/rest/getAllCubesListLite` |
| Method | GET |
| Parameters | None |
| Response format | Raw JSON array (Format A) |

**Response schema per entry:**
```json
{
  "productId": 10100001,
  "cansimId": "183-0021",
  "cubeTitleEn": "...",
  "cubeTitleFr": "...",
  "cubeStartDate": "1999-01-01T05:00:00Z",
  "cubeEndDate": "2011-01-01T05:00:00Z",
  "releaseTime": "2012-08-01T12:30:00Z",
  "archived": "1",
  "subjectCode": ["10"],
  "surveyCode": ["1713"],
  "frequencyCode": 12,
  "corrections": [],
  "issueDate": "2012-08-01T04:00:00Z"
}
```

**Note:** No dimension information. Lighter payload for catalog listing.

---

#### getCodeSets

| Property | Value |
|----------|-------|
| URL | `/t1/wds/rest/getCodeSets` |
| Method | GET |
| Parameters | None |
| Response format | `{"status": "...", "object": {...}}` |

**Response `object` contains 11 code sets:**

| Code Set | Count | Key Fields |
|----------|-------|------------|
| `scalar` | 10 | `scalarFactorCode`, `scalarFactorDescEn/Fr` |
| `frequency` | 17 | `frequencyCode`, `frequencyDescEn/Fr` |
| `symbol` | 3 | `symbolCode`, `symbolRepresentationEn/Fr`, `symbolDescEn/Fr` |
| `status` | 11 | `statusCode`, `statusRepresentationEn/Fr`, `statusDescEn/Fr` |
| `uom` | 463 | `memberUomCode`, `memberUomEn/Fr` |
| `survey` | 893 | `surveyCode`, `surveyEn/Fr` |
| `subject` | 622 | `subjectCode`, `subjectEn/Fr` |
| `classificationType` | 91 | `classificationTypeCode`, `classificationTypeEn/Fr` |
| `securityLevel` | 2 | `securityLevelCode`, `securityLevelDescEn/Fr` |
| `terminated` | 2 | `codeId`, `codeTextEn/Fr` |
| `wdsResponseStatus` | 9 | `codeId`, `codeTextEn/Fr` |

---

### 1.2 Change Detection Methods

#### getChangedCubeList

| Property | Value |
|----------|-------|
| URL | `/t1/wds/rest/getChangedCubeList/{YYYY-MM-DD}` |
| Method | GET |
| Parameters | Date in URL path (ISO format) |
| Response format | Status wrapper (Format B) |

**Response:**
```json
{
  "status": "SUCCESS",
  "object": [
    {"responseStatusCode": 0, "productId": 32100007, "releaseTime": "2026-02-06T08:30"},
    {"responseStatusCode": 0, "productId": 32100013, "releaseTime": "2026-02-06T08:30"}
  ]
}
```

**Notes:**
- Returns all tables updated on or after the given date
- Returns empty `object` array on non-release days (weekends/holidays)
- Releases always at `08:30` EST on business days

---

#### getChangedSeriesList

| Property | Value |
|----------|-------|
| URL | `/t1/wds/rest/getChangedSeriesList` |
| Method | GET |
| Parameters | None |
| Response format | Status wrapper (Format B) |

**Response:**
```json
{
  "status": "SUCCESS",
  "object": [
    {
      "responseStatusCode": 0,
      "vectorId": 111666234,
      "productId": 33100036,
      "coordinate": "1.11.0.0.0.0.0.0.0.0",
      "releaseTime": "2026-02-09T08:30"
    }
  ]
}
```

**Notes:**
- Returns series changed since last release
- Includes vectorId, productId, coordinate, and releaseTime per series

---

### 1.3 Metadata Methods

#### getCubeMetadata

| Property | Value |
|----------|-------|
| URL | `/t1/wds/rest/getCubeMetadata` |
| Method | POST |
| Content-Type | `application/json` |
| Body | `[{"productId": 17100009}]` |
| Batch | Yes -- multiple objects in array |

**Response (per entry in array):**
```json
{
  "status": "SUCCESS",
  "object": {
    "responseStatusCode": 0,
    "productId": 17100009,
    "cansimId": "051-0005",
    "cubeTitleEn": "Population estimates, quarterly",
    "cubeTitleFr": "Estimations de la population, trimestrielles",
    "cubeStartDate": "1946-01-01",
    "cubeEndDate": "2025-10-01",
    "frequencyCode": 9,
    "nbSeriesCube": 15,
    "nbDatapointsCube": 4035,
    "releaseTime": "2025-12-17T08:30",
    "archiveStatusCode": "2",
    "archiveStatusEn": "...",
    "archiveStatusFr": "...",
    "subjectCode": [...],
    "surveyCode": [...],
    "dimension": [
      {
        "dimensionPositionId": 1,
        "dimensionNameEn": "Geography",
        "dimensionNameFr": "Géographie",
        "hasUom": true,
        "member": [
          {
            "memberId": 1,
            "parentMemberId": null,
            "memberNameEn": "Canada",
            "memberNameFr": "Canada",
            "classificationCode": "11124",
            "classificationTypeCode": "1",
            "geoLevel": 0,
            "vintage": 2021,
            "terminated": 0,
            "memberUomCode": 249
          }
        ]
      }
    ],
    "footnote": [
      {
        "footnoteId": 1,
        "footnotesEn": "...",
        "footnotesFr": "...",
        "link": {
          "footnoteId": 1,
          "dimensionPositionId": 0,
          "memberId": 0
        }
      }
    ],
    "correctionFootnote": [...],
    "correction": [...],
    "issueDate": "..."
  }
}
```

**Key fields not in catalog methods:** `nbSeriesCube`, `nbDatapointsCube`, `archiveStatusEn/Fr`, full `dimension[].member[]` arrays with member details, `footnote[]` with bilingual text and dimension links.

---

#### getSeriesInfoFromCubePidCoord

| Property | Value |
|----------|-------|
| URL | `/t1/wds/rest/getSeriesInfoFromCubePidCoord` |
| Method | POST |
| Content-Type | `application/json` |
| Body | `[{"productId": 17100009, "coordinate": "1.0.0.0.0.0.0.0.0.0"}]` |
| Batch | Yes |

**Critical:** Coordinate must be **exactly 10 positions** dot-separated (e.g., `1.0.0.0.0.0.0.0.0.0`). Short coordinates like `1.1` return HTTP 406.

**Response:**
```json
[{
  "status": "SUCCESS",
  "object": {
    "responseStatusCode": 0,
    "productId": 17100009,
    "coordinate": "1.0.0.0.0.0.0.0.0.0",
    "vectorId": 1,
    "frequencyCode": 9,
    "scalarFactorCode": 0,
    "decimals": 0,
    "terminated": 0,
    "SeriesTitleEn": "Canada",
    "SeriesTitleFr": "Canada",
    "memberUomCode": 249
  }
}]
```

---

#### getSeriesInfoFromVector

| Property | Value |
|----------|-------|
| URL | `/t1/wds/rest/getSeriesInfoFromVector` |
| Method | POST |
| Content-Type | `application/json` |
| Body | `[{"vectorId": 2}]` |
| Batch | Yes |

**Response:** Same schema as `getSeriesInfoFromCubePidCoord`. Maps vectorId to productId + coordinate.

**Error case (invalid vectorId):** Returns HTTP 200 with `responseStatusCode: 4` and null fields.

---

### 1.4 Data Retrieval Methods

All data methods return the same **data point schema:**

```json
{
  "refPer": "2025-04-01",
  "refPer2": "",
  "refPerRaw": "2025-04-01",
  "refPerRaw2": "",
  "value": 41604555,
  "decimals": 0,
  "scalarFactorCode": 0,
  "symbolCode": 0,
  "statusCode": 0,
  "securityLevelCode": 0,
  "releaseTime": "2025-12-17T08:30",
  "frequencyCode": 9
}
```

#### getDataFromCubePidCoordAndLatestNPeriods

| Property | Value |
|----------|-------|
| URL | `/t1/wds/rest/getDataFromCubePidCoordAndLatestNPeriods` |
| Method | POST |
| Body | `[{"productId": 17100009, "coordinate": "1.0.0.0.0.0.0.0.0.0", "latestN": 3}]` |
| Batch | Yes |

**Response:**
```json
[{
  "status": "SUCCESS",
  "object": {
    "responseStatusCode": 0,
    "productId": 17100009,
    "coordinate": "1.0.0.0.0.0.0.0.0.0",
    "vectorId": 1,
    "vectorDataPoint": [ /* data point objects */ ]
  }
}]
```

---

#### getDataFromVectorsAndLatestNPeriods

| Property | Value |
|----------|-------|
| URL | `/t1/wds/rest/getDataFromVectorsAndLatestNPeriods` |
| Method | POST |
| Body | `[{"vectorId": 1, "latestN": 3}]` |
| Batch | Yes |

Same response structure as above.

---

#### getBulkVectorDataByRange

| Property | Value |
|----------|-------|
| URL | `/t1/wds/rest/getBulkVectorDataByRange` |
| Method | POST |
| Body format | **Plain object** (NOT array) |
| Body | `{"vectorIds": [1, 2], "startDataPointReleaseDate": "2025-12-01T08:30", "endDataPointReleaseDate": "2026-02-09T08:30"}` |

**Critical difference:** This method takes a plain object body, NOT an array like other POST methods. Filters by **release date** (when data was published), not reference period.

**Response:** Array of status wrappers with `vectorDataPoint` arrays.

---

#### getDataFromVectorByReferencePeriodRange

| Property | Value |
|----------|-------|
| URL | `/t1/wds/rest/getDataFromVectorByReferencePeriodRange` |
| Method | **GET** |
| Parameters | `vectorIds=1,2&startRefPeriod=2025-01-01&endReferencePeriod=2025-12-31` |

**Note:** This is a GET method (unlike most data methods). Filters by **reference period** (the time the data describes).

**Response:** Array of status wrappers with `vectorDataPoint` arrays.

---

#### getChangedSeriesDataFromCubePidCoord

| Property | Value |
|----------|-------|
| URL | `/t1/wds/rest/getChangedSeriesDataFromCubePidCoord` |
| Method | POST |
| Body | `[{"productId": 17100009, "coordinate": "1.0.0.0.0.0.0.0.0.0"}]` |

Returns data points for series that changed since last release. Returns HTTP 404 with error message if no changes exist.

---

#### getChangedSeriesDataFromVector

| Property | Value |
|----------|-------|
| URL | `/t1/wds/rest/getChangedSeriesDataFromVector` |
| Method | POST |
| Body | `[{"vectorId": 1}]` |

Same behavior as `getChangedSeriesDataFromCubePidCoord`.

---

### 1.5 Bulk Download Methods

#### getFullTableDownloadCSV

| Property | Value |
|----------|-------|
| URL | `/t1/wds/rest/getFullTableDownloadCSV/{productId}/{lang}` |
| Method | GET |
| Parameters | `productId` (8-digit), `lang` (`en` or `fr`) |

**Response:**
```json
{"status": "SUCCESS", "object": "https://www150.statcan.gc.ca/n1/tbl/csv/17100009-eng.zip"}
```

**Warning:** Does NOT validate that the productId exists. Always returns SUCCESS with a constructed URL. The URL itself may 404 if the table doesn't exist.

French variant: returns `-fra.zip` suffix.

---

#### getFullTableDownloadSDMX

| Property | Value |
|----------|-------|
| URL | `/t1/wds/rest/getFullTableDownloadSDMX/{productId}` |
| Method | GET |
| Parameters | `productId` (8-digit) |

**Response:**
```json
{"status": "SUCCESS", "object": "https://www150.statcan.gc.ca/n1/tbl/sdmx/17100009-SDMX.zip"}
```

Same validation caveat as CSV variant.

---

### Product ID Format

| Format | Example | Usage |
|--------|---------|-------|
| 10-digit integer | `1710000901` | WDS API `productId`, table viewer `pid` parameter |
| 8-digit integer | `17100009` | Download URLs, `getFullTableDownload*` path parameter |
| Formatted | `17-10-0009-01` | Human-readable display |

Conversion: 8-digit = first 8 digits of 10-digit (drops the 2-digit view suffix, usually `01`).

### Coordinate Format

Coordinates are **10-position dot-separated strings** where each position corresponds to a member ID within a dimension (1-indexed). Unused dimensions are `0`.

Example: `1.0.0.0.0.0.0.0.0.0` = member 1 of dimension 1, all others default.

---

## 2. Table Viewer Download Endpoints

These are Struts action endpoints used by the table viewer page. They return file downloads, not JSON.

### 2.1 DB Loading CSV

| Property | Value |
|----------|-------|
| URL | `/t1/tbl1/en/dtl!downloadDbLoadingData-nonTraduit.action` |
| Method | GET |
| Response | `text/csv;charset=UTF-8` |

**Parameters:**

| Parameter | Required | Example | Description |
|-----------|----------|---------|-------------|
| `pid` | Yes | `1710000901` | 10-digit Product ID |
| `latestN` | Yes | `3` | Number of most recent periods |
| `startDate` | No | `20200101` | Start date (use instead of latestN) |
| `endDate` | No | `20251001` | End date |
| `csvLocale` | Yes | `en` | Language (`en` or `fr`) |
| `selectedMembers` | Yes | `%5B%5B1%2C2%2C3%5D%5D` | URL-encoded JSON array of member IDs per dimension |

**Critical:** `selectedMembers` must be URL-encoded. Unencoded brackets `[[1]]` return HTTP 400.

**Response CSV columns:**
```
REF_DATE, GEO, DGUID, UOM, UOM_ID, SCALAR_FACTOR, SCALAR_ID,
VECTOR, COORDINATE, VALUE, STATUS, SYMBOL, TERMINATED, DECIMALS
```

This is a flat, database-ready format -- ideal for bulk loading.

---

### 2.2 Cube Metadata CSV

| Property | Value |
|----------|-------|
| URL | `/t1/tbl1/en/dtl!downloadCubeMetaData-nonTraduit.action` |
| Method | GET |
| Response | `text/csv;charset=UTF-8` |
| Content-Disposition | `attachment;filename="{PID}_MetaData.csv"` |

**Parameters:**

| Parameter | Required | Example | Description |
|-----------|----------|---------|-------------|
| `pid` | Yes | `1710000901` | 10-digit Product ID |
| `csvLocale` | Yes | `en` | Language |

**Response structure (multi-section CSV):**
1. **Cube header:** Title, Product Id, CANSIM Id, URL, Notes, Archive Status, Frequency, Start/End periods, Dimension count
2. **Dimension definitions:** Per dimension: ID, name, notes
3. **Member listings:** Per dimension: member name, classification code, member ID, parent member ID, terminated status, notes

---

### 2.3 Direct File Downloads

#### Full Table CSV ZIP

| Property | Value |
|----------|-------|
| URL | `https://www150.statcan.gc.ca/n1/tbl/csv/{8-digit-PID}-eng.zip` |
| Method | GET |
| Response | `application/zip` |
| Authentication | None |

Example: `https://www150.statcan.gc.ca/n1/tbl/csv/17100009-eng.zip` (29,940 bytes)

French: replace `-eng.zip` with `-fra.zip`.

#### Full Table SDMX ZIP

| Property | Value |
|----------|-------|
| URL | `https://www150.statcan.gc.ca/n1/tbl/sdmx/{8-digit-PID}-SDMX.zip` |
| Method | GET |
| Response | `application/zip` |

Example: `https://www150.statcan.gc.ca/n1/tbl/sdmx/17100009-SDMX.zip` (34,724 bytes)

---

## 3. Census Profile SDMX API

**Base URL:** `https://api.statcan.gc.ca/census-recensement/profile/sdmx/rest/`

This is a fully separate API system, SDMX-compliant, hosted on `api.statcan.gc.ca`. It provides programmatic access to 2021 Census Profile data.

### General Characteristics

| Property | Value |
|----------|-------|
| Authentication | None required |
| Protocol | HTTPS |
| Standard | SDMX RESTful API (ISO 17369:2013) |
| Agency ID | `STC_CP` |
| Output formats | CSV, SDMX-JSON, SDMX-ML (XML) |
| Content negotiation | Accept header or `?format=` parameter |

### Data Query Syntax

```
https://api.statcan.gc.ca/census-recensement/profile/sdmx/rest/data/{flowRef}/{key}?{parameters}
```

#### flowRef

Format: `{agencyId},{dataflowId},{version}` or just `{dataflowId}` (defaults to latest version).

Example: `STC_CP,DF_PR,1.3` or just `DF_PR`

#### Available Dataflows

| Dataflow | Geographic Level |
|----------|-----------------|
| `DF_ADA` | Aggregate dissemination areas |
| `DF_CD` | Census divisions |
| `DF_CMACA` | Census metropolitan areas and census agglomerations |
| `DF_CSD` | Census subdivisions (municipalities) |
| `DF_CT` | Census tracts |
| `DF_DA` | Dissemination areas |
| `DF_DCSD` | Dissolved census subdivisions |
| `DF_DPL` | Designated places |
| `DF_ER` | Economic regions |
| `DF_FED` | Federal electoral districts (v1.3 = 2013 Order, v2.0 = 2023 Order) |
| `DF_FSA` | Forward sortation areas |
| `DF_HR` | Health regions |
| `DF_POPCNTR` | Population centres |
| `DF_PR` | Canada, provinces and territories |

#### Key Format

Five dimensions in order: `{frequency}.{geography}.{gender}.{characteristic}.{statistic}`

| Position | Dimension | Example Values |
|----------|-----------|---------------|
| 1 | Frequency | `A5` (every 5 years) |
| 2 | Geography | `2021A000235` (Ontario), `2021A000224` (Quebec) |
| 3 | Gender | `1` (total), `2` (male), `3` (female) |
| 4 | Characteristic | `1` (Population 2021), omit for all |
| 5 | Statistic | `1` (counts) |

**Wildcarding:** Omit a dimension value to get all values. Example: `A5.2021A000235.1..1` = all characteristics for Ontario.

**OR operator:** Use `+` between values. Example: `A5.2021A000235+2021A000224.1..1` = Ontario and Quebec.

#### Parameters

| Parameter | Values | Description |
|-----------|--------|-------------|
| `format` | `csv`, `jsondata` | Output format (or use Accept header) |
| `detail` | `full`, `dataonly`, `serieskeysonly`, `nodata` | Amount of detail |

#### Example Requests

**CSV -- Ontario population:**
```
GET https://api.statcan.gc.ca/census-recensement/profile/sdmx/rest/data/STC_CP,DF_PR/A5.2021A000235.1.1.1?format=csv
```

**Response CSV columns:**
```
DATAFLOW, FREQ, REF_AREA, GENDER, CHARACTERISTIC, STATISTIC,
TIME_PERIOD, OBS_VALUE, DECIMALS, FLAG, TOPIC, NOTE, RELEASE_DATE,
GEO_LEVEL, ALT_GEO_CODE, GEO_DESC, PROV_TERR, DATA_QUALITY_FLAG,
TNR_LF, TNR_SF, CI_LOW, CI_HIGH
```

**JSON -- Same query:**
```
GET https://api.statcan.gc.ca/census-recensement/profile/sdmx/rest/data/STC_CP,DF_PR/A5.2021A000235.1.1.1?format=jsondata
```

### Metadata Query Syntax

```
https://api.statcan.gc.ca/census-recensement/profile/sdmx/rest/{resource}/{agencyID}/{resourceID}/{version}?detail=value&references=value
```

**Resources:** `datastructure`, `codelist`, `dataflow`

**Example -- List all dataflows:**
```
GET https://api.statcan.gc.ca/census-recensement/profile/sdmx/rest/dataflow/STC_CP/all/latest
```

**Example -- Get geography codelist:**
```
GET https://api.statcan.gc.ca/census-recensement/profile/sdmx/rest/codelist/STC_CP/CL_GEO_CMACA/latest
```

### Error Codes

| HTTP Code | Meaning |
|-----------|---------|
| 200 | Success |
| 304 | No changes (with `If-Modified-Since`) |
| 400 | Syntax error in query |
| 404 | No results matching query |
| 406 | Unsupported representation format |
| 500 | Internal server error |
| 501 | Feature not implemented |
| 503 | Service unavailable |

---

## 4. Census Profile Bulk Downloads

**Base URL:** `https://www12.statcan.gc.ca/census-recensement/2021/dp-pd/prof/details/download-telecharger/comp/GetFile.cfm`

### Parameters

| Parameter | Required | Values | Description |
|-----------|----------|--------|-------------|
| `Lang` | Yes | `E`, `F` | Language |
| `FILETYPE` | Yes | `CSV`, `TAB`, `IVT` | File format |
| `GEONO` | Yes | See table | Geographic level code |

### Geographic Level Codes (GEONO)

| GEONO | Geographic Level | CSV Size |
|-------|-----------------|----------|
| `001` | Canada, provinces and territories | 719 KB |
| `002` | CMAs and CAs | 6,796 KB |
| `003` | CMAs, CAs and CSDs | 44,387 KB |
| `004` | Census divisions | 12,317 KB |
| `005` | Canada/PT/CD/CSD (all) | 192,261 KB |
| `006` | Canada/PT/CD/CSD/DA (all) | 2,200,674 KB (~2.1 GB) |
| `006_Atlantic_Atlantique` | DAs -- Atlantic only | 185,381 KB |
| `006_Quebec` | DAs -- Quebec only | 528,170 KB |
| `006_Ontario` | DAs -- Ontario only | 739,278 KB |
| `006_Prairies` | DAs -- Prairies only | 436,604 KB |
| `006_BC_CB` | DAs -- BC only | 299,852 KB |
| `006_Territories_Territoires` | DAs -- Territories only | 11,614 KB |
| `007` | CMAs, tracted CAs and census tracts | 243,868 KB |
| `008` | Economic regions | 4,112 KB |
| `009` | Population centres | 38,782 KB |
| `010` | FEDs (2013 Representation Order) | 15,866 KB |
| `011` | Designated places | 54,961 KB |
| `012` | Aggregate dissemination areas | 206,714 KB |
| `013` | Forward sortation areas | 66,580 KB |
| `014` | Dissolved census subdivisions | 4,736 KB |
| `015` | Health regions | 6,059 KB |
| `016`-`028` | CSDs by province (NL through NU) | Varies |
| `029` | FEDs (2023 Representation Order) | 16,068 KB |

### Census Profile Page URLs

**Search:**
```
https://www12.statcan.gc.ca/census-recensement/2021/dp-pd/prof/search-recherche/lst/results-resultats.cfm?Lang=E&GEOCODE={2-digit province}
```

**Detail:**
```
https://www12.statcan.gc.ca/census-recensement/2021/dp-pd/prof/details/page.cfm?Lang=E&DGUIDList={DGUID}&GENDERList=1,2,3&STATISTICList=1,4&HEADERList=0
```

**DGUID format:** `{census year}{geo type code}{geo code}` (e.g., `2021A000235` = Ontario)

---

## 5. PUMF Downloads

**No API.** PUMFs are discovered via the search/filter system or catalogue browsing.

| Property | Value |
|----------|-------|
| Catalogue URL | `https://www150.statcan.gc.ca/n1/en/catalogue/{catalogue-id}` |
| Download URL | `https://www150.statcan.gc.ca/n1/pub/{cat-id-lower}/{issue}/{YYYY-MM}-{FORMAT}.zip` |
| Authentication | None |
| Formats | CSV, PRN (fixed-width) |

Example: `https://www150.statcan.gc.ca/n1/pub/71m0001x/2021001/2026-01-CSV.zip`

---

## 6. Search/Filter System

**No API.** The search system at `https://www150.statcan.gc.ca/n1/en/type/data` is entirely server-side rendered. Filtering, sorting, and pagination are controlled via URL query parameters that trigger full page reloads.

### URL Parameters

| Parameter | Example | Description |
|-----------|---------|-------------|
| `subject_levels` | `32` | Filter by subject code |
| `geoname` | `A0000` | Filter by geographic level |
| `freq` | `6` | Filter by frequency code |
| `sourcecode` | `3701` | Filter by survey/program code |
| `portlet_levels` | `98P` | Census of Population filter |
| `archived` | `2` | Content freshness (2 = latest only) |
| `p` | `1-All` | Pagination: `{page_offset}-{tab_name}` |

### Pagination

- 10 results per page (configurable to 25, 50, 100 via form)
- Page offset is 0-indexed: `p=0-All` = page 1, `p=1-All` = page 2
- Tab names: `All`, `tables`, `profiles`, `maps`, `publc`, `dataviz`
- Total pages: 1,314 at 10 per page (13,131 total results)

### Alternative for Programmatic Access

Use WDS `getAllCubesListLite` for the table catalog instead of scraping the search system.

---

## 7. Data Visualization Endpoints

Visualizations are the only pages making live AJAX calls. Each visualization is custom-built with its own data sources.

### Static JSON Data Files

| URL Pattern | Description |
|-------------|-------------|
| `/n1/pub/{cat-id}/{issue}/data/canada.json` | National-level data |
| `/n1/pub/{cat-id}/{issue}/data/cma3.json` | CMA-level data |
| `/n1/dai-quo/ssi/homepage/schedule-key_indicators-eng.json` | Release schedule |

### Live WDS API Calls

Visualization pages call WDS data methods (primarily `getDataFromCubePidCoordAndLatestNPeriods`) to fetch current data points.

---

## 8. Geospatial Services

### Data-to-Map

| Property | Value |
|----------|-------|
| URL | `https://www150.statcan.gc.ca/g1/datatomap/index.html` |
| Parameters | `action=wf_identify&value={'layers':[{'values':['{DGUID}'],'id':'{GeoLevel}'}]}` |

### GeoSearch

| Property | Value |
|----------|-------|
| URL | `https://www12.statcan.gc.ca/census-recensement/2021/geo/maps-cartes/geosearch-georecherche/index2021-eng.cfm` |
| Parameters | `LANG=E&client=census&DGUID={DGUID}` |

---

## 9. Summary: API Landscape

| API System | Base URL | Auth | Format | Scope |
|------------|----------|------|--------|-------|
| **WDS REST API** | `www150.statcan.gc.ca/t1/wds/rest/` | None | JSON | 8,073 tables: catalog, metadata, data, downloads |
| **Census SDMX API** | `api.statcan.gc.ca/census-recensement/profile/sdmx/rest/` | None | CSV/JSON/XML | Census Profile: 15 geo dataflows, ~2,600 characteristics |
| **Table downloads** | `www150.statcan.gc.ca/n1/tbl/csv/` | None | ZIP(CSV) | Pre-packaged full table files |
| **SDMX downloads** | `www150.statcan.gc.ca/n1/tbl/sdmx/` | None | ZIP(XML) | Pre-packaged SDMX files |
| **Census downloads** | `www12.statcan.gc.ca/.../GetFile.cfm` | None | CSV/TAB/IVT | Census profile bulk files by geo level |
| **Table viewer actions** | `www150.statcan.gc.ca/t1/tbl1/en/dtl!*.action` | None | CSV | Filtered data + metadata exports |
| **PUMF downloads** | `www150.statcan.gc.ca/n1/pub/` | None | ZIP(CSV/PRN) | Microdata files |
| **Search** | `www150.statcan.gc.ca/n1/en/type/data` | None | HTML | No API -- URL params only |
