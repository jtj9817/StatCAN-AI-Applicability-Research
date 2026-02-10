# StatCAN Python Data Collection Strategy

> Directive 3 Deliverable — February 2026
> Informed by: Network traffic analysis (Directive 1), API & method analysis (Directive 2)

## Executive Summary

StatCAN's data can be collected almost entirely through **two REST APIs and direct file downloads** — no HTML scraping is needed for data tables, census profiles, or PUMFs. The system decomposes into four independent collection pipelines:

1. **Tables** (8,073 cubes) — WDS API for catalog/metadata, direct ZIP downloads for data
2. **Census Profiles** (284 products) — Census SDMX API + bulk CSV downloads
3. **PUMFs** (157 products) — Direct ZIP downloads (discovery requires HTML parsing)
4. **Visualizations** (246 products) — Skip (custom-built, no generalizable collection path)

Python stack: `httpx` for all HTTP, `polars` for CSV processing, SQLite for metadata catalog, Parquet for data storage.

---

## 1. Key Questions Resolved

### Q1: Can all tables be bulk-downloaded via `getFullTableDownloadCSV`?

**Yes, with caveats.** The API always returns `SUCCESS` with a constructed URL — it does not validate the PID. The actual ZIP may 404 for archived/inactive tables. Strategy:

- Get valid PIDs from `getAllCubesListLite` (8,073 entries)
- Filter by `archived != "1"` to skip archived tables (reduces to ~6,000 active)
- Use `getFullTableDownloadCSV/{8-digit-PID}/en` to get download URLs
- Handle 404s gracefully — some tables are too large or have been removed
- No observed size limits on individual downloads (largest tables are ~200MB zipped)

### Q2: How are PUMFs served?

**Direct ZIP downloads, no gating.** URL pattern: `/n1/pub/{cat-id-lower}/{issue}/{YYYY-MM}-CSV.zip`. No authentication, no CAPTCHA, no registration wall. However, there is **no API for PUMF discovery** — catalogue IDs and issue numbers must be scraped from the search/filter HTML pages or maintained manually.

### Q3: What powers the data visualizations?

**Mix of static JSON files and live WDS API calls.** Each visualization is custom-built with its own data source structure. There is no generalizable collection path — skip these for automated collection and instead note which source tables they reference (available in the visualization metadata).

### Q4: Is there a single metadata endpoint for the full catalog?

**Yes: `getAllCubesListLite`** returns the full 8,073-table inventory in a single GET request (~2MB JSON). For detailed per-table metadata (dimensions, members, footnotes), use `getCubeMetadata` in batched POST requests. Reference lookups (frequency codes, UOM codes, etc.) come from `getCodeSets`.

---

## 2. Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Orchestrator                            │
│  (sequential pipeline runner with checkpoint/resume)        │
└──────────┬──────────┬──────────┬──────────┬─────────────────┘
           │          │          │          │
     ┌─────▼────┐ ┌───▼────┐ ┌──▼───┐ ┌───▼────────┐
     │ Catalog  │ │ Tables │ │Census│ │   PUMFs    │
     │ Sync     │ │ Fetch  │ │Fetch │ │   Fetch    │
     └─────┬────┘ └───┬────┘ └──┬───┘ └───┬────────┘
           │          │         │          │
     ┌─────▼──────────▼─────────▼──────────▼──────────┐
     │              Storage Layer                      │
     │  SQLite (catalog/metadata)  Parquet (data)      │
     └────────────────────────────────────────────────┘
