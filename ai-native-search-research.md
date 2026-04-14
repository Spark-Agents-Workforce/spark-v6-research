# AI-Native Search Research for Spark

> Research compiled 2026-04-10. Covers Convex capabilities, hybrid search patterns, AI-powered features, and competitive landscape.

---

## 1. Convex Capabilities (What We Have Today)

### Current State in Spark

Spark has **keyword search only** — two BM25 full-text search indexes, no vector search, no `@convex-dev/rag`.

| Asset | Location | What it does |
|-------|----------|--------------|
| `search_content` index | `sourceChunks` table (schema.ts:434) | Full-text search over raw chunk content, filtered by orgId |
| `search_pages` index | `pages` table (schema.ts:460) | Full-text search over synthesized wiki pages, filtered by orgId + pageType |
| `pages.search()` | knowledge/pages.ts:80 | Public query — keyword search with optional pageType filter |
| `queryHelpers.searchPages()` | knowledge/queryHelpers.ts | Internal query for backend search |
| `query.ask()` | knowledge/query.ts | Searches pages, builds context, calls Anthropic for answer generation |

### Full-Text Search

Convex full-text search uses **BM25 with proximity boosting**. Relevance-ordered, no custom sort.

```typescript
const results = await ctx.db
  .query("pages")
  .withSearchIndex("search_pages", (q) =>
    q.search("content", "authentication flow")
      .eq("orgId", orgId)
      .eq("pageType", "concept")
  )
  .take(20);
```

**What works well:**
- Prefix matching on last term (typeahead)
- Equality filters on up to 16 fields
- Reactive (works in queries — live updates)
- Fast, zero-config

**What doesn't:**
- No fuzzy matching (removed Jan 2025) — typos break search
- No stemming — "running" won't match "run"
- One search field per index — can't search title AND content together
- Max 1024 docs scanned per query
- Relevance order only — no sort by date, popularity, etc.
- Simple whitespace tokenizer — no language-aware NLP

### Vector Search

Convex has **native vector search** — we just aren't using it yet.

```typescript
// Schema definition
pages: defineTable({ ... })
  .vectorIndex("by_embedding", {
    vectorField: "embedding",
    dimensions: 1536,
    filterFields: ["orgId"],
  })

// Query (actions only — not reactive)
const results = await ctx.vectorSearch("pages", "by_embedding", {
  vector: queryEmbedding,
  limit: 16,
  filter: (q) => q.eq("orgId", orgId),
});
// Returns: Array<{ _id, _score }> — must load docs separately
```

| Constraint | Limit |
|---|---|
| Dimensions | 2–4096 |
| Max results per query | 256 |
| Vector indexes per table | 4 |
| Filter fields per index | 16 |
| Execution context | **Actions only** (not queries/mutations — no reactivity) |
| Distance metric | Cosine similarity |
| Scale | Millions of vectors |

**Key architectural constraint:** Vector search only works in actions (one-shot, not reactive). Full-text search works in queries (reactive, live updates). This means keyword search can power a live-updating search UI; semantic search requires explicit fetch.

### `@convex-dev/rag` Component

Not installed, but referenced in architecture docs. What it adds:

| Capability | Native Convex | `@convex-dev/rag` |
|---|---|---|
| Text chunking | Manual | Built-in `defaultChunker` |
| Embedding generation | Manual API calls | Automatic via configured model |
| Vector storage + indexing | Manual schema | Managed internally |
| Semantic search | Manual `ctx.vectorSearch()` | `rag.search()` with formatted text |
| **Hybrid ranking** | DIY | Built-in `hybridRank()` utility |
| Namespaces | DIY via filter fields | First-class concept |
| Importance weighting | N/A | 0–1 scale per entry |
| Surrounding chunk context | DIY | `chunkContext: { before: N, after: N }` |

```typescript
// Setup
import { RAG } from "@convex-dev/rag";
import { openai } from "@ai-sdk/openai";

const rag = new RAG(components.rag, {
  textEmbeddingModel: openai.embedding("text-embedding-3-small"),
  embeddingDimension: 1536,
});

// Ingest
await rag.add(ctx, { namespace: orgId, text: pageContent, importance: 0.8 });

// Search
const { results, text } = await rag.search(ctx, {
  namespace: orgId, query: "auth flow", limit: 10,
  chunkContext: { before: 1, after: 1 },
});

// Search + generate in one call
const answer = await rag.generateText(ctx, {
  search: { namespace: orgId, query, limit: 10 },
  prompt: "Answer based on the following context",
  model: anthropic("claude-sonnet-4-5-20250514"),
});
```

