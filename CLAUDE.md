# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Research project investigating AI applicability to Statistics Canada (StatCAN) data. Currently in the early research/documentation phase — no runnable code yet. The project targets Python 3.11+ and will use the Anthropic API directly (no LangChain or heavyweight orchestration frameworks).

## Current State

The repository is documentation-only at this stage. Key documents:
- `docs/current-directives.md` — active work items and execution order (read this first for context on what to work on next)
- `catalog/statcan-data-catalog.md` — comprehensive catalog of 13,127 StatCAN data products with schema definitions
- `docs/rag-tooling-evaluation.md` — evaluated embedding models, vector DBs, and rerankers with final recommendations
- `docs/rag-first-principles.md` — RAG architecture decisions and rationale

## Architecture Decisions (Already Made)

These choices are documented in `docs/rag-tooling-evaluation.md` and should be followed:

| Component | Choice | Rationale |
|-----------|--------|-----------|
| Embedding model | **BGE-M3** | 8K context, hybrid dense+sparse, MIT, EN/FR multilingual |
| Vector store (prototype) | **zvec** | In-process, sparse vector support, zero infrastructure |
| Vector store (production) | **pgvector** | SQL JOINs with vectors, ACID, metadata filtering |
| Reranker | **jina-reranker-v3** | Best BEIR quality at research scale (CC BY-NC 4.0) |
| LLM | **Anthropic Claude** | Direct API calls only |
| Orchestration | **None** | No LangChain. RAG pipeline is ~50 lines of direct API calls |

## Project Structure

```
catalog/       — StatCAN data type catalog and annotations
rag/           — RAG pipeline (direct API, no LangChain)
agents/        — Autonomous agent and sub-agent prototypes
maintenance/   — Data maintenance and monitoring tools
notebooks/     — Exploratory analysis and prototyping
tests/         — Test suite
docs/          — Research notes and directives
```

## Key Constraints

- **No LangChain or similar frameworks** — all LLM integration uses provider APIs directly
- **StatCAN WDS API** is free, no authentication required for open data
- **Bilingual** — StatCAN data is EN/FR; embedding model must handle both languages
- Data files (CSV, Parquet, etc.) and vector stores are gitignored — never commit these
- Table identifiers follow the format `XX-XX-XXXX-XX` (e.g., `32-10-0359-01`)

## Active Directives

Check `docs/current-directives.md` for the current work queue. The execution order is:
1. Network traffic analysis of StatCAN data retrieval (Playwright MCP)
2. Thorough API & method analysis (builds on network findings)
3. Python scraping strategy (informed by confirmed API behavior)
