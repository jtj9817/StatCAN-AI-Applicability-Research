# Current Directives

> Updated: February 2026

## Completed

1. **Repository initialization** -- Git repo created with README, LICENSE, `.gitignore`, and project directory structure.
2. **RAG fundamentals documentation** -- First-principles explanation of embeddings, vector databases, and retrieval pipelines documented in `docs/rag-first-principles.md`.
3. **RAG tooling evaluation** -- Research on candidate embedding models (BGE-M3, EmbeddingGemma-300M, mxbai-embed-large-v1, keyword-encoder), vector databases (zvec, pgvector), and rerankers (jina-reranker-v3, mxbai-rerank-base-v2) documented in `docs/rag-tooling-evaluation.md`.
4. **StatCAN data catalog** -- Comprehensive catalog of 13,127 data products across 5 types, 31 subjects, 32 geographic levels, 12 frequencies, 609 surveys, and 15 WDS API methods. Documented in `catalog/statcan-data-catalog.md`.
5. **Network traffic analysis** -- Playwright MCP network monitoring across all StatCAN product types (Tables, PUMFs, Profiles, Visualizations, Search). Key findings: site is overwhelmingly server-side rendered (Java Struts + ColdFusion); WDS REST API at `/t1/wds/rest/` is the only live JSON API (16 methods, no auth); search/filter has no API (URL params with full page reloads); census profiles on separate `www12.statcan.gc.ca` infrastructure; visualizations are the only pages making live AJAX calls. Documented in `docs/statcan-network-analysis.md`.
6. **API & method analysis** -- Live-tested all WDS REST API methods (catalog, metadata, data retrieval, bulk download, change detection, code sets) and discovered a separate Census Profile SDMX API at `api.statcan.gc.ca`. Documented complete request/response schemas, error handling patterns (HTTP 405/406/415/500), coordinate format requirements (10-position mandatory), batch request support, and response wrapper inconsistencies. Also documented table viewer download actions and census bulk download mechanisms with GEONO codes. Documented in `docs/statcan-api-analysis.md`.

---

## Active Directives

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
Directive 2 (API Deep-Dive)       ✓ COMPLETE
     │
     ▼
Directive 3 (Scraping Plan)    ← informed by confirmed API behavior  ◄── NEXT
```

Directive 3 is a planning exercise that synthesizes findings from Directives 1 and 2 into an actionable Python implementation strategy.
