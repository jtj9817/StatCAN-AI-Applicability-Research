# StatCAN AI Applicability Research

Research into the applicability of artificial intelligence systems to data published by Statistics Canada (StatCAN). This project explores how modern AI techniques can be applied to Canada's national statistical data to automate rote tasks in data modeling, analysis, and research workflows.

## Motivation

Statistics Canada publishes vast quantities of structured and semi-structured data across hundreds of subject areas. Researchers, analysts, and policymakers spend significant time on repetitive tasks: locating relevant datasets, understanding their schemas, cleaning and transforming data, and maintaining up-to-date local copies. These are precisely the kinds of tasks where AI systems can provide substantial leverage, freeing human effort for interpretation, policy design, and novel analysis.

This project investigates where AI fits into the StatCAN data ecosystem and builds toward practical, reproducible tooling.

## Research Goals

### Goal 1: StatCAN Data Catalog

Build a comprehensive, annotated catalog of the data types that Statistics Canada publishes. This catalog serves as the foundation for all downstream AI integration work.

**Data Types to Identify and Classify:**

| Type | Description | Examples |
|------|-------------|----------|
| **Data Tables** | Pre-aggregated statistical tables available through the Web Data Service (WDS) | CANSIM/NDM tables, pivot tables |
| **Census Data** | Population and dwelling counts, demographic profiles | Census of Population, Census of Agriculture |
| **Survey Microdata** | Individual-level or establishment-level records | Public Use Microdata Files (PUMFs), Confidential Microdata |
| **Geospatial Data** | Geographic boundary files, spatial reference data | Dissemination area boundaries, postal code conversion files |
| **Indicators & Indices** | Composite measures and time series | Consumer Price Index (CPI), GDP, Labour Force Survey indicators |
| **Administrative Data** | Data derived from government administrative records | Tax data summaries, business register extracts |
| **Metadata & Classifications** | Standard classifications, variable dictionaries, concordance tables | NAICS, NOC, CODR metadata |

**Catalog Attributes per Dataset:**
- **Format**: CSV, XML, JSON, SDMX, GeoJSON, Shapefile, etc.
- **Access method**: WDS API, bulk download, FTP, request-only
- **Update frequency**: Real-time, daily, weekly, monthly, quarterly, annual, decennial
- **Geographic granularity**: National, provincial/territorial, CMA, census division, dissemination area
- **Temporal coverage**: Date range of available data
- **Subject domain**: Health, economy, environment, population, justice, etc.
- **Access restrictions**: Open, registered, approved researcher, RDC-only

### Goal 2: AI Integration Exploration

Investigate and prototype AI techniques applied to StatCAN data, with emphasis on direct implementations that avoid unnecessary abstraction layers.

#### Retrieval-Augmented Generation (RAG)

Build RAG pipelines that allow natural-language querying of StatCAN datasets and metadata. Implementation approach:

- **Direct integration only** -- no LangChain or similar heavyweight orchestration frameworks. Use the Anthropic API (or equivalent provider APIs) directly alongside purpose-built retrieval components.
- Embed StatCAN metadata (variable descriptions, table notes, subject classifications) into vector stores for semantic search.
- Combine structured SQL/API queries with LLM-generated summaries for human-readable answers grounded in real data.
- Evaluate retrieval accuracy against known queries to measure effectiveness.

#### Autonomous Agents and Sub-Agents

Design multi-agent systems where specialized sub-agents handle distinct research tasks:

- **Discovery agent**: Locates relevant StatCAN datasets given a research question.
- **Schema agent**: Analyzes dataset structure, variable types, and relationships.
- **Analysis agent**: Performs statistical computations, trend detection, and anomaly identification.
- **Report agent**: Synthesizes findings into structured research outputs.
- **Orchestrator**: Coordinates sub-agents, manages dependencies, and handles error recovery.

Agent communication should use well-defined interfaces and structured message passing rather than prompt chaining through monolithic frameworks.

#### Routine Data Maintenance

