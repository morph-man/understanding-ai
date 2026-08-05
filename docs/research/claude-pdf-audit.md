# Audit: `CLAUDE.md` vs `Simplifying-AI-Proposal.pdf`

**Ticket:** wayfinder research #3
**Branch:** `research/claude-pdf-audit`
**Date:** 2026-08-05
**Status:** Findings — feeds the proposal pack's "explicit decisions" list.

## Scope and methodology

Both documents are inputs to the proposal pack; neither is contract. The aim of this audit is to surface every place they agree, differ, or leave an ambiguity that the proposal pack must resolve.

**Important note on the CLAUDE.md source.** At the time of this audit there are effectively two versions of `CLAUDE.md` in play:

- **CLAUDE.md (committed)** — the file as it exists at commit `cfb7860` (the worktree HEAD). This version is PDF-aligned: it carries the launch-phase table, the term-entry content model, and a "What this is not" section, but it names no technology and has no Admin UI, Directory, or Architecture section.
- **CLAUDE.md (working tree, uncommitted)** — the modified file in the parent working tree (`git diff CLAUDE.md`). This version drops the launch phases, content model and "What this is not" list, and adds Directory Structure, a Content section, an Admin UI requirement, and an Architecture & Technology block (React, FastAPI, PostgreSQL, Docker, CI/CD, graph DB, DESIGN.md).

The ticket prompt's topics (React + FastAPI + PostgreSQL + Docker + CI/CD; Admin UI; DESIGN.md) are drawn from the **working-tree** version. To be thorough, the per-topic tables below treat the working-tree version as the operative CLAUDE.md (because it is what the proposal pack is being assembled against), and flag every place where the committed version diverges. The version split is itself a finding — see "Document hygiene" below.

**Method.**

1. Read `Simplifying-AI-Proposal.pdf` in full (9 pages, ~340 lines extracted via `pdftotext -layout`).
2. Read both CLAUDE.md versions in full (committed + working-tree diff).
3. Walk the documents side by side across fourteen topic areas: audience, purpose/positioning, content types, content sourcing, content model, design principles, look and feel, design language, concept map, ask box, admin UI, tech stack, sustainability/funding, phasing — plus document hygiene as a fifteenth.
4. For each topic, record what each document says, the gap or conflict, and whether the proposal pack must make an explicit choice.
5. Roll everything flagged "resolution required" into the final list.

A note on tone: the PDF is descriptive prose ("the experience should feel like relief"); CLAUDE.md is prescriptive ("the system shall"). Where the PDF describes an intent and CLAUDE.md converts it into a requirement, that is mostly an agreement, not a conflict — but it is recorded so the proposal pack is explicit about which artefact is the source of truth for which kind of statement.

---

## 1. Audience definition

| topic | CLAUDE.md says | PDF says | gap / conflict | resolution required? |
|---|---|---|---|---|
| Audience | "not developers — it's teachers, nurses, parents, and managers" wanting "a calm, trustworthy answer in under thirty seconds." | "teachers, managers, nurses, parents, small-business owners, retirees, public servants and students"; "intelligent adult with no technical background and no desire to acquire one"; twenty-second answer; "capable person reading it on their phone for the first time." | PDF's list is broader (adds small-business owners, retirees, public servants, students). CLAUDE.md's "under thirty seconds" is slightly looser than the PDF's repeated "twenty seconds." Conceptually aligned. | **Yes — minor.** Pin the audience list (use the PDF's longer list) and the time-to-answer target (pick 20s or 30s and use it consistently). |

## 2. Purpose and positioning

| topic | CLAUDE.md says | PDF says | gap / conflict | resolution required? |
|---|---|---|---|---|
| Purpose | "plain-language online reference"; turns the "Understanding AI" guide into a "living, searchable web service." | "calm public utility for understanding AI"; "closer in spirit to a well-made public library explainer or a trusted plain-English health site than to a tech blog." Proposition: "the calm, trustworthy, plain-language place you go when AI language leaves you behind." | Aligned in substance. PDF has a richer positioning vocabulary ("public utility", "library/health-site") that CLAUDE.md does not use. | No — agreement. Optionally borrow the PDF's "public utility" framing for the pack's positioning section. |
| Differentiator | Concept map is "the primary differentiator from all existing competitors, which are text-only." | Four differentiators: question-first, layered answers, connections-made-visible, neutral+human. "The map is the single feature the entire competitive field lacks." | CLAUDE.md singles out one differentiator (the map); PDF lists four and treats the map as first among equals. | **Yes — minor.** State all four differentiators in the pack; don't rely on the map alone. |