```

### Pipeline Execution Order

```
1. Catalog Sync        →  getAllCubesListLite + getCodeSets → SQLite
2. Metadata Enrichment →  getCubeMetadata (batched) → SQLite
3. Table Downloads     →  getFullTableDownloadCSV → ZIP → Parquet
4. Census Downloads    →  SDMX API + bulk CSV files → Parquet
5. PUMF Discovery      →  HTML parse search pages → SQLite catalog
6. PUMF Downloads      →  Direct ZIP downloads → Parquet
```

Steps 1–2 must run before 3. Steps 4–6 are independent and can run in parallel with 3.

---

## 3. Library Selection

| Library | Version | Purpose |
|---------|---------|---------|
| `httpx` | 0.27+ | All HTTP requests (async support, connection pooling, HTTP/2) |
| `polars` | 1.x | CSV → Parquet conversion, data processing |
| `sqlite3` | stdlib | Metadata catalog (no external dependency) |
| `zipfile` | stdlib | Extract downloaded ZIPs |
| `tenacity` | 9.x | Retry with exponential backoff |
| `tqdm` | 4.x | Progress bars for long-running downloads |

### Why not `requests`?

`httpx` provides async support (critical for parallelizing 8,000+ downloads within rate limits), connection pooling, HTTP/2, and a near-identical sync API as fallback. No reason to use `requests`.

### Why not `pandas`?

`polars` is faster for CSV reading/writing, has lower memory usage, native Parquet support, and handles StatCAN's CSV quirks (mixed types, large files) better. No dependency on NumPy.

### Why not `playwright` (Python)?

Not needed. All data access is via REST APIs and direct file downloads. No JavaScript-rendered pages need to be scraped for data collection. The only HTML parsing needed (PUMF discovery) is simple enough for `httpx` + string parsing or `selectolax`.

---

## 4. Pipeline Details

### 4.1 Catalog Sync

**Source:** WDS API `getAllCubesListLite` + `getCodeSets`

```
GET https://www150.statcan.gc.ca/t1/wds/rest/getAllCubesListLite
GET https://www150.statcan.gc.ca/t1/wds/rest/getCodeSets
```

**Output:** SQLite database with tables:

```sql
CREATE TABLE cubes (
    product_id    INTEGER PRIMARY KEY,  -- 10-digit PID
    cansim_id     TEXT,
    title_en      TEXT NOT NULL,
    title_fr      TEXT NOT NULL,
    start_date    TEXT,  -- ISO 8601
    end_date      TEXT,
    release_time  TEXT,
    archived      TEXT,  -- "1" = archived, "2" = active
    frequency_code INTEGER,
    subject_codes TEXT,  -- JSON array
    survey_codes  TEXT,  -- JSON array
    issue_date    TEXT,
    fetched_at    TEXT   -- when we last synced this entry
);

CREATE TABLE code_sets (
    set_name TEXT NOT NULL,
    code     INTEGER NOT NULL,
    desc_en  TEXT,
    desc_fr  TEXT,
    PRIMARY KEY (set_name, code)
);
```

**Frequency:** Run daily. Response is ~2MB, takes <5 seconds.

**Change detection:** After initial sync, use `getChangedCubeList/{date}` to detect which tables were updated since last run. Only re-download changed tables.

---

### 4.2 Metadata Enrichment

**Source:** WDS API `getCubeMetadata` (POST, batched)

```
POST https://www150.statcan.gc.ca/t1/wds/rest/getCubeMetadata
Body: [{"productId": 17100009}, {"productId": 17100010}, ...]
```

**Batching strategy:**
- POST body accepts arrays — batch 50 PIDs per request
- 8,073 cubes / 50 = 162 requests
- At 10 req/s (conservative, limit is 25/s): ~16 seconds total
- Store full metadata JSON as a column (dimensions, members, footnotes are complex nested structures)

**Output:** Additional SQLite columns:

```sql
ALTER TABLE cubes ADD COLUMN nb_series INTEGER;
ALTER TABLE cubes ADD COLUMN nb_datapoints INTEGER;
ALTER TABLE cubes ADD COLUMN metadata_json TEXT;  -- full getCubeMetadata response
ALTER TABLE cubes ADD COLUMN metadata_fetched_at TEXT;
```

**Frequency:** Run once for initial population, then only for changed cubes.

---

### 4.3 Table Downloads

**Source:** Direct ZIP downloads

```
GET https://www150.statcan.gc.ca/n1/tbl/csv/{8-digit-PID}-eng.zip
```

**Process:**

1. For each active cube in SQLite catalog:
   - Derive 8-digit PID: `product_id // 100`
   - Download ZIP from known URL pattern (skip `getFullTableDownloadCSV` API call — the URL is deterministic)
   - Extract CSV from ZIP
   - Convert to Parquet with `polars`
   - Store at `data/tables/{8-digit-PID}/data.parquet`
   - Store metadata CSV at `data/tables/{8-digit-PID}/metadata.csv`
