# RAG From First Principles

> Discussion notes from project kickoff - February 2026

## The Core Problem

An LLM knows what it was trained on, but it doesn't know about *your* data -- StatCAN tables, their metadata, variable definitions, release notes. RAG solves this by **retrieving relevant context at query time** and injecting it into the prompt alongside the user's question.

The pipeline is: **Query → Retrieve → Augment → Generate**

## Step 1: What Are Embeddings?

An embedding is a function that maps text to a fixed-length vector of floating-point numbers (e.g., 1536 dimensions for OpenAI's `text-embedding-3-small`, or 1024 for Voyager). The key property:

> **Texts with similar meaning land close together in vector space.**

"Consumer Price Index monthly data" and "CPI time series" would produce vectors with high cosine similarity, even though they share few words. This is fundamentally different from keyword search.

You compute embeddings by calling an embedding model API:

```
text → Embedding Model → [0.023, -0.041, 0.018, ..., 0.007]  (N-dimensional vector)
```

That's it. No magic. It's a learned compression of semantic meaning into coordinates.

## Step 2: What Is a Vector Database?

A vector database is just an index that answers one question efficiently:

> "Given this query vector, find me the K nearest vectors in the collection."

This is the **approximate nearest neighbor (ANN)** problem. Options range from:

- **In-process libraries** (simplest): FAISS (Facebook), HNSWlib, Annoy -- these are just Python libraries, no server needed. You build an index, save it to disk, load it back.
- **Standalone databases**: ChromaDB (lightweight, local-first), Qdrant, Weaviate, Milvus -- these run as services with APIs.

For a research project, **FAISS or ChromaDB** is the right starting point. No infrastructure overhead.

## Step 3: The Ingestion Pipeline

This is where you prepare your StatCAN data for retrieval:

```
StatCAN Metadata/Docs
        │
        ▼
   [ Chunk It ]          Split into meaningful segments
                          (e.g., one chunk per table description,
                           one per variable definition)
        │
        ▼
   [ Embed Each Chunk ]  Call embedding API on each chunk
        │
        ▼
   [ Store Vectors ]     Insert vectors + original text into
                          the vector DB with metadata tags
                          (subject, table ID, date, etc.)
```

**Chunking matters a lot.** For StatCAN, natural boundaries exist:
- One chunk per data table description
- One chunk per variable/column definition
- One chunk per survey methodology note
- One chunk per release bulletin paragraph

These are better than naive "split every 500 tokens" because they preserve semantic units.

## Step 4: The Query Pipeline

When a user asks a question:

```
"What StatCAN data covers housing prices by province?"
        │
        ▼
   [ Embed the Query ]     Same embedding model as ingestion
        │
        ▼
   [ Vector Search ]        Find top-K nearest chunks (e.g., K=5)
        │
        ▼
   [ Build Prompt ]         Combine: system instructions +
                            retrieved chunks + user question
        │
        ▼
   [ Call LLM ]             Anthropic API directly
        │
        ▼
   [ Response ]             Answer grounded in real StatCAN metadata
```

## Step 5: Why No LangChain?

The entire retrieval pipeline is ~50 lines of Python:

```python
# Pseudocode - the entire core loop
query_vector = embed(user_question)           # one API call
results = vector_db.search(query_vector, k=5) # one function call
context = "\n".join(r.text for r in results)   # string concatenation
response = anthropic.messages.create(          # one API call
    messages=[{"role": "user", "content": f"{context}\n\nQuestion: {user_question}"}]
)
```

LangChain adds thousands of lines of abstraction around this. For research, you want to see and control every step -- what chunks were retrieved, what scores they got, what prompt was actually sent. Direct implementation gives you that transparency.

## Practical Architecture for This Project

```
rag/
├── embed.py          # Thin wrapper around embedding API
├── ingest.py         # Chunking + indexing StatCAN metadata
├── retrieve.py       # Vector search + reranking
├── generate.py       # Prompt construction + LLM call
├── evaluate.py       # Retrieval accuracy measurement
└── config.py         # Model choices, chunk sizes, K values
```

## Key Decisions

| Decision | Options | Trade-off |
|----------|---------|-----------|
| **Embedding model** | OpenAI, Voyage, Cohere, open-source (e5, BGE) | Cost vs. quality vs. privacy |
| **Vector store** | FAISS (in-memory), ChromaDB (persistent), Qdrant | Simplicity vs. features |
| **Chunk strategy** | Fixed-size, semantic boundaries, hierarchical | Recall vs. precision |
| **Retrieval K** | 3, 5, 10, 20 | More context vs. noise vs. token cost |
| **Reranking** | None, cross-encoder, Cohere rerank | Accuracy vs. latency |