## 3. Content types — the core five

| topic | CLAUDE.md says | PDF says | gap / conflict | resolution required? |
|---|---|---|---|---|
| Ask box | Listed as content type 1, "the entry point"; "translates jargon, not the user." Working-tree adds "It should be flexible and not static or restrictive." | Section 5a: "the front door"; understands everyday phrasing and near-misses; "always lands the reader on a clear answer rather than a list of blue links." | Aligned. Working-tree "flexible and not static or restrictive" is new and has no PDF anchor. | **Yes — minor.** Clarify what "flexible, not static or restrictive" means operationally (synonym handling? query rewriting? free-text vs. guided?) — the PDF does not commit to a mechanism. |
| Term/concept entries | Four progressive layers: In a line → A little more → Go deeper → Where you'll meet this. | Section 5b: identical four layers, plus a fifth bullet, "Related ideas — a few linked concepts, and a button to see them on the map." | PDF adds an explicit fifth bullet ("Related ideas") that CLAUDE.md folds into the concept-map bullet. | **Yes — minor.** Decide whether "Related ideas" is a layer in its own right or part of the map affordance. Affects content-model schema. |
| Concept map | Content type 3. "Interactive visual graph"; chain given as model → training → parameters → weights → hallucination. | Section 5c. Same chain plus "inference." "The single feature the entire competitive field lacks." | CLAUDE.md omits "inference" from the example chain. Trivially aligned otherwise. | No — agreement. Mirror the PDF's example chain in the pack. |
| Plain-language explainers | Content type 4. "Longer question-titled articles ('What is AI, and why now?')." | Section 5d. Same example set ("What is AI, and why now?", "What are LLMs?", "What does this mean for my job?"). "Lifted and adapted straight from the guide's chapters." | Aligned. | No. |
| Myths & FAQ | Content type 5. "Short reassuring answers to questions people are embarrassed to ask." | Section 5e. Same; "directly repurposable from the guide's FAQ section." | Aligned. | No. |
| Practical guides (future) | Not listed in either CLAUDE.md version's content-types block (working-tree adds them only via the launch-phase table). | Section 5f: "a natural next step"; short how-to guides — "getting started with AI tools safely, spotting when an answer might be made up, using AI at work without oversharing." | PDF introduces a sixth content type CLAUDE.md does not surface in the content-types list. | **Yes.** Decide whether practical guides are an in-scope content type for the proposal pack (and which phase), or explicitly deferred. The PDF's framing ("a natural next step") is soft. |

## 4. Content sourcing

| topic | CLAUDE.md says | PDF says | gap / conflict | resolution required? |
|---|---|---|---|---|
| Seed source | Committed: points at `Simplifying-AI-Proposal.pdf` as "the authoritative source of product intent." Working-tree: "initial source of content … shall be taken from the `Morph-Management_2026_07_Understanding_AI.pdf`." | The guide ("Understanding AI" guide) is the source; "perhaps fifty core terms and a handful of explainers — already in the right voice." | **Conflict.** CLAUDE.md names two different PDFs as the source. The committed version treats the **proposal** PDF as authoritative for product intent (not content). The working-tree version names the **Understanding AI guide** PDF as the content seed — which matches the PDF. These are different artefacts and they are being conflated. | **Yes — material.** Disambiguate in the pack: the *guide* (`Morph-Management_2026_07_Understanding_AI.pdf`) seeds content; the *proposal* (`Simplifying-AI-Proposal.pdf`) states product intent. State explicitly which is canonical for which purpose. |
| Ongoing content | Committed: silent. Working-tree: "Additional content shall be created based on questions posed, or a regular LLM scanning of the network to identify key terminology. The system shall support a creation and review process for adding new content." | Section 6: "Grow from real questions"; "One voice, lightly editorial"; "AI tools can draft; a human keeps the voice and checks every fact"; "Show your workings" (citations, last-reviewed dates, range-of-expert-views); "Stay current on purpose." | Working-tree CLAUDE.md introduces two mechanisms the PDF does not: (a) "regular LLM scanning of the network to identify key terminology" and (b) an explicit creation-and-review *process* (and, by implication, an Admin UI to run it). PDF endorses AI-assisted drafting but is silent on LLM-driven topic discovery. | **Yes — material.** The LLM-scanning topic-discovery loop is a CLAUDE.md-only addition. The proposal pack should either adopt it (with scope and review-gate detail) or defer it. The "human in the loop" principle is shared; the discovery mechanism is not. |