2. Track download state in SQLite:

```sql
CREATE TABLE download_log (
    product_id    INTEGER PRIMARY KEY,
    download_url  TEXT,
    zip_size      INTEGER,
    status        TEXT,  -- 'success' | 'failed_404' | 'failed_other'
    error_message TEXT,
    downloaded_at TEXT,
    parquet_path  TEXT
);
```

**Concurrency:** 5 concurrent downloads (conservative — well under 25 req/s limit). Use `httpx.AsyncClient` with `asyncio.Semaphore(5)`.

**Estimated volume:**
- ~6,000 active tables
- Average ZIP size: ~50KB (median); some tables are 100MB+
- Total estimated: ~5–10 GB of ZIPs, ~15–30 GB uncompressed CSV, ~5–10 GB Parquet
- At 5 concurrent downloads: ~20–30 minutes for all tables

**Error handling:**
- HTTP 404 → mark as `failed_404` in download_log, continue
- HTTP 5xx → retry 3x with exponential backoff (2s, 4s, 8s)
- Timeout (>60s) → retry once, then mark failed
- Corrupted ZIP → log error, mark failed

---

### 4.4 Census Profile Downloads

**Two complementary sources:**

#### A. Census SDMX API (structured queries)

```
GET https://api.statcan.gc.ca/census-recensement/profile/sdmx/rest/data/DF_PR/A5...1..1?format=csv
```

Best for: targeted queries across specific geographies and characteristics. Use for incremental updates and specific data pulls.

#### B. Bulk CSV Downloads (full geographic levels)

```
GET https://www12.statcan.gc.ca/census-recensement/2021/dp-pd/prof/details/download-telecharger/comp/GetFile.cfm?Lang=E&FILETYPE=CSV&GEONO=001
```

Best for: initial full collection. Download all 30+ GEONO files.

**Strategy:** Start with bulk downloads for initial population, then use SDMX API for targeted updates.

**Output:** `data/census/{year}/{geono}/profile.parquet`

**Volume:** ~2.5 GB total CSV across all geographic levels (GEONO 006 alone is 2.1 GB).

---

### 4.5 PUMF Discovery & Download

**Discovery:** No API exists. Must parse HTML from the search/filter system.

```
GET https://www150.statcan.gc.ca/n1/en/type/data?p={page}-publc
```

- 157 PUMF products / 10 per page = 16 pages to parse
- Extract: catalogue ID, title, issue number, available formats
- Store in SQLite:

```sql
CREATE TABLE pumfs (
    catalogue_id TEXT PRIMARY KEY,  -- e.g., "71M0001X"
    title_en     TEXT,
    title_fr     TEXT,
    issues       TEXT,  -- JSON array of {issue, date, formats}
    discovered_at TEXT
);
```

**Download:** For each issue:

```
GET https://www150.statcan.gc.ca/n1/pub/{cat-id-lower}/{issue}/{YYYY-MM}-CSV.zip
```

**Output:** `data/pumfs/{catalogue-id}/{issue}/data.parquet`

**Volume:** Varies widely. LFS monthly PUMFs are ~5MB each; census PUMFs can be 500MB+. Estimate ~10–20 GB total.

---

## 5. Rate Limiting & Politeness

### Hard Limits

| Constraint | Value | Source |
|------------|-------|--------|
| Per-IP rate limit | 25 req/s | WDS API documentation |
| Global rate limit | 50 req/s | WDS API documentation |
| Update window | 12:00 AM – 8:30 AM EST | Data refresh, some endpoints return 409 |

### Implementation

```python
# Rate limiter: token bucket at 10 req/s (40% of limit for safety margin)
import asyncio

class RateLimiter:
    def __init__(self, rate: float = 10.0):
        self.rate = rate
        self.semaphore = asyncio.Semaphore(int(rate))

    async def acquire(self):
        await self.semaphore.acquire()
        asyncio.get_event_loop().call_later(1.0 / self.rate, self.semaphore.release)
```

