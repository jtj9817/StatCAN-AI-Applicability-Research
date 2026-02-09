# Current Directives

> Updated: February 2026

## Completed

1. **Repository initialization** -- Git repo created with README, LICENSE, `.gitignore`, and project directory structure.
2. **RAG fundamentals documentation** -- First-principles explanation of embeddings, vector databases, and retrieval pipelines documented in `docs/rag-first-principles.md`.
3. **RAG tooling evaluation** -- Research on candidate embedding models (BGE-M3, EmbeddingGemma-300M, mxbai-embed-large-v1, keyword-encoder), vector databases (zvec, pgvector), and rerankers (jina-reranker-v3, mxbai-rerank-base-v2) documented in `docs/rag-tooling-evaluation.md`.
4. **StatCAN data catalog** -- Comprehensive catalog of 13,127 data products across 5 types, 31 subjects, 32 geographic levels, 12 frequencies, 609 surveys, and 15 WDS API methods. Documented in `catalog/statcan-data-catalog.md`.
5. **Network traffic analysis** -- Playwright MCP network monitoring across all StatCAN product types (Tables, PUMFs, Profiles, Visualizations, Search). Key findings: site is overwhelmingly server-side rendered (Java Struts + ColdFusion); WDS REST API at `/t1/wds/rest/` is the only live JSON API (16 methods, no auth); search/filter has no API (URL params with full page reloads); census profiles on separate `www12.statcan.gc.ca` infrastructure; visualizations are the only pages making live AJAX calls. Documented in `docs/statcan-network-analysis.md`.

---

## Active Directives

### Directive 2: Thorough API & Method Analysis

**Objective:** Fully document every API method and data retrieval mechanism StatCAN uses, beyond the publicly documented WDS.

**Scope:**
- **WDS API (documented):** Deep-dive into all 15 methods -- actual request/response examples, parameter formats, error handling, rate behavior
- **Undocumented/internal APIs:** Endpoints discovered via network monitoring that power the website but aren't in the public WDS docs
- **SDMX endpoints:** How SDMX requests are structured and what metadata they return
- **Search API:** How the faceted search at `/n1/en/type/data` resolves filters, pagination, and sorting
- **Census API:** Separate infrastructure at `www12.statcan.gc.ca` -- how census profiles and data are served
- **Geospatial services:** Boundary file endpoints, map tile services

**Analysis per endpoint:**
```
- URL pattern
- HTTP method (GET/POST)
- Required parameters
- Optional parameters
- Request headers (Content-Type, Accept, cookies, tokens)
- Response format (JSON/XML/CSV/SDMX)
- Response structure (schema)
- Pagination mechanism
- Rate limiting behavior (observed)
- Error responses
```

**Deliverable:** `docs/statcan-api-analysis.md` -- complete API reference derived from observation.

---

### Directive 3: Python Scraping Strategy

**Objective:** Plan a Python-based data collection system for StatCAN data, informed by the API analysis from Directives 1 and 2.

**Planning scope:**
- Which APIs to use directly (WDS, SDMX) vs which pages require scraping
- Library selection: `httpx`/`requests` for API calls, `playwright` for JS-rendered pages if needed
- Rate limiting and politeness (respect `robots.txt`, appropriate delays)
- Data storage format for scraped metadata and data (Parquet, SQLite, or raw CSV)
- Incremental update strategy (use `getChangedCubeList` / `getChangedSeriesList` to detect changes)
- Error handling and retry logic
- Mapping scraped data into the catalog schema defined in `catalog/statcan-data-catalog.md`

**Key questions to resolve:**
1. Can all 12,374 tables be bulk-downloaded via WDS `getFullTableDownloadCSV`, or are there size/rate limits?
2. How are PUMFs served -- direct file links or gated downloads?
3. What powers the data visualizations -- embedded data or live API calls?
4. Is there a single metadata endpoint that returns the full catalog, or must it be assembled from multiple calls?

**Deliverable:** `docs/scraping-strategy.md` -- implementation plan with architecture, library choices, and execution order.

---

## Execution Order

```
Directive 1 (Network Analysis)    ✓ COMPLETE
     │
     ▼
Directive 2 (API Deep-Dive)    ← builds on network findings  ◄── NEXT
     │
     ▼
Directive 3 (Scraping Plan)    ← informed by confirmed API behavior
```

Directive 2 will use Playwright MCP network monitoring to deep-dive into each discovered endpoint. Directive 3 is a planning exercise that synthesizes findings into an actionable Python implementation strategy.