## 5. Content model for term entries

| topic | CLAUDE.md says | PDF says | gap / conflict | resolution required? |
|---|---|---|---|---|
| Term-entry fields | **Committed version only:** slug, one-line answer, short paragraph (with analogy), optional deeper explanation, "where you'll meet this" note, related concept slugs (for the map), sources cited, last-reviewed date. Working-tree: removed. | PDF describes the layers but does not enumerate a schema; implies "related ideas," map link, citations, last-reviewed. | Committed CLAUDE.md is more prescriptive than the PDF (good — it is the schema). Working-tree CLAUDE.md loses it. | **Yes.** The pack should retain the committed version's field list as the canonical content model for term entries. The working-tree removal is a regression. |

## 6. Design principles

| topic | CLAUDE.md says | PDF says | gap / conflict | resolution required? |
|---|---|---|---|---|
| Principle set | Question-first; layered by default; mobile-first; neutral and cited; warm and human. | Same five, phrased as: meet people at their question; respect time and intelligence (layered); earn trust and never spend it (neutral/sourced/dated); plus separate "Look & feel" bullets covering calm, warm, mobile-first, layered, visual-where-it-helps, accessible. | Strongly aligned. PDF adds two principles CLAUDE.md does not name explicitly: **accessibility/inclusion** ("plain language is an accessibility feature") and **"visual where it helps — used to clarify, never to decorate."** | **Yes — minor.** Add accessibility/inclusion and "visuals clarify, never decorate" as named principles in the pack. They are in the PDF and implicit in CLAUDE.md but not stated. |

## 7. Look, feel and illustration

| topic | CLAUDE.md says | PDF says | gap / conflict | resolution required? |
|---|---|---|---|---|
| Tone / feel | "Warm and human. The tone is plain, never condescending." | "Feel like relief, not homework"; "calm and uncluttered"; "carry over the friendly illustrated characters from the guide — they are disarming, memorable and instantly set the site apart." | PDF is much more specific about **illustrated characters** carried over from the guide. CLAUDE.md is silent on illustration. | **Yes.** Carry the "friendly illustrated characters from the guide" requirement into the pack explicitly. This is a visual-design commitment that CLAUDE.md omits. |
| Emotional target | Not stated. | "Oh, that's all it means — I've got this." | PDF has a sharper emotional target. | Optional — borrow the phrase for the pack. |

## 8. Design language / DESIGN.md

| topic | CLAUDE.md says | PDF says | gap / conflict | resolution required? |
|---|---|---|---|---|
| Design-system artefact | Working-tree only: "employ a DESIGN.md approach to consistent UI design." Committed: silent. | No mention of a design-system artefact; design described in prose only. | CLAUDE.md-only addition. | **Yes.** Decide whether the pack commits to a `DESIGN.md` (or equivalent design-system doc) as a deliverable. If yes, say what it covers (typography, colour, components, illustration style, motion). |

## 9. Concept map (mechanism)

| topic | CLAUDE.md says | PDF says | gap / conflict | resolution required? |
|---|---|---|---|---|
| Map mechanism | "Interactive visual graph." | "Simple, uncluttered visual"; tap a node to see links. | Neither document specifies the underlying mechanism (force-directed graph? radial? static image? graph DB backing it?). Working-tree CLAUDE.md adds "support for appropriate graphDB or relevant mechanisms as appropriate" — which is the only hint either document gives. | **Yes — material.** The proposal pack needs to commit to a concept-map mechanism (and, downstream, a data model). The "graphDB" line in CLAUDE.md is too vague to act on. |

## 10. Admin UI

| topic | CLAUDE.md says | PDF says | gap / conflict | resolution required? |
|---|---|---|---|---|
| Admin / editorial back-office | Working-tree only: "An Administration UI, based on logging in as admin, will provide support for administration of the content, reading feedback provided by users, and general management and maintenance aspects." Committed: silent. | No mention of an admin UI. The PDF's content process is human-in-the-loop editorial but does not specify tooling. | CLAUDE.md-only addition; no PDF anchor. | **Yes — material.** The Admin UI is a meaningful scope addition (auth, content CRUD, feedback inbox, user management). The pack must either include it as an explicit workstream (with phase placement) or defer it. Currently it floats. |

