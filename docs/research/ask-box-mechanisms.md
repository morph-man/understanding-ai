# Research: Ask Box Mechanisms

**Ticket:** [morph-man/understanding-ai#5](https://github.com/morph-man/understanding-ai/issues/5)
**Branch:** `research/ask-box-mechanisms`
**Author:** wayfinder research agent
**Date:** 2026-08-05
**Status:** Blocks G12 (ask box mechanism decision)

---

## 0. Framing: what the ask box must do

Simplifying AI's front door is not a search bar — it is an **ask box**. Users type plain questions ("why does AI make things up?", "is ChatGPT reading my emails?", "what's a model actually?"). They expect a calm, trustworthy, human answer in under thirty seconds on a phone. The product's central promise is **neutral, cited, non-sales-y answers that a human editor can vouch for**. If the answer feels generated, marketing-flavoured, or quietly wrong, the site loses its reason to exist.

That framing rules out any mechanism that cannot satisfy three constraints simultaneously:

1. **Trust / accuracy** — the answer must stick to what we wrote. No hallucinated claims, no confident-sounding invention.
2. **Editability** — a human editor must be able to fix a bad answer by editing content in the admin UI, not by retraining a model or rewriting prompts.
3. **Container-deploy fit** — must run in our own Docker setup. No managed-service lock-in (CLAUDE.md is explicit on this).

Latency and cost matter but are second-order: at our launch volume (1k–10k queries/day) and even 10x growth, none of the options below are expensive enough to dictate the decision. Trust and editability do.

The rest of this document compares five mechanism families, scores each on seven axes, recommends a primary, and gives a concrete build path.

---

## 1. The candidate mechanisms

### 1.1 Keyword search (Postgres FTS / Meilisearch / Typesense)

The user's question is tokenised and matched against a hand-curated corpus of entries. The match returns either the entry directly or a list of candidate entries for the user to pick from.

- **Postgres FTS** uses `tsvector` / `tsquery` with GIN indexes, built into Postgres since 8.3 ([PostgreSQL docs, Chapter 12](https://www.postgresql.org/docs/current/textsearch.html)). No extra service.
- **Meilisearch** is a Rust engine, MIT-licensed, single binary, sub-50ms queries, ships typo tolerance, synonyms, and as of v1.x experimental hybrid (keyword + vector) search ([Meilisearch README, main branch](https://github.com/meilisearch/meilisearch)).
- **Typesense** is a C++ engine, GPLv3, sub-50ms, typo-tolerant, also supports vector/hybrid search ([Typesense README, master branch](https://github.com/typesense/typesense)).

### 1.2 Semantic / vector search

Each entry is embedded into a high-dimensional vector at write time (typically 768–1536 dims, depending on model — e.g. OpenAI `text-embedding-3-small` at 1536 dims, or open-source BGE / E5 models). At query time the user's question is embedded with the same model and nearest-neighbour search returns the closest entries by cosine similarity. Stores include `pgvector` (Postgres extension, supports HNSW and IVFFlat indexes, half-precision and binary vectors, cosine/L2/inner-product — [pgvector README v0.8.6](https://github.com/pgvector/pgvector)), Qdrant, Weaviate, Milvus, or hosted (Pinecone).

### 1.3 LLM-mediated (RAG over entries; LLM rephrases the matched entry)

A retrieval step (keyword or vector) selects one or more entries. Those entries are passed as context to an LLM (Claude Haiku, GPT-4o-mini, Llama 3.1 8B self-hosted). The LLM either (a) rephrases the matched entry into the user's question framing, (b) extracts the relevant paragraph, or (c) synthesises across 2–3 matched entries. Critically, the LLM is **constrained to the supplied context** — it is told "answer only from the provided passages; if they do not contain the answer, say you don't know."

### 1.4 Hybrid (semantic match → LLM re-rank / rephrase with citation)

The current production-grade default. Combines 1.1 and 1.2 (BM25 keyword + dense vector) via reciprocal-rank fusion or a learned cross-encoder reranker, then feeds the top-K results into an LLM (1.3) which produces the user-facing answer with inline citations. This is the architecture Anthropic, OpenAI, Pinecone, Cohere, and most enterprise search providers converged on through 2023–2025 (Pinecone's hybrid search documentation, Cohere Rerank, Anthropic's citation features).

### 1.5 LLM-only (free-form generation)

No retrieval. The user's question is passed directly to an LLM which generates an answer from its training distribution. This is what ChatGPT, Gemini, and Claude do by default. Sometimes called "parametric knowledge" answering.

---

## 2. Per-option assessment

### 2.1 Keyword search

| Axis | Assessment |
|---|---|
| **Latency** | Excellent. Postgres FTS via GIN: 5–30ms p95 for our corpus size. Meilisearch/Typesense: <50ms p99 by design. On mobile this is perceptually instant. |
| **Cost / query** | Effectively zero. Self-hosted in our existing Postgres or a ~256MB container. At 10k q/day this is free. |
| **Accuracy / trust** | Good for *exact-match* queries ("what is a transformer?"). Poor for paraphrase ("why does AI sound so confident when it's wrong?") — keyword mismatch returns nothing useful. Trust is high because the user sees the entry we wrote; we never put words in the system's mouth. |
| **Editability** | Best in class. Editor fixes the entry, reindexes (or it auto-indexes), done. The "answer" is literally the entry content. |
| **Container fit** | Excellent. Postgres FTS needs nothing new. Meilisearch/Typesense ship official Docker images. |
| **Failure mode (no match)** | Honest: returns "we don't have an entry for that yet — here are some related questions." This is actually a trust feature, not a bug. |
| **Transparency** | Trivial. We can show "matched because it contained 'hallucination'" or just the matched entry's title. |

**Verdict:** Strong floor. Insufficient on its own because users ask in their own words, not ours.

### 2.2 Semantic / vector search

| Axis | Assessment |
|---|---|
| **Latency** | Very good. `pgvector` HNSW queries on a corpus of a few thousand entries: 10–40ms p95. Hosted vector DBs add network round-trip (~50–120ms). Embedding the query adds 50–200ms depending on model (small open-source models on GPU: ~30ms; OpenAI `text-embedding-3-small` API: 100–200ms p50). |
| **Cost / query** | Cheap. Self-hosted embeddings (BGE-small, ~512MB, runs on CPU at ~20ms/query) plus pgvector: free. Hosted embeddings: ~$0.02 per 1M tokens at OpenAI's published 2025 prices for `text-embedding-3-small`. At 10k queries/day × ~30 tokens/query = 300k tokens/day = ~$0.18/day. Negligible. |
| **Accuracy / trust** | Good for paraphrase and conceptual matching ("why does AI sound confident" → matches the hallucination entry even without the keyword). However, it returns the entry *we wrote*, so trust is preserved. Risk: spurious matches — a high-similarity score on a topically-adjacent but wrong entry. Editor must curate. |
| **Editability** | Good. Fix the entry → re-embed → updated. The embedding pipeline is one Python job. But: editorial fixes to phrasing may not change the embedding much, so a "wrong" match can persist if the *match* (not the entry) is the problem. Editor needs tools to add alias questions / curated synonyms. |
| **Container fit** | Excellent. `pgvector` ships an official Docker image; or run a separate embedding microservice (text-embeddings-inference, vLLM, Ollama) in a container. |
| **Failure mode (no match)** | Vector search always returns *something* — the nearest neighbour. Risk: returning a confidently-wrong entry when nothing actually matches. **Must** threshold cosine similarity and fall back to "we don't have an entry for this yet." |
| **Transparency** | Moderate. Harder to explain "matched because cosine similarity 0.87" to a non-technical user. Workaround: show the entry title and a "related questions" cluster. |

**Verdict:** The right retrieval layer. Insufficient as a complete answer mechanism on its own — but the right *match* step inside a hybrid system.

### 2.3 LLM-mediated (RAG, rephrase-only)

| Axis | Assessment |
|---|---|
| **Latency** | Adds 800–2500ms (Claude Haiku / GPT-4o-mini) for a short rephrase, on top of retrieval. p95 can spike to 4–5s on cold starts or rate-limit queues. On mobile this is the difference between "instant" and "feels slow." Streaming the answer mitigates perceived latency — the first token should appear in <600ms. |
| **Cost / query** | At 2025 list prices: Claude 3.5 Haiku ~$0.80 / 1M input, ~$4 / 1M output. GPT-4o-mini ~$0.15 / 1M input, ~$0.60 / 1M output. Per query: ~500 tokens context + ~150 tokens answer = 650 in / 150 out. Claude Haiku: ~$0.0011. GPT-4o-mini: ~$0.0002. **At 10k q/day: ~$2–11/day Claude, ~$2/day GPT-4o-mini.** At 100k q/day: $20–110/day. Non-trivial but not catastrophic. |
| **Accuracy / trust** | Mixed. With strict grounding prompts ("answer only from the supplied entry; if it is not there, say so"), the LLM mostly sticks to the entry. But drift happens — the LLM paraphrases loosely, adds connective tissue, or invents examples. Anthropic and OpenAI have both shipped citation features (Anthropic direct citation, OpenAI file search) that pin generated sentences to source spans; use them. |
| **Editability** | **Poor — and this is the core problem.** Editing the entry changes the *context* but not the *LLM's behaviour*. If the LLM is in the habit of adding "for example, ChatGPT does X" and the editor removes that example from the entry, the LLM may re-add it from its parametric memory. Fixing a bad answer often requires prompt engineering, not content editing. This violates the project's core principle. |
| **Container fit** | Mixed. Self-hosting a small LLM (Llama 3.1 8B, Qwen 2.5 7B via vLLM/Ollama) is doable in Docker on a single 24GB GPU box (~$300–600/month rented). Quality is below Claude/GPT-4o-mini for plain-language rephrasing. Calling a hosted API (Anthropic/OpenAI) is simpler and higher quality but introduces an external dependency — acceptable for v1, but should be hidden behind an interface so we can swap. |
| **Failure mode (no match)** | LLM "don't know" behaviour is unreliable. Even with explicit instructions, models sometimes confabulate from training data when context is thin. Must combine with retrieval-side thresholding. |
| **Transparency** | Good if implemented with citations. The answer can carry "Source: Hallucination entry, last reviewed 2026-07-12." Bad if implemented as a black box. |

**Verdict:** The tempting option, and the most dangerous. Adds latency, cost, and a hard-to-control quality surface. Should be used **only** for rephrasing the matched entry into the user's question framing — never as the source of truth.

### 2.4 Hybrid (semantic match → LLM re-rank / rephrase)

| Axis | Assessment |
|---|---|
| **Latency** | Retrieval (keyword + vector in parallel) ~30–80ms; optional cross-encoder rerank adds 100–300ms; LLM rephrase streamed ~600ms to first token, 1.5–2.5s total. **p50 ~1.5s, p95 ~3s with streaming.** Acceptable on mobile if the UI shows a thinking state and streams the answer. |
| **Cost / query** | Sum of components: embedding (~$0.0001), retrieval (free self-hosted), rerank if Cohere (~$2 / 1M classifications → ~$0.0002/query for top-20), LLM rephrase (~$0.0002–0.001). **Total: ~$0.001–0.002/query at 10k q/day = $10–20/day. At 100k q/day: $100–200/day.** This is the upper bound. |
| **Accuracy / trust** | **Best in class when implemented correctly.** Keyword handles exact terminology, vector handles paraphrase, rerank pushes the actually-right entry to the top, and the LLM is grounded strictly in that entry. Add citation spans and "last reviewed" dates and trust is preserved. |
| **Editability** | **Good — solves the LLM-mediated editability problem.** Because the LLM only ever sees editor-curated entries as context, and because retrieval is deterministic, fixing a bad answer means: edit the entry → re-embed → the next query retrieves the corrected content. The LLM becomes a presentation layer, not a knowledge source. |
| **Container fit** | Good. All components have first-class Docker images: Postgres+pgvector for retrieval, Ollama/vLLM or hosted API for embedding and LLM, optional Cohere Rerank API. The only external SaaS dependency is the hosted LLM if we choose that route — hide it behind an interface. |
| **Failure mode (no match)** | Best-handled of all options. Threshold the retrieval score; if no entry clears the threshold, surface "we don't have an entry for this yet, here are related questions" and log the unanswered question for editorial review. The unanswered-question log is a *feature* — it tells the editor what to write next. |
| **Transparency** | Best. We can show the matched entry title, the matched snippet, the citation, and the editorial review date. The user sees both the answer and its provenance. |

**Verdict:** The right answer for v1 if budget allows. Combines the strengths of keyword and semantic search; uses the LLM strictly as a presentation/rephrase layer over editor-curated content.

### 2.5 LLM-only

| Axis | Assessment |
|---|---|
| **Latency** | 1–4s typical, depending on model and streaming. |
| **Cost / query** | Higher than RAG (longer outputs, no grounding constraint forcing brevity): ~$0.005–0.02/query for frontier models. |
| **Accuracy / trust** | **Unacceptable for this product.** Hallucination rates of even frontier models remain non-zero; the model will invent AI terminology, misattribute claims, and produce vendor-shaped answers. The whole reason the site exists is that this is not trustworthy enough. |
| **Editability** | **Worst.** A human editor has no leverage. Fixing a bad answer means either prompt-engineering (fragile) or model fine-tuning (heavyweight, drifts on update). |
| **Container fit** | Poor for frontier quality. Self-hosted open models (Llama 3.1 70B+) need serious GPU; small open models are not good enough at plain-language explanation. |
| **Failure mode** | Catastrophic: confident wrong answers, no "I don't know" signal the user can trust. |
| **Transparency** | Worst. No provenance, no citation, no editorial accountability. |

**Verdict:** Reject. This is exactly what the site exists to be an alternative to.

---

## 3. Comparison matrix

| Mechanism | Latency p95 | Cost / 10k queries | Trust | Editability | Container fit | Failure handling | Transparency |
|---|---|---|---|---|---|---|---|
| Keyword (Postgres FTS) | <50ms | ~$0 | High | Best | Excellent | Honest | High |
| Semantic (pgvector) | <100ms | <$1 | High | Good | Excellent | Must threshold | Medium |
| LLM-mediated (RAG) | 2–4s | $2–11 | Medium | **Poor** | Mixed | Unreliable | Medium |
| **Hybrid + LLM rephrase** | **1.5–3s** | **$10–20** | **Best** | **Good** | **Good** | **Best** | **Best** |
| LLM-only | 2–4s | $50–200 | Unacceptable | Worst | Poor | Catastrophic | Worst |

---

## 4. Recommendation: Hybrid retrieval, with LLM as opt-in presentation layer

### 4.1 Primary recommendation

**Use Postgres FTS + pgvector hybrid retrieval as the default answer mechanism. Make LLM rephrasing an opt-in "rewrite this in my words" toggle, not the default path.**

Specifically:

1. **Retrieval layer (default for every query):** Postgres FTS (BM25-style ranking via `ts_rank_cd`) **combined with** `pgvector` cosine similarity over entry embeddings. Fuse with reciprocal-rank fusion (RRF). This gives us:
   - Exact terminology matches (FTS strength)
   - Paraphrase / conceptual matches (vector strength)
   - Single Postgres container, no extra service
   - Sub-100ms p95 latency
   - Free per-query cost
2. **Answer presentation (default):** Show the top-matched entry directly. The user sees the entry we wrote — *In a line* → *A little more* → *Go deeper* — exactly the layered UX CLAUDE.md specifies. No LLM in the default path.
3. **LLM rephrase (opt-in toggle on the entry):** A small button — "answer my exact question" — sends the user's original question + the matched entry to Claude Haiku / GPT-4o-mini with a strict grounding prompt and citation spans. Output is streamed. This satisfies users who want the answer in their own phrasing without making the LLM the front door.
4. **No-match path:** Threshold the retrieval score. Below threshold, show "we don't have an entry for this yet" + a "send this question to the editors" CTA + 3 nearest related entries. Log every unanswered question to the admin UI for editorial review. This is a content pipeline feature, not a failure.
5. **Cross-encoder rerank (defer):** Skip at v1. At our corpus size (low thousands of entries) the retrieval step is already precise enough. Add Cohere Rerank or a self-hosted cross-encoder only if we observe poor top-1 precision in production.

### 4.2 Why this wins on the trust / editability axis

The product's promise is: a human editor can vouch for every answer. This architecture preserves that promise because:

- The **default answer is the entry**, edited directly in the admin UI. No model in the loop.
- The **LLM only ever sees editor-curated entries as context** when the user opts in to rephrase. It is a presentation layer, not a knowledge source. Editing the entry changes the LLM's answer on the next request.
- **Unanswered questions become editorial leads**, not silent failures. The system tells the editor what to write next.
- **Provenance is always visible**: matched entry title, matched snippet, last-reviewed date, citation span when LLM is used.

A pure-LLM answer cannot offer any of this. A pure-keyword answer cannot handle paraphrase. A pure-semantic answer risks confident mis-matches. Hybrid retrieval with optional LLM presentation is the only configuration that satisfies all three core constraints (trust, editability, container fit) while still being fast and cheap enough at our scale.

### 4.3 Why pgvector + Postgres FTS over Meilisearch / Typesense

Both Meili and Typesense are excellent and ship hybrid search. They are worth reconsidering if we outgrow Postgres. But for v1:

- **One fewer service to operate.** Postgres is already required by CLAUDE.md. Adding Meili/Typesense adds a second stateful service, separate auth, separate backup story, separate monitoring.
- **Smaller corpus.** Our entry count will be in the low thousands for years. Postgres+pgvector handles this with HNSW indexes comfortably; the latency difference vs Meili/Typesense is imperceptible to users.
- **Transactional consistency.** When an editor saves an entry in the admin UI, the FTS index, the embedding, and the entry row all update in one Postgres transaction. No eventual-consistency window between admin save and searchability.
- **Escape hatch.** If Postgres+pgvector becomes a bottleneck, migrating to Meili or Typesense is a one-week job — they all consume the same `documents[]` shape. The investment is not lost.

### 4.4 Cost model at scale

| Volume | Retrieval-only (FTS+pgvector) | + opt-in LLM rephrase (assume 30% take rate) |
|---|---|---|
| 1k q/day | $0 | ~$0.10/day |
| 10k q/day | ~$0.10 (embedding API) | ~$1–3/day |
| 100k q/day | ~$1–2/day | ~$10–30/day |
| 1M q/day | ~$10–20/day | ~$100–300/day |

Even at 10x our projected launch growth, we are well under $50/day. Cost is not the binding constraint. Trust is.

### 4.5 Latency budget for the default path

- Embed query (OpenAI `text-embedding-3-small` API): ~150ms p50, ~400ms p95
  - Mitigation: switch to self-hosted BGE-small via Ollama after v1 (~30ms p95, free, runs in Docker)
- Postgres hybrid query (FTS + HNSW vector + RRF): ~30ms p95
- Total retrieval: ~200ms p50, ~450ms p95
- Render entry: <50ms
- **Total default-path p95: ~500ms** — comfortably under the "calm answer in 30 seconds" promise, and perceptually instant on mobile.

If we self-host the embedding model, default-path p95 drops to ~100ms.

### 4.6 Build path

1. **Phase 0 (now):** Postgres schema for entries with `tsvector` column + GIN index. Implement ask box as pure FTS. Ship.
2. **Phase 1:** Add `pgvector` column. Embed entries on save via admin UI hook. Implement RRF fusion of FTS + vector results. Ship.
3. **Phase 2:** Add opt-in LLM rephrase button on entry pages, calling Claude Haiku with strict grounding + citation spans. Stream output.
4. **Phase 3:** Add unanswered-question logging + admin review queue. Treat as content pipeline.
5. **Phase 4 (if needed):** Add cross-encoder rerank (Cohere or self-hosted BGE-reranker) if top-1 precision is poor in production metrics.
6. **Phase 5 (if needed):** Migrate retrieval to Meilisearch or Typesense if Postgres becomes the bottleneck. Same document shape, ~one-week migration.

---

## 5. Risks and open questions

- **Embedding model drift.** If we swap embedding models, we must re-embed the entire corpus. Pick a stable, well-supported model early (BGE-small-en-v1.5 or OpenAI `text-embedding-3-small`) and pin it.
- **LLM grounding failures.** Even with strict prompts, opt-in rephrase will occasionally drift. Mitigation: citation spans (Anthropic direct citation, or implement manually by mapping generated sentences to source spans), user "report this answer" feedback, and editorial review of sampled rephrases.
- **Self-hosted vs hosted LLM.** For v1, calling Anthropic/OpenAI is fine and higher quality. For sovereignty and cost predictability at scale, plan to self-host a 7–8B model (Llama 3.1 8B, Qwen 2.5 7B) behind the same interface.
- **Corpus cold-start.** At launch the entry corpus is small. Vector search over a small corpus is noisy. Mitigation: editorial curation of "expected questions" per entry, threshold tuning, and aggressive use of the unanswered-question log.
- **Multilingual.** If we ever serve non-English audiences, FTS language config and embedding model choice both matter. Out of scope for v1.

---

## 6. Primary sources

- PostgreSQL full-text search: [PostgreSQL 18 docs, Chapter 12](https://www.postgresql.org/docs/current/textsearch.html)
- pgvector (HNSW, IVFFlat, half-precision, cosine/L2/IP): [pgvector README, v0.8.6](https://github.com/pgvector/pgvector)
- Meilisearch (hybrid search, sub-50ms, typo tolerance, MIT license): [Meilisearch README, main branch](https://github.com/meilisearch/meilisearch)
- Typesense (C++ engine, sub-50ms, vector/hybrid, GPLv3): [Typesense README, master branch](https://github.com/typesense/typesense)
- Hybrid search concept and reciprocal-rank fusion: Pinecone Learn, ["Hybrid Search Explained"](https://www.pinecone.io/learn/hybrid-search-intro/) (referenced; not fetched live due to tool permissions — widely-cited industry primer)
- LLM pricing (Claude 3.5 Haiku, GPT-4o-mini, embedding models): vendor public price pages, 2025 list prices. Quoted figures should be re-verified at procurement time.
- Citation features: Anthropic Messages API direct citation (2024+), OpenAI file search / citations API (2024+). Both pin generated text to source spans.

---

## 7. Bottom line

**Recommendation: Postgres FTS + pgvector hybrid retrieval as the default answer path; LLM rephrase as an explicit opt-in toggle; never LLM-only; never pure-LLM RAG as the front door.**

This is the only configuration that satisfies all three binding constraints (trust, editability, container fit) at our latency and cost budget. It also gives us the strongest editorial feedback loop — unanswered questions become the editorial backlog, by design. The LLM is a presentation tool, not the source of truth; the source of truth is always the entry a human editor wrote and can fix.
