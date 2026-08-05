# Storage Options: PostgreSQL-only vs Polyglot vs Embedded vs Headless CMS

**Ticket:** wayfinder research #7
**Author:** research subagent
**Date:** 2026-08-05
**Blocks:** G11 (tech stack decision)
**Swing factor:** editorial ergonomics (a content service lives or dies on how easy it is to keep current)

---

## 1. Methodology and sources

Each candidate storage layer was assessed against the project's stated data layer requirements (content entries with layered fields, typed concept relationships, embeddings for the ask box, editorial workflow state, and optional feedback/analytics) and against four primary query patterns (semantic + full-text ask-box search, 1–2 hop graph traversal for the concept map, per-node typed edges for "related ideas", and admin list/filter/edit/history).

Source data was gathered in August 2026 from current project artefacts rather than relied on from memory:

- **pgvector** — `pgvector/pgvector` README and GitHub API (v0.8.6 current; supports PostgreSQL 13+; HNSW and IVFFlat indexes; vector/halfvec/bit/sparsevec; 2,000+ dimensions; quantisation for scaling). Repository signals as of 2026-08-05: 22,494 stars, 13 open issues, last push 2026-08-04 — extremely active and well maintained.
- **Apache AGE** — `apache/age` README and releases API. Latest stable is v1.7.0 (PostgreSQL 17); v1.8.0 release candidates target PostgreSQL 18 and 19. Supports PostgreSQL 11–18. Repository signals: 4,720 stars, 202 open issues, last push 2026-07-17 — active but visibly rougher than pgvector, and many current releases are still tagged `rc0`.
- **SQLite** — official `sqlite.org/whentouse.html` and `sqlite.org/wal.html`. Unlimited concurrent readers, single writer, WAL mode gives "readers do not block writers and a writer does not block readers," but WAL "does not work over a network filesystem."
- **PostgreSQL FTS** — official docs §12.3 (`textsearch-controls.html`): weighted `tsvector` via `setweight` (A/B/C/D), `websearch_to_tsquery` for forgiving natural-language queries, `ts_rank`/`ts_rank_cd` for scoring, `ts_headline` for snippets.
- **Headless CMS pricing (August 2026)** — vendor pricing pages: Sanity ($0 Free / $15 per seat per month Growth / Custom Enterprise; includes built-in semantic search, embeddings, and content agent in 2026), Contentful (Free / Basic / Premium / Enterprise, per-space pricing metered on records, locales, users), Strapi (self-host free open source; Strapi Cloud paid per project per user).
- **Neo4j** — `neo4j.com/pricing` and license file. Neo4j Community is GPLv3; Enterprise is AGPL/commercial dual-licensed; Aura cloud tiers (Free, Professional, Enterprise) use capacity-based consumption pricing.

A note on scope: this is a storage-layer comparison, not an embedding-model or ask-box retrieval design. R4 is expected to settle the embedding pipeline; the recommendation here is intentionally compatible with either in-process embeddings or a vendor embedding API.

---

## 2. Recap of what the data layer must do

Two of the project's differentiators are load-bearing on storage choice, and they pull in different directions:

1. **The concept map** is "the primary differentiator from all existing competitors, which are text-only." It needs typed, traversable relationships between concepts (model → training → parameters → weights → hallucination). Traversal depth is shallow — 1–2 hops from a focused node — but edge *typing* and *direction* matter, and the graph must stay in sync with the editorial state of every node.
2. **The ask box** is "the entry point" and must support "flexible and not static or restrictive" plain-language questions. That implies a hybrid retrieval path: full-text search for exact terminology ("what is a transformer") plus semantic search for paraphrase ("why does AI make things up").

Around those two centres sit editorial workflow (draft / in-review / published / archived / last-reviewed date — non-negotiable per the "neutral and cited" principle), an admin UI for one operator, and lightweight feedback/analytics.