## 11. Tech stack

| topic | CLAUDE.md says | PDF says | gap / conflict | resolution required? |
|---|---|---|---|---|
| Frontend | Working-tree: React. Committed: silent. | Silent. | CLAUDE.md-only. | **Yes.** Adopt or defer; align across the pack. |
| Backend | Working-tree: FastAPI + Python. Committed: silent. | Silent. | CLAUDE.md-only. | **Yes.** Adopt or defer. |
| Relational DB | Working-tree: PostgreSQL. Committed: silent. | Silent. | CLAUDE.md-only. | **Yes.** Adopt or defer. |
| Graph / other storage | Working-tree: "appropriate graphDB or relevant mechanisms as appropriate." Committed: silent. | Silent. | CLAUDE.md-only and deliberately non-committal. | **Yes.** Turn into a real decision (graph DB vendor/category, or "no graph DB — relational only for v1" — see concept-map mechanism above). |
| Containerisation | Working-tree: "scalable containerised environment on docker." Committed: silent. Project context (ticket brief) adds: "non-negotiable." | Silent. | CLAUDE.md-only. | **Yes.** Confirm Docker (or equivalent) as a hard constraint in the pack. |
| CI/CD | Working-tree: "full CI/CD pipeline for build and deployment, with full testing." Committed: silent. | Silent. | CLAUDE.md-only. | **Yes.** Decide the CI/CD bar for the pack (pipeline scope, test coverage expectation, deployment target). |

The PDF is entirely tech-agnostic by design. **Every line of the tech stack is a CLAUDE.md-only commitment** and each one needs an explicit decision in the pack.

## 12. Sustainability / funding

| topic | CLAUDE.md says | PDF says | gap / conflict | resolution required? |
|---|---|---|---|---|
| Funding model | Neither CLAUDE.md version addresses funding. Committed: "free public core is non-negotiable" (under "What this is not"). | Section 10: free/open core (non-negotiable); supporter donations; ethical labelled sponsorship; grants; Morph-branded paid extensions (workshops, org licences, white-label). | Per the ticket brief, sustainability/funding is **already ruled out of scope** for this proposal. The only gap that matters: the "free, open, public core" commitment appears in both — keep it; drop everything else from section 10 from the pack's scope. | **Yes — confirm scope.** State in the pack that the free/open public core is in scope as a product principle, and that donations, sponsorship, grants, and Morph-branded paid extensions are explicitly out of scope per the ticket brief. No other scope gaps found in section 10. |

## 13. Phasing / roadmap

| topic | CLAUDE.md says | PDF says | gap / conflict | resolution required? |
|---|---|---|---|---|
| Phase model | **Committed only:** four phases — Seed / Connect / Widen / Sustain — with deliverables. Working-tree: removed. | Section 11: identical four phases with "what ships" detail. PDF also notes the recommended next step (build Phase 1 small and finished). | PDF and committed CLAUDE.md are aligned. Working-tree CLAUDE.md drops the table. | **Yes.** Retain the four-phase model in the pack. Decide whether the working tree's removal was intentional (e.g. phasing moved out of CLAUDE.md into a separate roadmap doc). If unintentional, restore. |
| Phase 1 scope | Committed: ~50 term entries + 4–5 explainers, layered format; "a small, genuinely finished site — not a big plan." | Section 11 + "Recommended next step": same; "roughly fifty entries and a handful of explainers." | Aligned. | No. |
| Where the concept map ships | Committed: Phase 2 (Connect). Working-tree: silent. | Phase 2 (Connect). | Aligned (committed). | No. |
| Where practical guides ship | Committed: Phase 3 (Widen). Working-tree: silent. | Phase 3 (Widen). | Aligned (committed). | No. |

## 14. Document hygiene (meta)

| topic | CLAUDE.md says | PDF says | gap / conflict | resolution required? |
|---|---|---|---|---|
| Version split inside CLAUDE.md | Committed and working-tree versions disagree on what CLAUDE.md *is*: the committed version is a PDF-derived product brief; the working-tree version is a build-mode tech spec that drops the product brief parts. | n/a | Two CLAUDE.md artefacts with different scopes is itself a problem for a proposal pack that treats CLAUDE.md as an input. | **Yes — material.** Decide the role of CLAUDE.md for the pack: is it (a) the product brief (committed shape) or (b) the build-mode tech spec (working-tree shape), or (c) both, in clearly-separated sections? Until this is settled, "what CLAUDE.md says" is ambiguous for every topic above. |
| PDF naming | Committed points at `Simplifying-AI-Proposal.pdf`. Working-tree points at `Morph-Management_2026_07_Understanding_AI.pdf` for content. | The guide is referenced in prose; the proposal is the document itself. | See topic 4 — two different PDFs being conflated. | **Yes.** Already covered under topic 4. |