Automate the operational burden of keeping local data mirrors current and correct:

- **Update detection**: Monitor StatCAN release schedules and WDS endpoints for new or revised data.
- **Schema drift detection**: Identify when table structures, variable definitions, or classification systems change between releases.
- **Quality checks**: Automated validation of downloaded data (completeness, expected ranges, referential integrity against metadata).
- **Transformation pipelines**: Maintain reproducible ETL workflows that adapt to upstream changes.
- **Change logging**: Track what changed, when, and how it affects downstream analyses.

## Future Research Directions

Areas to explore as the catalog and tooling mature:

- **Cross-dataset linking**: AI-assisted identification of joinable datasets across subject domains (e.g., linking health outcomes to economic indicators by geography and time).
- **Automated literature review**: Agents that scan research publications referencing StatCAN data to identify methodology patterns and gaps.
- **Forecasting and nowcasting**: Time-series models trained on StatCAN indicators for short-term projections, with automatic retraining on new releases.
- **Data gap identification**: Systems that detect missing geographic or temporal coverage and suggest supplementary data sources.
- **Natural-language report generation**: End-to-end pipelines from research question to draft statistical briefing, with full provenance tracking.
- **Anomaly alerting**: Continuous monitoring of key indicators with AI-powered anomaly detection and contextualization.

## Key Constraints