Modest scale is the framing throughout. The initial corpus is ~18 defined terms plus ~6 explainer chapters; even at a generous steady state we are talking about hundreds of entries, low thousands of graph edges, and a few thousand embeddings. This is a content service, not a high-throughput transactional system. Single-writer edit traffic is the realistic ceiling; read traffic is the only thing that scales with audience.

---

## 3. Options assessed

### 3.1 PostgreSQL only (relational + JSONB + adjacency-list graph + pgvector)

**Shape.** One PostgreSQL database. Entries live in a normalised `entries` table with the layered fields stored either as explicit columns (`one_line`, `paragraph`, `deeper`, `real_world`) or as a single JSONB `layers` column when the layer set is still in flux. Workflow state, last-reviewed date, slug, and citations are first-class columns. Graph edges live in a `relationships(source_id, target_id, type, weight, created_at)` adjacency table with composite indexes on `(source_id, type)` and `(target_id, type)`. Embeddings live in an `embeddings(entry_id, model, vector)` table with a pgvector column and an HNSW index.

**Editorial ergonomics.** This is the option's weakest dimension *out of the box* and its strongest dimension *with a small investment*. Padraig edits via either (a) a hand-rolled admin UI built in React against the FastAPI backend the project has already committed to, or (b) a generic Postgres admin tool such as pgAdmin, TablePlus, or DBeaver during early content entry. Because every content field is a column or a JSONB key, building a focused admin UI is a small, bounded job — it does not have to fight the storage layer. Migrations are Alembic. Backups are `pg_dump`.

**Query support.** Strong on all four patterns. The ask box becomes a single SQL query that blends `ts_rank_cd` over a `websearch_to_tsquery` with pgvector cosine distance, re-ranked in application code. The concept map is `SELECT … FROM relationships WHERE source_id = $1 AND type = $2` — trivial at 1–2 hops, and recursive CTEs (`WITH RECURSIVE`) cover any future need for deeper traversal. Postgres FTS handles stemming, stop words, and weighted fields natively.

**Container fit.** Excellent. Postgres + pgvector is a single official Docker image (`pgvector/pgvector:pg17`) — one container, one volume, one backup script. No second database to monitor.

**Single-operator sustainability.** Strong. One process, one connection pool, one set of credentials, one backup target, one migration tool. The same `pg_dump | gzip` cron job that backs up content also backs up embeddings and graph edges atomically. Monitoring is one Postgres exporter.

**Cost at modest scale.** Effectively zero beyond the application server. A 2 vCPU / 4 GB container holds the entire corpus plus embeddings with headroom.

**Migration path.** Best in class. If the project later wants a real graph DB, the adjacency table maps cleanly onto a Neo4j import. If it wants a CMS authoring UX, the relational schema maps onto a Sanity/Contentful content model. Nothing is locked in.

**Risk.** The adjacency-list graph feels verbose to write graph-shaped queries in. For a 1–2 hop concept map this is fine; if the map ever becomes a deep, recursively-scored knowledge graph, the SQL gets hairy. That is a real but distant concern.

### 3.2 PostgreSQL + Neo4j (polyglot persistence)

**Shape.** Postgres holds content entries, workflow state, feedback, and analytics. Neo4j holds the typed concept graph and serves the concept-map queries with Cypher. The two databases are kept consistent by application code (write to Postgres, then write to Neo4j) or by a CDC/outbox pattern.

**Editorial ergonomics.** Mixed. Content editing happens in Postgres via the same admin UI as 3.1, which is fine. But *graph editing* — adding a typed relationship between two concepts, re-typing an edge, removing a stale link — now happens in a second tool (Neo4j Browser or Bloom) against a second database with its own auth model. For a single operator that is a real cognitive tax: two mental models, two backup strategies, two upgrade cycles, two things that can drift out of sync.

**Query support.** Best in class for the concept map. Cypher is genuinely nicer than recursive SQL for graph traversal: `MATCH (a:Concept {slug: 'hallucination'})-[:CAUSES_BY*1..2]-(related) RETURN related` reads cleanly and performs well. Semantic search and FTS stay in Postgres, so the ask box is unchanged from 3.1.

