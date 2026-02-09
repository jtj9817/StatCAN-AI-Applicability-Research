# RAG Tooling Evaluation

> Research compiled February 2026

Evaluation of candidate embedding models, vector databases, and rerankers for use in the StatCAN RAG pipeline.

---

## Embedding Models

### 1. Google EmbeddingGemma-300M

| Attribute | Value |
|-----------|-------|
| **Parameters** | 300M |
| **Dimensions** | 768 (MRL: 512, 256, 128) |
| **Max Sequence** | 2,048 tokens |
| **Languages** | 100+ (multilingual) |
| **License** | Gemma (restricted) |
| **Architecture** | Gemma 3 / T5Gemma |

**Benchmark (MTEB v2):**
- English: 69.67 (task mean)
- Multilingual: 61.15
- Code: 68.76

**Strengths:**
- Lightweight, suitable for on-device / local deployment
- Matryoshka Representation Learning (MRL) allows dimension reduction without retraining
- Task-specific prompt templates (retrieval, QA, classification, clustering, code)
- Quantized variants (Q8_0) with negligible quality loss

**Weaknesses:**
- No float16 support (requires float32 or bfloat16 -- higher memory)
- Gemma license has usage restrictions compared to Apache 2.0
- 2,048 token limit may truncate longer StatCAN metadata documents

**StatCAN Fit:** Good for general-purpose embedding. Multilingual support covers English/French bilingual StatCAN content. MRL is useful for trading off storage vs. quality during experimentation.

---

### 2. neogenro/keyword-encoder

| Attribute | Value |
|-----------|-------|
| **Parameters** | 300M |
| **Dimensions** | 768 |
| **Max Sequence** | 2,048 tokens |
| **Base Model** | EmbeddingGemma-300M (fine-tuned) |
| **License** | Not explicitly stated |

**Benchmark:**
- Triplet cosine accuracy: 0.9416
- Binary classification AP: 0.9287

**Purpose:** Domain-specific model fine-tuned on job search query/document matching (53K triplets). Uses asymmetric encoding with `QUERY_INPUT:` and `SOURCE_DOCUMENT:` prefixes.

**StatCAN Fit:** Not directly applicable -- trained specifically for job matching. However, it demonstrates how EmbeddingGemma-300M can be fine-tuned for domain-specific retrieval. **Relevant as a template for fine-tuning our own StatCAN-specific encoder** rather than as a model to use directly.

---

### 3. BAAI/bge-m3

| Attribute | Value |
|-----------|-------|
| **Parameters** | ~568M (XLM-RoBERTa based) |
| **Dimensions** | 1024 |
| **Max Sequence** | 8,192 tokens |
| **Languages** | 100+ (multilingual) |
| **License** | MIT |
| **Architecture** | Extended XLM-RoBERTa |

**Key Innovation -- Triple Retrieval Modes:**
1. **Dense retrieval** -- single vector per document (standard semantic search)
2. **Sparse retrieval** -- learned lexical weights (like a neural BM25)
3. **Multi-vector (ColBERT)** -- per-token vectors for fine-grained matching

All three modes from a single model, combinable with weighted scoring:
```python
weights_for_different_modes=[0.4, 0.2, 0.4]  # dense, sparse, colbert
```

**Strengths:**
- 8K token context -- handles long StatCAN methodology documents without truncation
- Hybrid dense+sparse retrieval from one model (no separate BM25 index needed)
- MIT license -- fully permissive
- Strong multilingual performance (MIRACL, MKQA benchmarks)
- Self-knowledge distillation training

**Weaknesses:**
- Larger than EmbeddingGemma (more compute per embedding)
- Requires FlagEmbedding library (or manual integration)
- ColBERT mode stores more vectors per document (higher storage)

**StatCAN Fit:** Excellent. The 8K context handles lengthy table descriptions and methodology notes. Dense+sparse hybrid retrieval is ideal for StatCAN where some queries are keyword-heavy ("NAICS 2022 classification") and others are semantic ("economic indicators by province over time"). MIT license is ideal for research.

---

### 4. mixedbread-ai/mxbai-embed-large-v1

| Attribute | Value |
|-----------|-------|
| **Parameters** | 335M |
| **Dimensions** | 1024 (MRL: flexible) |
| **Max Sequence** | 512 tokens |
| **License** | Apache 2.0 |
| **Architecture** | BERT-large variant |

**Benchmark (MTEB, 56 datasets):**
- Average: 64.68 (SOTA for BERT-large class at time of release)
- Outperforms OpenAI text-embedding-3-large (64.58) and Cohere embed-english-v3.0 (64.47)

**Strengths:**
- Apache 2.0 -- fully open
- Matryoshka + binary quantization for extreme compression
- Strong English performance relative to model size
- CLS pooling (efficient)
- 1.45M+ monthly downloads -- well-tested by community