---

## 2. Hybrid Search Patterns

### The Core Problem

Keyword search (BM25) and semantic search (vector cosine similarity) find different things. BM25 excels at exact term matching; vectors excel at meaning. The best search uses both.

### Reciprocal Rank Fusion (RRF)

The industry standard for combining ranked result lists. Ignores raw scores entirely — uses only rank positions:

```
RRF_score(doc) = Σ  1 / (k + rank_i)   for each ranker i
```

Where `k = 60` (empirically validated default). Documents ranked highly across multiple lists get additive boosts.

**Why RRF wins:** Zero-config. No score normalization needed. No tuning required. Outperforms naive score combination. Used by Azure AI Search, Elasticsearch, OpenSearch, Weaviate, Qdrant.

```typescript
function reciprocalRankFusion(
  ...rankedLists: Array<Array<{ id: string }>>
): Map<string, number> {
  const k = 60;
  const scores = new Map<string, number>();
  for (const list of rankedLists) {
    for (let rank = 0; rank < list.length; rank++) {
      const id = list[rank].id;
      scores.set(id, (scores.get(id) ?? 0) + 1 / (k + rank + 1));
    }
  }
  return scores; // Sort descending by score
}
```

### Re-ranking (Stage 2)

The two-stage pipeline is now standard:

1. **Stage 1 (Recall):** Hybrid search (BM25 + vector + RRF), retrieve top 50–100 candidates
2. **Stage 2 (Precision):** Cross-encoder reranker scores each (query, document) pair jointly

Cross-encoders are far more accurate than bi-encoders because they see query and document together, but too slow for first-pass retrieval.

**Top rerankers (2026):**
| Model | Context | Key Feature |
|-------|---------|-------------|
| Cohere Rerank 4 Pro | 32K tokens | Managed API, 100+ languages, normalized scores |
| Cohere rerank-v3.5 Nimble | — | Faster variant for latency-sensitive use |
| BGE Reranker v2.5 | — | Open-source, self-hostable |
| Jina Reranker v3 | — | Strong open-source alternative |

**Impact:** Reranking improves retrieval quality by up to **48% NDCG@10** across benchmarks.

### Score Normalization (Alternative to RRF)

Min-max normalize each retriever's scores to [0, 1], then weighted combination:

```
final = α × bm25_norm + (1 - α) × vector_norm
```

Slightly outperforms RRF **when weights are properly tuned**. Tradeoff: RRF is zero-config; this requires evaluation data to tune α.

**Recommendation:** Start with RRF. Move to weighted normalization only with evaluation data.

### HyDE (Hypothetical Document Embeddings)

1. User submits query
2. LLM generates a hypothetical document that *would* answer it
3. Embed the hypothetical document (not the query)
4. Vector search finds real documents similar to the hypothetical

Bridges the query–document gap (questions use different syntax than declarative prose). Adds one LLM call per query. Best for vague/exploratory queries; can hurt precision for exact keyword queries.

---

## 3. AI-Powered Search Features

### Anthropic's Contextual Retrieval (Highest ROI Technique)

**The problem:** Chunks lose context. "Revenue grew 3%" is meaningless without knowing which company, which quarter.

**The solution:** Before embedding, prepend 50–100 tokens of LLM-generated context to each chunk:

- **Before:** *"The company's revenue grew by 3% over the previous quarter."*
- **After:** *"This chunk is from ACME Corp's Q2 2023 SEC filing. Previous quarter revenue was $314M. The company's revenue grew by 3% over the previous quarter."*

**Results across domains:**

| Configuration | Retrieval failure rate reduction |
|---|---|
| Contextual Embeddings alone | 35% |
| Contextual Embeddings + Contextual BM25 | 49% |
| **+ Reranking** | **67%** |

**Cost:** ~$1.02 per million document tokens with prompt caching. Send the full document once, generate context for each chunk.

**For Spark:** We already have the document → chunk pipeline. Adding contextual prefixes before embedding is a targeted change to the ingestion step.

### Query Understanding

Production RAG systems process queries before retrieval:

1. **Intent classification** — factual lookup vs. exploratory vs. comparison → route to different strategies
2. **Entity extraction** — pull dates, names, categories for metadata filters
3. **Query rewriting** — LLM reformulates ambiguous queries into search-optimized versions
4. **Query decomposition** — break complex questions into sub-queries for parallel retrieval

The "Rewrite-Retrieve-Read" framework is standard: rewrite the query *before* retrieval.