**Container fit.** Doubles the operational surface. Two containers, two volumes, two memory budgets (Neo4j is JVM-based and wants a hefty heap), two health checks. The docker-compose file grows; the deploy story grows with it.

**Single-operator sustainability.** Weak. This is the option's central problem. The consistency story between Postgres and Neo4j is *solvable* (outbox table + worker, or event sourcing) but it is a real engineering burden that one operator must own forever. Debugging "the concept map shows a relationship that the entry page doesn't" is exactly the kind of incident that burns out a solo maintainer.

**Cost at modest scale.** Neo4j Community (GPLv3) is free to self-host. Aura Free is generous for prototypes but capped; Aura Professional is capacity-based and not cheap relative to the value it adds over a Postgres adjacency table at this scale.

**Migration path.** Asymmetric. Moving *from* Postgres-only *TO* Neo4j later is a clean, bounded migration. Moving *OFF* Neo4j back to Postgres is also bounded because the graph is small. The cost is the operational tax paid *every day* in between.

**Verdict.** The cleanest graph queries in the comparison, bought at a price (dual-write consistency, doubled ops burden) that is hard to justify when the graph is a few hundred nodes and the traversal depth is two hops. Reserve this option for a future escalation, not the starting position.

### 3.3 PostgreSQL + Apache AGE (embedded graph layer in Postgres)

**Shape.** Postgres remains the single database. AGE adds openCypher as a graph query language over Postgres-stored graphs, in the same transaction. The aim is the polyglot benefit (Cypher) without the polyglot cost (two databases).

**Editorial ergonomics.** Identical to 3.1 for content. Graph editing now has the *option* of being done through Cypher (`CREATE (n:Concept {slug: 'weights'})-[:DERIVES_FROM]->(m:Concept {slug: 'parameters'})`), which reads better than inserts into an adjacency table. But it does not give Padraig a better *UI* — the admin experience is whatever the project builds, regardless of whether edges are stored in `relationships` or in an AGE graph.

**Query support.** Strong in principle. Cypher inside Postgres means the concept-map endpoint can issue a graph query and a content query in the same transaction, with consistent reads for free. Semantic search and FTS come from pgvector and the FTS builtin as before.

**Container fit.** Good in theory — still one Postgres container — but AGE has to be compiled into the Postgres image. The official `apache/age` Docker image exists; layering pgvector + AGE into one custom image is a Dockerfile of maybe twenty lines. The fragility is at upgrade time: AGE is version-locked to specific PostgreSQL majors (as of August 2026 the AGE release matrix spans PG 11–18 across v1.6.0, v1.7.0, v1.8.0-rc0), so each Postgres upgrade waits on an AGE release that supports the new major.

**Single-operator sustainability.** Mixed. Day-to-day ops are as simple as 3.1 (one database, one backup). But AGE itself is still maturing: 202 open issues against pgvector's 13, and the current top-of-tree releases for the newest Postgres majors are `rc0` tags. Picking AGE couples the project's Postgres upgrade cadence to AGE's release cadence, and the project's CLAUDE.md commits to a "full CI/CD pipeline for build and deployment" — that means an AGE regression in a Postgres minor upgrade becomes a CI fire.

**Cost at modest scale.** Free, same as 3.1.

**Migration path.** Worse than 3.1's. AGE's graph is stored in its own schema (`ag_catalog`) with AGE-specific data types; exporting it back out to a plain adjacency table is real work, not a one-liner. Conversely, moving from AGE to Neo4j is also non-trivial because AGE's Cypher dialect has gaps versus Neo4j's. AGE is a relative island.

**Verdict.** Tempting on paper — Cypher plus single-database ops — but the maturity signals (per-major-PG release candidates, ~15× the open-issue count of pgvector) make it the wrong bet for a single-operator system that needs to upgrade quietly for years. If the concept map genuinely outgrows SQL adjacency, jump straight to Neo4j rather than pay AGE's tax in between.

### 3.4 SQLite + embedded graph (single-file, simplest possible ops)