---

## Resolutions required

This is the list the proposal pack must make an explicit choice on. Every "Yes" in the tables above is rolled up here, deduplicated, with a recommended owner direction in brackets.

**Material (blocks the pack).**

1. **Settle the CLAUDE.md role.** Is CLAUDE.md the product brief, the build-mode tech spec, or both? The committed and working-tree versions disagree, and until this is settled, every "CLAUDE.md says" entry above is ambiguous. *[Owner: Padraig — pick one shape or split the file.]*
2. **Disambiguate the two source PDFs.** State explicitly: the **Understanding AI guide** (`Morph-Management_2026_07_Understanding_AI.pdf`) seeds content; the **Simplifying AI proposal** (`Simplifying-AI-Proposal.pdf`) states product intent. Stop using "the PDF" as if there is one.
3. **Decide the concept-map mechanism and its data backing.** "Interactive visual graph" + "appropriate graphDB" is too vague to cost or build. Commit to a map type and a storage approach (graph DB category, or relational-only for v1 with a path to graph later).
4. **Scope the Admin UI.** Auth, content CRUD, feedback inbox, user/maintenance management — these are CLAUDE.md-only and currently float without a phase. Place it in a phase or defer it explicitly.
5. **Scope the LLM topic-discovery loop.** "Regular LLM scanning of the network to identify key terminology" is a CLAUDE.md-only addition with no review-gate detail. Adopt (with a human-in-the-loop review step) or defer.
6. **Confirm tech-stack commitments.** Each line is CLAUDE.md-only: React, FastAPI + Python, PostgreSQL, Docker (non-negotiable per the brief), full CI/CD with testing. Confirm each as a hard constraint or open it up.

**Minor (the pack should pick and apply consistently).**

7. **Audience list.** Use the PDF's full audience enumeration (teachers, managers, nurses, parents, small-business owners, retirees, public servants, students) and a single time-to-answer target (20s vs 30s).
8. **State all four differentiators** (question-first, layered, connections-visible, neutral+human) — do not rely on the concept map alone.
9. **"Related ideas" layer.** Decide whether it is a fifth layer of term entries or part of the map affordance; this affects the content schema.
10. **Practical guides.** Decide whether they are an in-scope content type for the pack and in which phase (PDF: Phase 3 / Widen).
11. **Ask-box semantics.** Clarify what "flexible and not static or restrictive" means in practice (synonyms, near-miss matching, query rewriting).
12. **Add two missing principles** to the pack's principles section: accessibility/inclusion ("plain language is an accessibility feature"), and "visuals clarify, never decorate."
13. **Illustrated characters.** Carry the "friendly illustrated characters from the guide" requirement into the pack as a visual-design commitment (CLAUDE.md is silent; PDF is explicit).
14. **`DESIGN.md`.** Decide whether the pack commits to a design-system doc as a deliverable and what it covers.
15. **Restore (or formally relocate) the launch-phase table and the term-entry content model** that the working-tree CLAUDE.md dropped. Both are useful; the content-model field list is the canonical schema for term entries.

**Scope confirmation (no action, just record).**

16. **Funding/sustainability.** Confirm in the pack that the free/open public core is an in-scope product principle, and that donations, sponsorship, grants, and Morph-branded paid extensions (PDF section 10) are explicitly out of scope per the ticket brief. No other scope gaps found in section 10.

---

## artefact references

- `CLAUDE.md` (committed, `cfb7860`) — PDF-aligned product brief; source of the launch-phase table and term-entry content model.
- `CLAUDE.md` (working tree, uncommitted) — adds Directory, Content, Admin UI, Architecture & Technology; drops phases, content model, "What this is not."
- `Simplifying-AI-Proposal.pdf` — 9-page service proposal, Morph Management AB, July 2026. Authoritative for product intent and tone; tech-agnostic.
- `Morph-Management_2026_07_Understanding_AI.pdf` — the Understanding AI guide. Authoritative content seed; not audited here.