**Weaknesses:**
- **512 token max** -- significant limitation for longer StatCAN documents
- English-focused (less multilingual coverage than BGE-M3 or EmbeddingGemma)
- Requires query prefix prompt for retrieval tasks
- No sparse or ColBERT retrieval modes

**StatCAN Fit:** Strong for short-text embedding (table names, variable labels, short descriptions). The 512-token limit is a real problem for methodology notes and long table descriptions. Could work as a fast, lightweight complement to BGE-M3 for short-text retrieval.

---

### Embedding Model Comparison

| | EmbeddingGemma-300M | keyword-encoder | BGE-M3 | mxbai-embed-large-v1 |
|---|---|---|---|---|
| **Dimensions** | 768 | 768 | 1024 | 1024 |
| **Max Tokens** | 2,048 | 2,048 | **8,192** | 512 |
| **Multilingual** | 100+ | No | **100+** | Limited |
| **License** | Gemma | Unclear | **MIT** | Apache 2.0 |
| **Sparse Retrieval** | No | No | **Yes** | No |
| **MRL Support** | Yes | No | No | Yes |
| **Best For** | General, on-device | Job matching only | **Long docs, hybrid** | Short English text |

**Recommendation for StatCAN:** **BGE-M3** as the primary embedding model. Its 8K context, hybrid retrieval, multilingual support, and MIT license make it the strongest fit. EmbeddingGemma-300M as a lightweight alternative for experimentation.

---

## Vector Databases

### 1. Alibaba/zvec

| Attribute | Value |
|-----------|-------|
| **Type** | In-process library (no server) |
| **Language** | C++ core with Python bindings (SWIG) |
| **License** | Apache 2.0 |
| **Python Support** | 3.10 - 3.12 |
| **Platforms** | Linux (x86_64), macOS (ARM64) |
| **Based On** | Alibaba Proxima search engine |

**Key Features:**
- Billion-scale vector search in milliseconds
- Dense and sparse vector support
- Hybrid search with structured filters
- Install: `pip install zvec`