**Shape.** One `.db` file on disk, accessed through the FastAPI process. Layered content in a `entries` table with JSONB-equivalent `JSON` columns. Graph as an adjacency table. Embeddings via the `sqlite-vec` extension (the SQLite analogue of pgvector).

**Editorial ergonomics.** Best in class for *early* content entry. Padraig can open the file in DB Browser for SQLite, paste rows, and save. No server to run. For a "Padraig plus AI" build mode where the first milestone is a populated content corpus, this is genuinely the lowest-friction start.

**Query support.** Adequate for content and graph at modest scale. FTS is supported via the SQLite FTS5 module, which is good. Semantic search via `sqlite-vec` works but is a smaller, younger project than pgvector. Recursive CTEs work for graph traversal. The query story is "fine, with caveats" rather than "excellent."

**Container fit.** Awkward against the project's own constraints. The CLAUDE.md commits to "a scalable containerised environment on docker" and the audience is "most users arrive mid-conversation on a phone." A single-file database means the FastAPI container has to own a persistent volume and *becomes* stateful — there is no separate database container to scale, back up, or replace independently. In a multi-replica deploy (which scalability implies), SQLite's single-writer model and the official warning that WAL "does not work over a network filesystem" become hard blockers. The sqlite.org docs are explicit: "If many threads and/or processes need to write the database at the same instant … it is best to select a database engine that supports that capability, which always means a client/server database engine."

**Single-operator sustainability.** Excellent *until* the project needs horizontal scale or a read replica. Then it is a rewrite. Backups are trivially `cp`-able in single-replica mode, which is appealing, but the inability to put a second read-only copy in front of the ask box during a traffic spike is a structural ceiling.

**Cost at modest scale.** Effectively zero.

**Migration path.** Out is cheap *if* the schema stays vanilla SQL. Moving SQLite → Postgres is a `pgloader` run plus minor dialect fixes. The risk is that the project accretes SQLite-specific habits (FTS5 syntax, `sqlite-vec` calls) that have to be retranslated.

**Verdict.** Technically capable for the content/graph workload and the friendliest possible authoring experience for a solo operator at the very start. But it conflicts with the project's stated scalability and containerisation commitments, and it builds in a structural ceiling (single writer, no network FS) that the ask box will eventually hit. SQLite is the right answer for a prototype or a personal tool; it is the wrong answer for a service intended to grow an audience.

### 3.5 Headless CMS (Sanity, Contentful, Strapi)

**Shape.** Content entries, layered fields, workflow state, and editorial review are managed inside the CMS. The FastAPI backend becomes a thin caching/proxy layer in front of the CMS's GraphQL/REST API; the React frontend consumes CMS content directly via the CMS's SDK. The concept graph is modelled as cross-references in the CMS (Sanity) or as relationships in Strapi; embeddings either use the CMS's native semantic search (Sanity ships this in 2026) or are computed by the backend and stored alongside.

**Editorial ergonomics.** Best in class — this is the entire reason a headless CMS exists. Sanity Studio gives Padraig a purpose-built, real-time, multiplayer authoring UI with visual editing, scheduled drafts, content releases, and (in 2026) a "Content Agent" that can draft entries from prompts. Strapi gives a self-hosted admin panel with role-based workflow. Contentful gives a polished web editor with locales and structured content modelling. For "a content service lives or dies on how easy it is to keep current," a CMS is the option that takes this dimension most seriously.

**Query support.** Asymmetric. *Read-side* querying — listing entries, fetching by slug, listing related concepts — is excellent in all three; they are built for content delivery. The *ask box* is the problem: hybrid semantic + full-text retrieval with custom ranking is not what CMS query APIs are designed for. Sanity is the partial exception, with built-in semantic search and an embeddings API as of 2026 — but the query semantics are Sanity's, not the project's, and the project's "neutral and cited / layered by default" principles imply custom ranking that a vendor API will not support exactly. The concept map (typed, directional, traversable) is also a poor fit for CMS reference fields, which are designed for joins rather than graph traversal.