### Politeness Rules

- **Respect `robots.txt`** — check before first request to each host
- **User-Agent:** Set a descriptive UA: `StatCAN-Research/1.0 (academic research; contact@example.com)`
- **Scheduling:** Run bulk downloads between 9:00 AM and 11:59 PM EST (avoid update window)
- **Backoff:** On HTTP 429 or 503, back off exponentially (starting 30s, max 5 min)
- **Connection reuse:** Use `httpx.AsyncClient` with persistent connections (avoid connection churn)

---

## 6. Data Storage Format

### Metadata: SQLite

- Single file: `catalog/statcan.db`
- Schema as defined in sections 4.1–4.5
- Benefits: zero infrastructure, SQL queries for filtering/joining, ACID, portable
- Production migration path: dump to pgvector when RAG pipeline is ready

### Data: Parquet

- Directory structure: `data/{type}/{id}/{file}.parquet`
- Benefits: columnar compression (5–10x smaller than CSV), type-safe, fast reads with polars
- Compression: `zstd` (best ratio for tabular data)
- Partitioning: one Parquet file per table/PUMF (most are small enough)

### Directory Layout

```
data/
├── tables/
│   ├── 17100009/
│   │   ├── data.parquet          # table data
│   │   └── metadata.csv          # cube metadata CSV
│   ├── 17100010/
│   │   └── ...
│   └── ...
├── census/
│   ├── 2021/
│   │   ├── 001/                  # GEONO = Canada/PT
│   │   │   └── profile.parquet
│   │   ├── 002/                  # GEONO = CMAs/CAs
│   │   │   └── profile.parquet
│   │   └── ...
│   └── ...
├── pumfs/
│   ├── 71m0001x/
│   │   ├── 2021001/
│   │   │   └── data.parquet
│   │   └── ...
│   └── ...
└── raw/                          # temporary: downloaded ZIPs before processing
    └── ...

catalog/
└── statcan.db                    # SQLite metadata database
```

---

## 7. Incremental Update Strategy

### Daily (automated)

1. **Catalog sync:** `getAllCubesListLite` — refresh full cube list (~2MB, <5s)
2. **Change detection:** `getChangedCubeList/{yesterday}` — get list of updated PIDs
3. **Selective re-download:** Only re-download changed tables
4. **Log:** Record changes in `download_log` table

### Weekly

1. **PUMF discovery:** Re-parse search pages for new PUMF releases
2. **Census check:** Query SDMX API for updated dataflows

### On Census Release (every 5 years)

1. **Full census bulk download:** All GEONO files
2. **SDMX metadata refresh:** New dataflows, codelists

### Implementation

```python
# Pseudocode for daily update
async def daily_update(db: sqlite3.Connection, client: httpx.AsyncClient):
    # 1. Sync catalog
    cubes = await client.get(WDS_BASE + "getAllCubesListLite")
    upsert_cubes(db, cubes.json())

    # 2. Find changed tables
    yesterday = (date.today() - timedelta(days=1)).isoformat()
    changed = await client.get(WDS_BASE + f"getChangedCubeList/{yesterday}")
    changed_pids = [c["productId"] for c in changed.json()["object"]]

    # 3. Re-download changed tables
    for pid in changed_pids:
        pid8 = pid // 100
        url = f"https://www150.statcan.gc.ca/n1/tbl/csv/{pid8}-eng.zip"
        await download_and_convert(client, url, pid8)
```

---

## 8. Error Handling & Retry

### Retry Policy