**Strengths:**
- Production-grade (derived from Alibaba's internal search)
- In-process -- no server management, embeds directly in Python
- Sparse vector support pairs well with BGE-M3's sparse mode
- Apache 2.0 license

**Weaknesses:**
- Newer/less community adoption than FAISS
- Limited platform support (no Windows)
- SWIG bindings can be less Pythonic than native libraries
- Less documentation and community examples

**StatCAN Fit:** Strong candidate. In-process deployment keeps the research stack simple. Sparse vector support is a differentiator over FAISS for hybrid retrieval with BGE-M3.

---

### 2. pgvector (PostgreSQL Extension)

| Attribute | Value |
|-----------|-------|
| **Type** | PostgreSQL extension |
| **License** | PostgreSQL (permissive) |
| **PostgreSQL** | 13+ |
| **Max Dimensions** | 2,000 (vector), 4,000 (halfvec), 64,000 (bit) |

**Index Types:**
- **HNSW** -- better query performance, slower builds, works on empty tables
- **IVFFlat** -- faster builds, lower memory, best after data is loaded

**Distance Functions:**
| Operator | Distance |
|----------|----------|
| `<->` | L2 (Euclidean) |
| `<=>` | Cosine |
| `<#>` | Inner product |
| `<+>` | L1 (Manhattan) |
| `<~>` | Hamming (binary) |
| `<%>` | Jaccard (binary) |

**Strengths:**
- ACID compliance, transactions, point-in-time recovery
- SQL JOINs with vector search -- query vectors alongside metadata in the same database
- Mature ecosystem (any PostgreSQL client works)
- Half-precision and sparse vector support
- Iterative index scans for filtered queries

**Weaknesses:**
- Requires running PostgreSQL (infrastructure overhead for a research project)
- Not as fast as dedicated in-memory solutions (FAISS, zvec) for pure ANN search
- HNSW limited to 2,000 dimensions (sufficient for 1024-dim BGE-M3)

**StatCAN Fit:** Excellent if we need relational queries alongside vector search (e.g., "find similar tables WHERE subject_domain = 'health' AND frequency = 'monthly'"). The ability to JOIN vectors with catalog metadata in SQL is powerful. Best suited once the project matures past the prototyping phase.

---

### Vector Database Comparison

| | zvec | pgvector |
|---|---|---|
| **Setup** | `pip install zvec` | PostgreSQL + extension |
| **Query Language** | Python API | SQL |
| **Sparse Vectors** | Yes | Yes (sparsevec) |
| **Metadata Filtering** | Structured filters | Full SQL (JOINs, WHERE) |
| **ACID** | No | **Yes** |
| **Speed (pure ANN)** | **Fast (in-memory)** | Moderate |
| **Best Phase** | Prototyping & research | Production & integration |

**Recommendation:** Start with **zvec** for rapid prototyping (zero infrastructure, sparse vector support for BGE-M3 hybrid retrieval). Migrate to **pgvector** when the catalog and RAG pipeline stabilize and we need relational queries over the full data catalog.

---

## Rerankers

### 1. jinaai/jina-reranker-v3

| Attribute | Value |
|-----------|-------|
| **Parameters** | 0.6B |
| **Architecture** | Qwen3-0.6B base, "last but not late" interaction |
| **Context Window** | 131K tokens |
| **Max Documents** | 64 per query |
| **License** | CC BY-NC 4.0 (non-commercial) |
| **Languages** | Multilingual |

**Benchmark (nDCG@10):**
| BEIR | MIRACL | MKQA | CoIR |
|------|--------|------|------|
| **61.94** | 66.83 | 67.92 | 70.64 |

SOTA BEIR score at 0.6B scale.

**Key Features:**
- Listwise reranking (scores multiple documents in one pass)
- 131K context handles massive document sets
- Optional embedding output for downstream use
- API available (Jina AI hosted)

**Strengths:**
- Best-in-class BEIR performance for its size
- Listwise approach is more efficient than pairwise cross-encoders
- Multilingual (English + French for StatCAN)
- Can return embeddings alongside relevance scores

**Weaknesses:**
- **CC BY-NC 4.0** -- non-commercial license. Fine for research, but limits future deployment
- Requires `trust_remote_code=True` (custom model code)
- 0.6B is heavier than simpler cross-encoders

**StatCAN Fit:** Strong for research use. The non-commercial license is acceptable for our research context. Listwise reranking over 64 docs with 131K context is ideal for reranking large result sets from BGE-M3.

---

### 2. mixedbread-ai/mxbai-rerank-base-v2

| Attribute | Value |
|-----------|-------|
| **Parameters** | 0.5B |
| **Architecture** | Qwen2 base |
| **Training** | GRPO + Contrastive + Preference Learning |
| **License** | Apache 2.0 |
| **Languages** | 100+ |

**Benchmark:**
| BEIR | Multilingual | Chinese | Code | Latency (A100) |
|------|-------------|---------|------|-----------------|
| 55.57 | 28.56 | 83.70 | 31.73 | **0.67s** |

**Strengths:**
- **Apache 2.0** -- fully permissive, no commercial restrictions
- Fastest latency in its class (0.67s on A100)
- Simple API: `pip install mxbai-rerank`
- RL-trained (GRPO) -- novel training approach
- Quantized versions available

**Weaknesses:**
- Lower BEIR than Jina v3 (55.57 vs 61.94)
- Smaller context window than Jina v3
- Newer (less community validation)

**StatCAN Fit:** Best choice if we need a permissive license or plan any form of deployment beyond pure research. The ~6-point BEIR gap vs. Jina v3 is the cost of Apache 2.0 freedom. Faster inference makes it better for interactive use.

---

### Reranker Comparison

| | jina-reranker-v3 | mxbai-rerank-base-v2 |
|---|---|---|
| **BEIR** | **61.94** | 55.57 |
| **License** | CC BY-NC 4.0 | **Apache 2.0** |
| **Context** | **131K tokens** | Smaller |
| **Latency** | Moderate | **Fast (0.67s)** |
| **Docs per Query** | **64** | Standard |
| **Best For** | **Research quality** | Production / deployment |

**Recommendation:** Use **jina-reranker-v3** during research for maximum retrieval quality. Switch to **mxbai-rerank-base-v2** if/when the project needs a permissive license for deployment.

---

## Recommended RAG Stack

```
                    ┌─────────────────────────────┐
                    │        Query Pipeline        │
                    └─────────────────────────────┘
                                  │
                    ┌─────────────▼──────────────┐
                    │    BGE-M3 (Embedding)       │
                    │  Dense + Sparse vectors     │
                    └─────────────┬──────────────┘
                                  │
                    ┌─────────────▼──────────────┐
                    │    zvec (Vector Store)       │
                    │  Hybrid ANN search          │
                    │  → pgvector when mature     │
                    └─────────────┬──────────────┘
                                  │
                    ┌─────────────▼──────────────┐
                    │  jina-reranker-v3 (Rerank)  │
                    │  Listwise, top-K selection  │
                    └─────────────┬──────────────┘
                                  │
                    ┌─────────────▼──────────────┐
                    │  Anthropic Claude (Generate) │
                    │  Direct API, no LangChain   │
                    └─────────────────────────────┘
```

**Why this stack:**
- **BGE-M3**: MIT license, 8K context, hybrid dense+sparse, multilingual (EN/FR)
- **zvec**: Zero-infrastructure, sparse vector support, fast prototyping
- **jina-reranker-v3**: Best retrieval quality at research scale
- **Direct Anthropic API**: Full control, no abstraction overhead
