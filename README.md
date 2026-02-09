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

## Project Structure

```
StatCAN-AI-Applicability-Research/
├── README.md
├── LICENSE
├── .gitignore
├── catalog/           # StatCAN data type catalog and annotations
├── rag/               # RAG pipeline implementations (direct API, no LangChain)
├── agents/            # Autonomous agent and sub-agent prototypes
├── maintenance/       # Data maintenance and monitoring tools
├── notebooks/         # Exploratory analysis and prototyping
├── tests/             # Test suite
└── docs/              # Extended documentation and research notes
```

## Getting Started

This project is in the early research phase. Setup instructions and dependencies will be documented as components are developed.

**Prerequisites** (expected):
- Python 3.11+
- Access to StatCAN Web Data Service (free, no authentication required for open data)
- API key for an LLM provider (Anthropic Claude recommended)

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