| Error Type | Action | Max Retries | Backoff |
|------------|--------|-------------|---------|
| HTTP 404 | Log and skip (table doesn't exist) | 0 | — |
| HTTP 409 | Wait until 8:30 AM EST, retry | 1 | Until window closes |
| HTTP 429 | Exponential backoff | 5 | 30s, 60s, 120s, 240s, 300s |
| HTTP 5xx | Exponential backoff | 3 | 2s, 4s, 8s |
| Timeout | Retry with extended timeout | 2 | 60s, 120s |
| Corrupt ZIP | Log and skip | 0 | — |
| JSON decode error | Log and skip | 0 | — |
| Connection error | Retry | 3 | 1s, 2s, 4s |

### Checkpoint/Resume

Every pipeline stage writes progress to SQLite. If the process crashes mid-run:

- **Catalog sync:** Idempotent (full replacement each run)
- **Metadata enrichment:** Track `metadata_fetched_at` per cube; skip already-fetched
- **Table downloads:** Track in `download_log`; skip `status = 'success'` entries
- **PUMF downloads:** Same pattern

No partial state to recover — each unit of work (one table, one PUMF) is atomic.

---

## 9. Module Structure

```
statcan/
├── __init__.py
├── config.py              # URLs, rate limits, paths
├── client.py              # httpx client factory with rate limiting
├── catalog.py             # Catalog sync (getAllCubesListLite, getCodeSets)
├── metadata.py            # Metadata enrichment (getCubeMetadata, batched)
├── tables.py              # Table download + CSV→Parquet conversion
├── census.py              # Census SDMX API + bulk downloads
├── pumfs.py               # PUMF discovery (HTML parse) + downloads
├── storage.py             # SQLite operations, Parquet I/O
├── cli.py                 # CLI entry point (argparse or click)
└── __main__.py            # python -m statcan
```

### CLI Interface

```bash
# Full initial collection
python -m statcan collect --all

# Individual pipelines
python -m statcan catalog sync
python -m statcan metadata enrich
python -m statcan tables download --concurrency 5
python -m statcan census download --geono 001,002,003
python -m statcan pumfs discover
python -m statcan pumfs download

# Incremental update
python -m statcan update --since 2026-02-08

# Status
python -m statcan status
```

---

## 10. Execution Plan

### Phase 1: Foundation (implement first)

1. `config.py` — constants, URL patterns, paths
2. `client.py` — `httpx.AsyncClient` with rate limiting, retry, UA
3. `storage.py` — SQLite schema creation, upsert helpers, Parquet I/O
4. `catalog.py` — `getAllCubesListLite` → SQLite

### Phase 2: Core Data Collection

5. `metadata.py` — batched `getCubeMetadata` → SQLite
6. `tables.py` — ZIP download, extract, CSV → Parquet
7. `cli.py` — wire up commands

### Phase 3: Census & PUMFs

8. `census.py` — bulk CSV download + SDMX API queries
9. `pumfs.py` — HTML discovery + ZIP downloads

### Phase 4: Automation

10. Daily update logic (change detection + selective re-download)
11. Logging, monitoring, error reporting

---

## 11. Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Rate limiting / IP ban | Low | High | 10 req/s (40% of limit), descriptive UA, avoid update window |
| Large tables cause OOM | Medium | Medium | Stream ZIP extraction, process CSV in chunks with polars |
| API changes without notice | Low | Medium | Pin expected response schemas, log schema mismatches |
| Download URLs change format | Low | High | Derive URLs from `getFullTableDownloadCSV` response, not hardcoded patterns |
| Census SDMX API downtime | Low | Low | Fall back to bulk CSV downloads |
| PUMF URL pattern changes | Medium | Low | Re-discover via HTML parsing; URLs change with each release |
| Disk space exhaustion | Medium | Medium | Monitor usage; Parquet compression reduces footprint ~5x vs CSV |

---

## 12. What We're NOT Collecting (and Why)

| Data Type | Count | Reason |
|-----------|-------|--------|
| Data Visualizations | 246 | Custom-built, no generalizable collection path. Source tables are already collected via table downloads. |
| Thematic Maps | 71 | Embedded in custom map viewer, no data API. Boundary files available separately. |
| Search/filter system | — | No API. Catalog is fully covered by `getAllCubesListLite`. |
| Geospatial boundary files | — | Out of scope for this project (focused on statistical data, not GIS). |
| Administrative microdata | — | RDC-only access, not publicly downloadable. |