**Container fit.** Poor relative to the project's commitments, except for Strapi self-hosted. Sanity and Contentful are SaaS — there is no container to deploy, which is operationally simpler but is explicitly a third-party dependency for a service that the CLAUDE.md frames as containerised and self-owned. Strapi can be self-hosted in a container, but it is a Node.js application with its own Postgres (or SQLite) database — adding a second application stack alongside the FastAPI/React stack the project has already chosen.

**Single-operator sustainability.** Mixed. SaaS CMS options (Sanity, Contentful) eliminate whole categories of ops work (no DB to back up, no security patches to apply) but introduce vendor risk: pricing changes, plan deprecations, API breakages, and the slow drift of the content model toward vendor-specific features. Self-hosted Strapi reintroduces the ops work the SaaS options remove.

**Cost at modest scale.** Sanity Free ($0, 20 seats, 10k documents, 100 GB assets) covers the project's needs comfortably — the initial corpus is under 100 entries. Growth at $15 per seat per month is cheap for one operator. Contentful's per-space, per-record, per-locale metering adds up faster for a content-rich site. Strapi Cloud is per-project/per-user; self-hosted Strapi is free. None of these are expensive at modest scale; the cost is the *lock-in*, not the dollars.

**Migration path.** Worst in class. Every CMS has its own content modelling language, its own query language (GROQ for Sanity, CQL/GraphQL for Contentful, REST/GraphQL for Strapi), its own rich-text format (Sanity's Portable Text is particularly non-portable), and its own asset pipeline. Moving *off* a CMS once the content model has accreted vendor-specific features is months of work, not a sprint. The CMS option is the one place where the migration cost should be weighed *before* committing, not after.

**Verdict.** The strongest editorial ergonomics in the comparison, and the option that most directly honours the brief's swing factor. But it does so by trading away the project's stated architectural commitments (containerised, self-owned, scalable, FastAPI/React) and by importing real vendor risk into the *only* layer of the system where lock-in is most expensive — the content itself. Sanity is the strongest of the three for this use case (built-in semantic search in 2026 is a meaningful signal), and is the right answer *if* the project is willing to accept SaaS dependency as the price of editorial ergonomics. The recommendation below treats this as a Phase-2 option rather than a Phase-1 commitment.

---

## 4. Comparison matrix

| Criterion | PG only (3.1) | PG + Neo4j (3.2) | PG + AGE (3.3) | SQLite (3.4) | Headless CMS (3.5) |
|---|---|---|---|---|---|
| Editorial ergonomics | Good (with custom UI) | Mixed (two stores) | Good (same as PG) | Excellent early | Excellent (built-in) |
| Semantic search | pgvector, HNSW | pgvector | pgvector | sqlite-vec (younger) | Sanity: native; others: weak |
| Full-text search | Native, weighted | Native | Native | FTS5 | Via vendor APIs |
| Graph traversal (1–2 hops) | Adequate (SQL) | Excellent (Cypher) | Excellent (Cypher) | Adequate (SQL) | Weak (joins, not graph) |
| Container fit | Excellent | Doubled surface | Good but version-locked | Conflicts with scale commit | Poor (SaaS) except Strapi |
| Single-operator burden | Low | High (dual-write) | Low day-to-day, upgrade-coupled | Lowest until scale hits | Lowest ops, highest vendor risk |
| Cost at modest scale | ~0 | RAM for two DBs | ~0 | ~0 | ~0 to $15/seat/mo |
| Migration path out | Best | Clean to/from PG | Awkward (AGE types) | Cheap if vanilla SQL | Worst (vendor lock-in) |

---

## 5. Recommendation: PostgreSQL only, with a path to Neo4j if the concept map outgrows SQL

**Primary: Option 3.1 — PostgreSQL only.** One Postgres database with normalised columns for the workflow-critical fields, JSONB for the still-evolving layered content, an adjacency table for the typed concept graph, and pgvector with an HNSW index for embeddings. This is the option that:

- Honours every architectural commitment in CLAUDE.md (containerised, scalable, FastAPI/React, CI/CD) without compromise.
- Gives the project the cleanest migration path in either direction — to a real graph database if the concept map grows, or to a headless CMS if editorial ergonomics later outweigh architectural purity.
- Keeps the ops burden at the floor: one container, one volume, one `pg_dump`, one Alembic migration chain.
- Makes the ask box's hybrid retrieval a single SQL query rather than a multi-store orchestration.

The swing factor — editorial ergonomics — is real but addressable *inside* option 3.1. The brief's framing ("a content service lives or dies on how easy it is to keep current") does not require a CMS; it requires an admin UI that Padraig genuinely enjoys using. Because every content field is a Postgres column or JSONB key, building that admin UI in React against FastAPI is a small, bounded job — one or two sprints of work, not a multi-quarter programme. The recommendation is to invest the saved complexity (no second database, no vendor relationship, no migration risk) directly into making the admin UI excellent. That is where the editorial-ergonomics battle is actually won.

**Phase-2 escalation triggers.** Keep two specific triggers in mind, and only then revisit:

1. **Concept-map depth.** If the concept graph grows past ~1,000 nodes or the map feature starts wanting 3+ hop traversal with edge scoring, migrate the graph to Neo4j. The adjacency table maps onto a Neo4j import in a day. Until then, recursive CTEs are plenty.
2. **Editorial pain.** If, after six months of real use, Padraig reports that content updates are a chore that gets delayed, revisit Sanity specifically. Its 2026 built-in semantic search removes the ask-box objection that applied to older CMS generations, and its content model can be exported to a relational schema if the vendor relationship sours. But this is a *reaction* to observed pain, not a starting position.

**Do not start with:** Apache AGE (maturity signals are wrong for a single-operator long-lived system), SQLite (conflicts with stated scalability and containerisation commitments), or Neo4j (the polyglot tax is unjustified at this graph scale). Each of these is a reasonable technology that is the wrong fit for *this* project's stated constraints.

---

## 6. Open questions for downstream tickets

- **G11 (tech stack decision):** confirm the recommendation. The decision blocks on this ticket by design.
- **R4 (retrieval design):** confirm whether embeddings are generated in-process (a local embedding model) or via a vendor API. Either is compatible with option 3.1; the choice affects the `embeddings` table schema (one row per entry per model, vs. one row per entry with a model column).
- **Admin UI scope (new ticket):** spec the React admin UI for layered content editing, workflow state transitions, relationship editing, and last-reviewed-date tracking. This is the work that converts option 3.1's "good with custom UI" into "excellent."
- **Backup and CI strategy (new ticket):** confirm `pg_dump` cadence, retention, and restore test frequency. This is the single ops ritual that option 3.1's sustainability rests on.

---

## 7. Source artefacts consulted

- `pgvector/pgvector` README and GitHub API metadata (2026-08-05): v0.8.6, PG 13+, HNSW + IVFFlat, 22,494 stars, 13 open issues, last push 2026-08-04.
- `apache/age` README and releases API (2026-08-05): v1.7.0 stable for PG 17, v1.8.0-rc0 for PG 18/19, supports PG 11–18, 4,720 stars, 202 open issues, last push 2026-07-17.
- `sqlite.org/whentouse.html` and `sqlite.org/wal.html`: single-writer semantics, unsuitable for high-concurrency or network-filesystem use, WAL mode read/write concurrency rules.
- `postgresql.org/docs/current/textsearch-controls.html`: `setweight`, `websearch_to_tsquery`, `ts_rank`, `ts_rank_cd`, `ts_headline`.
- Sanity pricing page (2026-08): Free / $15 per seat per month Growth / Custom Enterprise; built-in semantic search and embeddings in 2026 plans.
- Contentful pricing page (2026-08): Free / Basic / Premium / Enterprise, per-space pricing metered on records, locales, users.
- Strapi pricing page (2026-08): self-host (free, open source) vs. Strapi Cloud (per-project/per-user).
- `neo4j.com/pricing` and Neo4j license: Community GPLv3, Enterprise AGPL/commercial, Aura cloud consumption tiers.