- **No LangChain or similar frameworks** — All LLM integration uses provider APIs directly
- **StatCAN WDS API** — Free, no authentication required for open data
- **Bilingual support** — StatCAN data is EN/FR; embedding model handles both languages
- **Git hygiene** — Data files (CSV, Parquet, SQLite DBs) are gitignored; only code and documentation are committed
- **Table identifiers** — Format is `XX-XX-XXXX-XX` (e.g., `32-10-0359-01`)
- **Rate limiting** — 10 req/s target (40% safety margin below StatCAN's 25 req/s limit)

## Project Structure

```
StatCAN-AI-Applicability-Research/
├── README.md              # This file
├── CLAUDE.md              # Project guidelines for AI-assisted development
├── LICENSE                # MIT License
├── .gitignore             # Git exclusions (data files, vector stores, etc.)
├── catalog/               # StatCAN data type catalog and annotations
│   └── statcan-data-catalog.md
├── docs/                  # Research documentation and analysis
│   ├── current-directives.md
│   ├── statcan-network-analysis.md
│   ├── statcan-api-analysis.md
│   ├── scraping-strategy.md
│   ├── rag-tooling-evaluation.md
│   └── rag-first-principles.md
├── rag/                   # RAG pipeline implementations (direct API, no LangChain)
├── agents/                # Autonomous agent and sub-agent prototypes
├── maintenance/           # Data maintenance and monitoring tools
├── notebooks/             # Exploratory analysis and prototyping
└── tests/                 # Test suite
```

## Current Status

**Phase**: Research and architecture definition (pre-implementation)

The project has completed foundational research and is ready to move into implementation:

### Completed Work

1. **Data Catalog** — [`catalog/statcan-data-catalog.md`](catalog/statcan-data-catalog.md)
   - Comprehensive catalog of 13,127 StatCAN data products
   - Schema definitions and metadata for all major data types

2. **Network Traffic Analysis** — [`docs/statcan-network-analysis.md`](docs/statcan-network-analysis.md)
   - Mapped StatCAN website architecture (Java Struts + ColdFusion)
   - Identified live APIs (WDS REST API, Census SDMX API)
   - Documented data access patterns and download mechanisms

3. **API Analysis** — [`docs/statcan-api-analysis.md`](docs/statcan-api-analysis.md)
   - Tested all 16 WDS REST API methods with live examples
   - Documented API quirks, error handling, and rate limits
   - Validated data retrieval patterns for automated collection

4. **Data Collection Strategy** — [`docs/scraping-strategy.md`](docs/scraping-strategy.md)
   - Python architecture for automated data collection
   - 4 specialized pipelines: Tables, Census, PUMFs, Catalog
   - Incremental update strategy and rate limiting design

5. **Tooling Evaluation** — [`docs/rag-tooling-evaluation.md`](docs/rag-tooling-evaluation.md)
   - Evaluated embedding models, vector stores, and rerankers
   - Finalized technology stack (see Architecture Decisions below)

### Architecture Decisions

| Component | Choice | Rationale |
|-----------|--------|-----------|
| **Embedding model** | BGE-M3 | 8K context, hybrid dense+sparse, MIT license, EN/FR support |
| **Vector store (prototype)** | zvec | In-process, sparse vector support, zero infrastructure |
| **Vector store (production)** | pgvector | SQL JOINs with vectors, ACID guarantees, metadata filtering |
| **Reranker** | jina-reranker-v3 | Best BEIR quality at research scale |
| **LLM** | Anthropic Claude | Direct API calls (no LangChain) |
| **Data pipeline** | httpx + polars | Async HTTP, CSV→Parquet transformation |
| **Metadata store** | SQLite | Lightweight, serverless, ACID |

### Key Findings

**StatCAN Architecture:**
- Server-side rendered (Java Struts `.action` pages + ColdFusion `.cfm` for census)
- WDS REST API at `/t1/wds/rest/` — 16 methods, no authentication, 25 req/s per IP limit
- Census SDMX API at `api.statcan.gc.ca/census-recensement/profile/sdmx/rest/` — full REST API
- Full table downloads: `/n1/tbl/csv/{8-digit-PID}-eng.zip` (no auth required)
- PUMFs: direct ZIP downloads at `/n1/pub/{cat-id}/{issue}/{date}-CSV.zip`

**Data Access Patterns:**
- 8,073 data tables available via WDS API (not 13K — catalog includes non-table products)
- Incremental updates via `getChangedCubeList/{date}` endpoint
- Table identifiers: 10-digit format (e.g., `1710000901` = table `17-10-0009-01`)
- Download URLs use 8-digit PID (drop last 2 digits)

## Getting Started

### For Developers

This project targets **Python 3.11+** and uses the **Anthropic API** directly (no LangChain).

**Prerequisites:**
- Python 3.11 or later
- API key for Anthropic Claude ([get one here](https://console.anthropic.com/))
- No authentication required for StatCAN data access (open data)

**Key Documents:**
- [`CLAUDE.md`](CLAUDE.md) — Project guidelines for AI-assisted development
- [`docs/current-directives.md`](docs/current-directives.md) — Active work items and execution order
- [`docs/rag-first-principles.md`](docs/rag-first-principles.md) — RAG architecture principles

### Next Steps

The project is ready to move from research into implementation. The next phase will implement:
1. Data collection pipelines for tables, census data, and PUMFs
2. Vector store population with StatCAN metadata
3. RAG pipeline for natural-language querying
4. Autonomous agents for dataset discovery and analysis

## Contributing

This project uses AI-assisted development with Claude Code. See [`CLAUDE.md`](CLAUDE.md) for:
- Architecture decisions and their rationale
- Coding standards and constraints
- Active work items in [`docs/current-directives.md`](docs/current-directives.md)

When working on this codebase:
- Read `CLAUDE.md` first to understand project conventions
- Check `docs/current-directives.md` for the current work queue
- Follow the "no LangChain" principle — use provider APIs directly
- Never commit data files (CSV, Parquet, SQLite DBs) — only code and documentation

## Useful Links

- [Statistics Canada Web Data Service (WDS) API](https://www.statcan.gc.ca/en/developers/wds)
- [StatCAN Open Data Portal](https://www.statcan.gc.ca/en/developers)
- [Census SDMX API Documentation](https://www.statcan.gc.ca/en/developers/sdmx/census-profile)
- [Anthropic Claude API](https://docs.anthropic.com/)
- [BGE-M3 Embedding Model](https://huggingface.co/BAAI/bge-m3)
- [jina-reranker-v3](https://huggingface.co/jinaai/jina-reranker-v3)

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
