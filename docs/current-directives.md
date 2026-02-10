# Current Directives

> Updated: February 2026

## Completed

1. **Repository initialization** -- Git repo created with README, LICENSE, `.gitignore`, and project directory structure.
2. **RAG fundamentals documentation** -- First-principles explanation of embeddings, vector databases, and retrieval pipelines documented in `docs/rag-first-principles.md`.
3. **RAG tooling evaluation** -- Research on candidate embedding models (BGE-M3, EmbeddingGemma-300M, mxbai-embed-large-v1, keyword-encoder), vector databases (zvec, pgvector), and rerankers (jina-reranker-v3, mxbai-rerank-base-v2) documented in `docs/rag-tooling-evaluation.md`.
4. **StatCAN data catalog** -- Comprehensive catalog of 13,127 data products across 5 types, 31 subjects, 32 geographic levels, 12 frequencies, 609 surveys, and 15 WDS API methods. Documented in `catalog/statcan-data-catalog.md`.
5. **Network traffic analysis** -- Playwright MCP network monitoring across all StatCAN product types (Tables, PUMFs, Profiles, Visualizations, Search). Key findings: site is overwhelmingly server-side rendered (Java Struts + ColdFusion); WDS REST API at `/t1/wds/rest/` is the only live JSON API (16 methods, no auth); search/filter has no API (URL params with full page reloads); census profiles on separate `www12.statcan.gc.ca` infrastructure; visualizations are the only pages making live AJAX calls. Documented in `docs/statcan-network-analysis.md`.
6. **API & method analysis** -- Live-tested all WDS REST API methods (catalog, metadata, data retrieval, bulk download, change detection, code sets) and discovered a separate Census Profile SDMX API at `api.statcan.gc.ca`. Documented complete request/response schemas, error handling patterns (HTTP 405/406/415/500), coordinate format requirements (10-position mandatory), batch request support, and response wrapper inconsistencies. Also documented table viewer download actions and census bulk download mechanisms with GEONO codes. Documented in `docs/statcan-api-analysis.md`.
7. **Python scraping strategy** -- Designed a complete Python data collection system with four pipelines (Tables, Census, PUMFs, Catalog). Key decisions: `httpx` async for all HTTP (not requests/playwright), `polars` for CSV→Parquet (not pandas), SQLite for metadata catalog. Resolved all key questions: tables are bulk-downloadable via deterministic URLs, PUMFs are ungated direct ZIPs, visualizations are custom-built (skip), `getAllCubesListLite` is the single catalog endpoint. Includes rate limiting (10 req/s, 40% of limit), incremental updates via `getChangedCubeList`, checkpoint/resume, and a 10-module code layout. Documented in `docs/scraping-strategy.md`.

---

## Active Directives

No active directives. The research and planning phase (Directives 1–3) is complete. Next step is implementation of the data collection system as designed in `docs/scraping-strategy.md`.

---

## Execution Order

```
Directive 1 (Network Analysis)    ✓ COMPLETE
     │
     ▼
Directive 2 (API Deep-Dive)       ✓ COMPLETE
     │
     ▼
Directive 3 (Scraping Plan)       ✓ COMPLETE
     │
     ▼
Implementation                    ◄── NEXT
```

All three research/planning directives are complete. The project is ready to move into the implementation phase.