### Multi-Hop Retrieval

For questions requiring synthesis across documents:

1. Retrieve initial documents
2. Extract entities/facts from retrieved docs
3. Generate follow-up queries based on extracted info
4. Retrieve additional documents
5. Synthesize across all retrieved context

**For Spark:** Start with a simple two-hop: retrieve → extract key entities → retrieve again with expanded context. Full multi-hop only for complex analytical queries.

### Agentic RAG

Instead of a fixed pipeline, an AI agent autonomously:
- Decides **when** to search and **what** to search for
- Evaluates whether results are sufficient
- Reformulates queries and searches again if needed
- Uses tool calls to access different search strategies
- Chains multi-step reasoning

This is becoming the dominant architecture in 2026. Studies show agentic systems solve problems that fail completely under single-shot retrieval.

**For Spark:** We already have `@convex-dev/agent`. Give the agent a `searchKnowledgeBase` tool. Let it decide how to search.

### Citation and Provenance

Best practices:
1. **Index time:** Store source doc ID, section path, chunk boundaries, version info per chunk
2. **Retrieval time:** Pass chunk metadata alongside content to LLM
3. **Generation time:** Structured output enforcing citation format (chunk IDs as references)
4. **Verification:** Post-process to check each claim maps to a cited passage

**For Spark:** We already have `sourceAttributions` and `references` tables. The infrastructure exists; we need to wire it through the search → generation pipeline.

---

## 4. What Top Products Do

### Perplexity (200M+ daily queries)

1. **Query intent parsing** — LLM interprets semantic intent
2. **Hybrid retrieval** — lexical + semantic, merged into candidate set
3. **Multi-stage ranking** — fast scorers → cross-encoder rerankers
4. **Sub-document retrieval** — both document-level and passage-level results
5. **Fan-out for complex queries** — decomposes into targeted sub-queries with parallel retrieval
6. **Real-time crawling** — on-demand web crawling, not just static index

**Infrastructure:** Vespa.ai — integrates retrieval, ranking, and ML inference in one system.

### Notion AI (millions of workspaces)

1. **Dual indexing:** Spark batch jobs (offline) + Kafka consumers (real-time edits)
2. **Embeddings:** OpenAI zero-retention API
3. **Vector DB:** Migrated to Turbopuffer (serverless) — 10x capacity at 1/10th cost
4. **Query flow:** LLM generates search query → vector DB finds pages → LLM synthesizes answer
5. **Compute:** Ray on Anyscale for embedding generation + serving

### ChatGPT Retrieval

- Agentic RAG — the model decides when to call search tools via function calling
- Uses Bing for real-time web; vector DB for uploaded docs
- Plugin architecture with OpenAPI specs

### Common Patterns Across All

1. **Hybrid search is table stakes** — nobody uses keyword OR vector alone
2. **Reranking is universal** — cross-encoders for precision after broad recall
3. **Query understanding before retrieval** — LLM rewrites/decomposes queries
4. **Agentic control flow** — the AI decides search strategy, not a fixed pipeline
5. **Contextual chunking** — chunks carry document context, not raw text alone

---

## 5. Embedding Models (2026 State of the Art)

| Model | MTEB | Dims | Context | Price/1M tok | Best For |
|-------|------|------|---------|-------------|----------|
| Jina v5 | 71.7 | flexible | — | $0.02 | Best quality/price, Apache 2.0 |
| Qwen3-Embedding-8B | 70.6 | — | 32K | Free | Multilingual |
| Gemini Embedding | 68.3 | 3,072 | — | ~$0.00025/1K chars | Multimodal |
| Cohere embed-v4 | 66.3 | 1,024 | 128K | $0.10 | Dense+sparse, 128K context |
| OpenAI text-embedding-3-large | 64.6 | 3,072 | 8K | $0.13 | Safe default, Matryoshka |
| Voyage voyage-3-large | ~64+ | — | 32K | $0.06 | Domain variants (code, legal) |
| BGE-M3 | 63.0 | — | 8K | Free (MIT) | Dense+sparse+ColBERT in one |
| Nomic Embed v2 | — | 768 | — | Free | Lightweight, runs on CPU |

**Matryoshka embeddings:** Train so the first N dimensions are a valid embedding. Embed once at full dims, truncate for different use cases. Use 256 dims for fast approximate search, 3072 for precision. Supported by OpenAI, Cohere, Jina, Nomic.

**ColBERT (late interaction):** Per-token embeddings instead of per-document. Much more accurate than single-vector, 100x faster than cross-encoders. BGE-M3 produces dense + sparse + ColBERT representations simultaneously.

