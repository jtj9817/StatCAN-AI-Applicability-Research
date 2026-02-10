# PoC: Natural Language StatCAN Table Finder — Preliminary Spec

> February 2026 — Preliminary architecture spec
> Reference: `docs/rag-tooling-evaluation.md`, `docs/scraping-strategy.md`

## Goal

A user types a natural language question (e.g., "immigration trends in Quebec") and gets back a ranked list of relevant StatCAN tables with an LLM-generated explanation of why each table is relevant and how to use it.

---

## Architecture Overview

Two services, one database:

```
┌─────────────────────────┐         ┌──────────────────────────────┐
│     Laravel Web App     │  HTTP   │     AI Microservice (Python) │
│                         │◄───────►│                              │
│  - UI / routes          │  JSON   │  - Embedding (BGE-M3)        │
│  - Auth / sessions      │   API   │  - Vector search (zvec)      │
│  - Catalog cache (DB)   │         │  - Reranking (jina-reranker)  │
│  - Result display       │         │  - LLM calls (Claude API)    │
└────────┬────────────────┘         └──────────────┬───────────────┘
         │                                         │
         │  Eloquent                               │  httpx
         ▼                                         ▼
┌─────────────────┐                  ┌──────────────────────────┐
│   PostgreSQL    │                  │  StatCAN WDS API         │
│   (catalog +    │                  │  (getAllCubesListLite,    │
│    app state)   │                  │   getCubeMetadata)        │
└─────────────────┘                  └──────────────────────────┘
```

### Why two services?

| Concern | Laravel | Python microservice |
|---------|---------|-------------------|
| GPU/model loading | Not suited | Native PyTorch/ONNX runtime |
| Web framework maturity | Excellent (Blade, auth, queues) | Not the point |
| BGE-M3, jina-reranker | No ecosystem | First-class support |
| Claude API | Possible via HTTP | Also possible, but co-locating with retrieval avoids round-trips |
| Deployment | Standard PHP hosting | Needs GPU or beefy CPU |

The Python service owns the entire retrieval pipeline (embed → search → rerank → explain). Laravel owns everything the user sees.

---

## Service 1: Laravel Web App

### Responsibilities

1. **UI** — search bar, results display, table detail pages
2. **Catalog cache** — mirror of `getAllCubesListLite` in PostgreSQL for browse/filter
3. **Request routing** — forwards natural language queries to the AI microservice
4. **Session/auth** — if needed later (not required for PoC)

### Key Routes

```
GET  /                     → search page
POST /search               → send query to AI service, display results
GET  /tables/{pid}         → table detail (metadata from local DB + WDS)
POST /api/catalog/sync     → trigger catalog refresh from WDS
```

### Database Tables (PostgreSQL, managed by Laravel migrations)

```sql
-- Mirror of getAllCubesListLite
cubes (
    product_id       BIGINT PRIMARY KEY,
    cansim_id        VARCHAR(20),
    title_en         TEXT NOT NULL,
    title_fr         TEXT NOT NULL,
    start_date       TIMESTAMP,
    end_date         TIMESTAMP,
    release_time     TIMESTAMP,
    archived         VARCHAR(2),
    frequency_code   INTEGER,
    subject_codes    JSONB,
    survey_codes     JSONB,
    issue_date       TIMESTAMP,
    synced_at        TIMESTAMP
);

-- Search history (for analytics / improving results)
searches (
    id               BIGSERIAL PRIMARY KEY,
    query            TEXT NOT NULL,
    results          JSONB,
    duration_ms      INTEGER,
    created_at       TIMESTAMP
);
```

### Catalog Sync

- Laravel scheduled command (`php artisan catalog:sync`), daily
- Calls `GET https://www150.statcan.gc.ca/t1/wds/rest/getAllCubesListLite`
- Upserts all 8,073 rows into `cubes` table
- Also pushes updated catalog text to the AI microservice for re-embedding (via API call)

---

## Service 2: AI Microservice (Python)

### Responsibilities

1. **Catalog embedding** — encode all 8,073 table titles + metadata into vectors
2. **Query embedding** — encode user's natural language query
3. **Vector search** — find top-N nearest tables
4. **Reranking** — refine ranking with cross-encoder
5. **LLM explanation** — Claude generates a natural language summary of results

### Tech Stack

| Component | Choice | Notes |
|-----------|--------|-------|
| Framework | FastAPI | Async, lightweight, OpenAPI docs for free |
| Embedding | BGE-M3 (BAAI/bge-m3) | 8K context, dense+sparse hybrid, EN/FR |
| Vector store | zvec | In-process, no infrastructure |
| Reranker | jina-reranker-v3 | Cross-encoder for precision on top-N |
| LLM | Claude (Anthropic API) | Direct API, no LangChain |
| HTTP client | httpx | For WDS API calls |