---

## 6. Recommendations for Spark

### Architecture: Three-Layer Search

```
┌─────────────────────────────────────────────────┐
│  Layer 3: Agentic Search                        │
│  Agent decides what/how/when to search           │
│  Multi-hop • Query decomposition • HyDE          │
├─────────────────────────────────────────────────┤
│  Layer 2: Query Intelligence                     │
│  Rewrite • Classify • Extract filters • Rerank   │
├─────────────────────────────────────────────────┤
│  Layer 1: Hybrid Retrieval                       │
│  BM25 (reactive) + Vector (semantic) + RRF       │
└─────────────────────────────────────────────────┘
```

### Implementation Phases

#### Phase 1: Hybrid Search Foundation
**Goal:** Semantic search that actually works. Ship the biggest quality jump first.

1. **Install `@convex-dev/rag`** — managed chunking, embedding, and `hybridRank()`
2. **Add vector index to `pages` table** — embed page content with text-embedding-3-small (1536 dims)
3. **Contextual chunking** — prepend LLM-generated context to each chunk during ingestion (Anthropic's technique). This is the single highest-ROI improvement for retrieval quality.
4. **Hybrid search action** — run BM25 + vector search in parallel, fuse with RRF
5. **Keep reactive keyword search** for the live search UI; use hybrid for "ask" and deep search

**Embedding model choice:** Start with OpenAI `text-embedding-3-small` (1536 dims, $0.02/1M tokens, Matryoshka support). Move to `text-embedding-3-large` or Cohere embed-v4 if quality demands it.

**Expected impact:** ~35–49% reduction in retrieval failures vs. keyword-only.

#### Phase 2: Reranking + Query Intelligence
**Goal:** Precision. Find the *right* results, not just *relevant* results.

5. **Add Cohere Rerank 4 Pro** — retrieve top 50 candidates, rerank to top 5–10. One API call, massive quality boost (+48% NDCG@10).
6. **Query rewriting** — one Claude call to reformulate the user's query before search. Simple, high impact.
7. **Intent classification + filter extraction** — route queries to different strategies; extract metadata filters (page types, date ranges) from natural language.
8. **Wire citations through** — pass chunk provenance from `sourceAttributions` through to generated answers with inline references.

**Expected impact:** +48% precision with reranking; query rewriting catches the long tail of poorly-formed queries.

#### Phase 3: Agentic Search
**Goal:** Magical. The AI decides how to find knowledge.

9. **`searchKnowledgeBase` tool for the agent** — expose hybrid search as a tool the agent can call with arbitrary queries
10. **Multi-hop retrieval** — agent searches, extracts entities, searches again with expanded context
11. **Query decomposition** — break complex questions into parallel sub-queries
12. **HyDE for exploratory queries** — use selectively when query intent is vague

**Expected impact:** Solves the class of questions that single-shot retrieval cannot answer.

### Key Decisions

| Decision | Recommendation | Rationale |
|----------|---------------|-----------|
| RAG component | `@convex-dev/rag` | Built for Convex, handles chunking/embedding/hybrid natively |
| Embedding model | text-embedding-3-small → large | Cost-effective start, Matryoshka lets us upgrade dimensions later |
| Fusion method | RRF (k=60) | Zero-config, battle-tested, no tuning needed |
| Reranker | Cohere Rerank 4 Pro | Best managed option, 32K context, normalized scores |
| Reactive search | Keep BM25 in queries | Only way to get live-updating search UI in Convex |
| Semantic search | Actions via RAG component | Convex constraint — vector search requires actions |
| Contextual chunks | Yes, at ingest time | 35–67% retrieval improvement for ~$1/M tokens |

### What NOT to Build (Yet)

- **Custom vector DB** — Convex native + `@convex-dev/rag` is sufficient at our scale
- **ColBERT / late interaction** — overkill until we have evaluation data showing single-vector isn't enough
- **Self-hosted embeddings** — managed APIs are fine until cost becomes a concern at scale
- **Real-time web crawling** — we're a knowledge base, not a web search engine
- **Fine-tuned embeddings** — premature optimization; off-the-shelf models are strong enough

### Quick Wins (Ship This Week)

1. **Concatenate title + content for search index** — currently searching `content` only; adding title to the searchable content improves keyword recall with zero infrastructure changes
2. **Search result snippets** — highlight matching terms in results (extract surrounding text around match)
3. **Type-ahead with debounce** — prefix matching already works; optimize the UX