### API Endpoints

```
POST /embed-catalog
  Body: { "cubes": [...] }    ← full catalog array from Laravel
  Response: { "count": 8073, "status": "ok" }
  Side effect: rebuilds vector index

POST /search
  Body: { "query": "immigration trends in Quebec", "top_k": 10 }
  Response: {
    "results": [
      {
        "product_id": 17100040,
        "title_en": "...",
        "score": 0.87,
        "rerank_score": 0.93,
        "explanation": "This table tracks quarterly immigration..."
      },
      ...
    ],
    "query_time_ms": 340
  }

GET /health
  Response: { "status": "ok", "catalog_size": 8073, "model_loaded": true }
```

### Search Pipeline (inside `POST /search`)

```
User query
    │
    ▼
1. Embed query with BGE-M3 (dense + sparse vectors)
    │
    ▼
2. Vector search: top-50 candidates from zvec (hybrid dense+sparse)
    │
    ▼
3. Rerank: jina-reranker-v3 scores (query, candidate_text) pairs → top-10
    │
    ▼
4. LLM explain: Claude receives query + top-10 metadata, returns
   per-result explanations + overall summary
    │
    ▼
5. Return JSON to Laravel
```

### What Gets Embedded

For each cube, concatenate into a single document:

```
{title_en} | {title_fr} | Subjects: {subject names} | Frequency: {frequency name} | Survey: {survey name} | {start_date} to {end_date}
```

Using code set lookups (from `getCodeSets`) to resolve `frequency_code` → "Monthly", `subject_codes` → "Labour", etc. This gives the embedding model rich semantic content beyond just the title.

### LLM Prompt (Claude)

```
You are a Statistics Canada data expert. A user searched for: "{query}"

The following tables were identified as potentially relevant, ranked by similarity:

{for each result}
- Table {product_id} ({cansim_id}): {title_en}
  Subjects: {subjects}, Frequency: {frequency}, Coverage: {start} to {end}
{end for}

For each table, write 1-2 sentences explaining why it's relevant to the
user's question and what kind of analysis it enables. If a table is not
actually relevant despite the similarity score, say so.
```

---

## Communication Protocol

Laravel → AI service communication:

- **Transport:** HTTP/JSON over internal network (localhost in dev, private subnet in prod)
- **Auth:** Shared API key in header (`X-Api-Key`) — simple for PoC
- **Timeout:** 30s for `/search` (LLM calls can be slow), 120s for `/embed-catalog`
- **Error handling:** AI service returns structured errors; Laravel shows user-friendly messages

---

## Data Flow: End to End

```
1. Daily: Laravel artisan command → GET getAllCubesListLite → upsert cubes table
                                  → POST /embed-catalog to AI service

2. User search:
   Browser → POST /search (Laravel)
          → POST /search (AI service)
          → embed query → vector search → rerank → Claude explain
          ← JSON results
          ← rendered Blade template
```

---

## Deployment (PoC)

Both services run on a single machine for the PoC:

```
Machine (dev laptop or single VM)
├── Laravel app        → php artisan serve (port 8000)
├── PostgreSQL         → port 5432
└── AI microservice    → uvicorn (port 8001)
```

### AI service resource requirements

| Resource | Minimum | Recommended |
|----------|---------|-------------|
| RAM | 4 GB (BGE-M3 + zvec index) | 8 GB |
| GPU | Not required (CPU inference) | CUDA GPU cuts embed time 10x |
| Disk | 2 GB (model weights) | 2 GB |
| CPU | 4 cores | 8 cores |

BGE-M3 embedding of 8,073 documents: ~2 min on CPU, ~10s on GPU. This runs once per catalog sync, not per query. Per-query embedding (single string): <100ms on CPU.

---

## Out of Scope for PoC

- User authentication / accounts
- French-language UI (data is bilingual, UI is English-only for now)
- Full table data download or preview
- Incremental catalog updates (full refresh is fine at 8K entries)
- Production deployment / scaling
- Caching of search results
- Feedback loop (user ratings on result relevance)

---

## Open Questions

1. **zvec persistence** — does zvec support saving/loading an index to disk, or must it rebuild on service restart? If not persistent, the embed-catalog step runs on every service start (~2 min CPU).
2. **Reranker latency** — jina-reranker-v3 on CPU for 50 candidates: need to benchmark. If too slow, reduce candidate pool to 20 or skip reranking for PoC.
3. **Claude model choice** — Haiku for speed/cost on per-query explanations, or Sonnet for quality? PoC can start with Sonnet and downgrade if latency is unacceptable.
4. **Sparse vector utility** — BGE-M3 supports hybrid dense+sparse. Worth using both for bilingual queries (French query matching English title), or dense-only sufficient for PoC?
