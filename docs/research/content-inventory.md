# Content Inventory: Understanding AI Guide

**Source:** `docs/Morph-Management_2026_07_Understanding_AI.pdf`
**Pages:** 35 (1 cover, 1 table of contents, 14 content sections, 1 references list)
**Published:** July 2026, Morph Management AB
**Ticket:** wayfinder research #2
**Author:** research subagent
**Date:** 2026-08-05

---

## 1. Methodology

The PDF was parsed with `pypdf` 6.8.0. Full text extraction (71,499 characters) was used to enumerate every defined term, every FAQ entry, every chapter heading, and every reference. Image extraction used `pypdf`'s `page.images` property; image dimensions and format were confirmed with Pillow.

Every inventory item below carries the page number(s) where it appears in the PDF, so a reviewer with the PDF can verify each entry in seconds. Word counts on definitions are approximate (counted from the extracted text, excluding the term name itself) and given as a rough proxy for "how much source material already exists" — they are not a quality judgement.

A note on illustrations: image-analysis tooling was unavailable during this pass, so illustrations are characterised by **structural properties only** (count, dimensions, placement, file format). A follow-up ticket should have a designer visually review the actual artwork so the project's "warm and human / illustrated" design principle can be carried forward with confidence. The structural inventory here is enough to scope Phase 1.

---

## 2. Term Inventory (Section 2, "Terminology")

The guide has a dedicated Terminology section (pages 4–7) containing **18 alphabetically-flowing definitions**. Each definition is a short paragraph in plain prose. There is no separate glossary at the end of the document — this section *is* the glossary.

| # | Term | Page | Approx. length | One-line summary (from the guide) |
|---|------|------|-----------------|-----------------------------------|
| 1 | **Model** | 4 | ~110 words | A learned numeric "recipe" that turns an input into an output; not a database of facts. |
| 2 | **Training a model** | 4 | ~180 words | The expensive, one-off process of creating a model by showing it trillions of examples. |
| 3 | **LLM (Large Language Model)** | 4 | ~40 words | The specific type of model behind the current AI boom, specialised in language. |
| 4 | **Prompt** | 4 | ~35 words | The input you give the model; how you phrase it changes the response. |
| 5 | **Parameters** | 4–5 | ~75 words | The numerical "dials" inside a model; more parameters generally means more capable. |
| 6 | **Tokens** | 5 | ~55 words | The word-fragments a model actually reads/writes; drives pricing and length limits. |
| 7 | **Context window** | 5 | ~85 words | How much text a model can hold in mind at once; has grown from thousands to over a million. |
| 8 | **Fine-tuning** | 5 | ~55 words | A cheaper follow-up training step to specialise a general model. |
| 9 | **Inference** | 5 | ~55 words | The everyday act of using a trained model; the cheap, fast counterpart to training. |
| 10 | **Hallucination** | 5 | ~55 words | When a model states something incorrect with the same fluent confidence as something true. |
| 11 | **Agent / agentic AI** | 6 | ~55 words | An AI system that takes a goal and carries out multiple steps with limited supervision. |
| 12 | **Open-weight vs. proprietary (closed) models** | 6 | ~60 words | Whether a model's parameters are published (Llama, Mistral) or kept private (GPT, Claude, Gemini). |
| 13 | **Multimodal** | 6 | ~35 words | A model that handles more than one content type (text, images, audio). |
| 14 | **GPU (Graphics Processing Unit)** | 6 | ~65 words | The specialised chip that AI training/inference depends on; why NVIDIA is central. |
| 15 | **Compute** | 6 | ~55 words | Shorthand for the chips, data centres, and electricity behind AI. |
| 16 | **Model weights** | 6 | ~60 words | The finished set of learned parameters; the file that *is* the trained model. |
| 17 | **Local AI** | 7 | ~95 words | Running a model on hardware you control; ranges from a PC to an in-house server. |
| 18 | **Edge AI** | 7 | ~140 words | A constrained case of local AI on a small end-user device (phone, watch, sensor). |

**Total terminology word count:** ~1,250 words across 18 terms. Average ~70 words per term.

### Additional terms defined inline (outside the Terminology section)

These terms get a substantive inline definition but live inside chapter prose rather than the glossary. Worth treating as first-class term entries in the new site.

| Term | Page | Context |
|---|---|---|
| **Artificial Intelligence (AI)** | 8 | "A general label for software that performs tasks which normally need human intelligence…" (~70 words) |
| **Transformer** | 8 | Mentioned as the "breakthrough method"; not fully defined — a clear gap to fill. |
| **ChatGPT** | 8, 10 | Named as the product moment (Nov 2022 launch) and as OpenAI's consumer product. |
| **AGI (Artificial General Intelligence)** | 20–21 | "A system with human-level (or beyond) ability across essentially all cognitive tasks…" (~55 words) |
| **Constitutional AI** | 10 | Mentioned as Anthropic's methodology; not defined — gap. |
| **Prompt injection** | 28 | "Hidden instructions planted inside a document… quietly hijack what the AI does next." (~60 words) |
| **Shadow AI** | 28 | "Staff quietly using their own AI tools with company data because no approved option exists." |
| **Zero Data Retention** | 27, 29 | Enterprise setting that contractually excludes data retention; defined by usage. |
| **AI sovereignty** | 22 | "The ability of a country… to develop, access, and govern AI on its own terms." (~50 words) |
| **Export controls** | 22–23 | Described by behaviour and example (US/China, Anthropic Fable/Mythos). |
| **N-2 problem** | 23 | Academic framing: only two states currently capable of full-stack AI sovereignty. |
| **Foundation model** | 10 | Mentioned as a layer ("foundation models (the LLMs themselves)"); not fully defined. |
| **Technology assisted review** | 16 | Mentioned as the legal-doc-review tool category. |

### Named products and companies (potential tag-only entries, not full definitions)

OpenAI / ChatGPT / GPT, Anthropic / Claude, Google DeepMind / Gemini, Meta AI / Llama, xAI / Grok, Mistral AI, DeepSeek, Zhipu AI / GLM, NVIDIA, Microsoft 365 Copilot, AWS Bedrock, Apple Foundation Models, Qualcomm Hexagon, Cursor, Suno, Acrisure, HSBC, Standard Chartered. (Pages 5, 6, 10–11, 13, 16, 22, 27.)

---

## 3. FAQ / Myth Topics (Section 13, pages 30–31)

Eight question-titled entries. Each is a short, reassuring answer (typically 80–150 words). These map almost 1:1 onto the project's "Myths & FAQ" content type.

| # | Question (verbatim) | Page |
|---|----------------------|------|
| 1 | Is AI actually "intelligent," or is it just very advanced autocomplete? | 30 |
| 2 | Will AI take my job next year? | 30 |
| 3 | Does AI actually "understand" what I'm asking, or is it faking it? | 30 |
| 4 | Can I trust what AI tells me? | 30–31 |
| 5 | Is AI recording or "spying on" me when I use it? | 31 |
| 6 | Will AI become conscious, or "wake up"? | 31 |
| 7 | Is AI going to replace human creativity? | 31 |
| 8 | Should I be scared of AI? | 31 |

**Total FAQ word count:** ~900 words. Eight entries is a thin but solid seed; the site should plan to grow this category aggressively.

---

## 4. Chapter Inventory

The guide has 14 numbered sections. Each chapter below is summarised in one line. Chapters 7–8 and 10–12 are markedly longer than the others; chapters 1–6 are short explainers.

| # | Chapter title | Pages | One-line summary |
|---|---------------|-------|------------------|
| 1 | Introduction | 3 | Why AI deserves attention now, with seven plain-language bullet points. |
| 2 | Terminology | 4–7 | The 18-term glossary (see §2 above). |
| 3 | What is AI? Why has it become important? | 8 | Defines AI; explains why three things lined up in 2022–2023 (transformer, compute/data, ChatGPT moment). |
| 4 | What are LLMs and how do they fit in? | 9 | How next-word prediction at scale produces reasoning-like behaviour; how LLMs relate to wider AI. |
| 5 | The Big Players: OpenAI, Anthropic, and others | 10–11 | Eight named companies/labs plus the cloud providers; why the field consolidates. |
| 6 | Where is AI today, and going tomorrow? | 12–14 | What users can already do; a worked birthday-dinner example; 6–12-month predictions including on-device AI. |
| 7 | Impact on working life | 14–15 | Broad impact categories: knowledge, manual, service, organisations, management. |
| 8 | What does this mean for typical jobs? | 15–18 | Sector-by-sector deep dive: insurance, banking, legal, admin, software, healthcare, hospitality, trades. |
| 9 | How can I be better prepared? | 19 | Eight practical suggestions for individuals; "editor not producer" framing. |
| 10 | The future of AI, and the existential risk debate | 20–22 | Where AI is heading; what AGI means; the four families of existential-risk concern; why it's contested. |
| 11 | AI Sovereignty: the risk of a two-tier world | 22–25 | Why sovereignty is urgent in 2026; the Anthropic Fable/Mythos episode; regional strategies (EU, Japan, India, UAE, Canada). |
| 12 | Security Concerns | 26–29 | Five sub-risks: data handling, training/leakage, IP both ways, agent/prompt-injection, regulation/defences. |
| 13 | FAQ: common questions and myths | 30–31 | The eight FAQ entries (see §3). |
| 14 | References | 32–35 | 38 numbered external sources with URLs. |

**Chapter-to-explainer mapping:** the project's "Plain-language explainers" content type (longer question-titled articles) maps cleanly onto chapters 3, 4, 5, 6, 7, 8, 9, 10, 11, 12. That is **ten explainer-seed chapters**, each already structured around a question the target reader would ask.

---

## 5. Illustrations

**Total embedded images:** 64.
**Recurring logo/masthead:** one 16,459-byte PNG repeated on all 35 pages (probably the Morph Management wordmark/footer).
**Unique content illustrations:** 29.

The 29 content illustrations split cleanly into two distinct groups.

### Group A — Terminology icons (18 small PNGs, pages 4–7)
- Dimensions: 159–232 px square.
- Format: PNG.
- Placement: one per defined term, in the margin beside the term paragraph.
- Inferred role: a small conceptual icon for each term (Model, Training, LLM, Prompt, Parameters, Tokens, Context window, Fine-tuning, Inference, Hallucination, Agent, Open-weight, Multimodal, GPU, Compute, Weights, Local AI, Edge AI). The 18-icon count matches the 18-term glossary exactly, which strongly supports this mapping.
- Style notes: cannot be confirmed visually (image-analysis tooling was unavailable for this pass). A designer should review these directly; if they share a consistent palette and medium they are likely the single strongest existing reference for the project's "warm and human / illustrated" design principle.

### Group B — Chapter-header illustrations (11 large JPGs, pages 8–30)
- Dimensions: ~1,379 × 860–920 px (landscape, widescreen aspect).
- Format: JPEG, file sizes 500–670 KB (suggesting photo or richly-rendered illustration, not flat vector).
- Placement: one per chapter, on the chapter's first page.
- Page mapping: 8 (What is AI), 9 (LLMs), 10 (Big Players), 12 (Where is AI today), 14 (Impact on working life), 15 (Typical jobs), 19 (How to prepare), 20 (Future / existential risk), 22 (Sovereignty), 26 (Security), 30 (FAQ).
- Inferred role: full-width chapter opener artwork.
- Style notes: same caveat as Group A. The widescreen landscape format and large file sizes suggest these are richer than icons — likely full illustrations or editorial photographs. Worth a dedicated design review before Phase 1 UI work locks in a visual direction.

### What the guide does NOT contain
- No diagrams (no flowcharts, no system architecture, no concept map, no charts/graphs).
- No tables.
- No screenshots of AI products.
- No sidebars or pull-quotes (the prose is dense but unbroken).
- No glossary at the end (Section 2 *is* the glossary).

This is a significant finding for the project's **concept-map differentiator**: the source guide offers zero prior art for graph-style visuals. The concept map will need to be designed from scratch.

---

## 6. References (Section 14, pages 32–35)

**38 numbered references**, each with a human-readable source name, title, and URL. Topics span: AI company rankings (1–8), Stanford AI Index (9), legal AI jobs (10, 11, 14, 17, 19), banking (12, 16, 18), insurance (13, 15), healthcare (20, 21, 25, 27), hospitality (23, 26, 28), general workforce (22, 24), sovereignty / compute (29–38). These are a ready-made, already-vetted citation pool for the site's "cited and dated" design principle. Several references will age quickly (2026-specific industry reports); a refresh cadence should be defined.

---

## 7. Layered-Fit Assessment

The project's four-layer answer model is: *In a line* (one sentence) → *A little more* (short paragraph with analogy) → *Go deeper* (optional fuller explanation) → *Where you'll meet this* (real-world context). How well does the existing guide content fit?

### Terms that map cleanly (low-effort seed)

These terms already have a one-sentence definition *plus* a paragraph *plus* an analogy embedded in the existing prose. Reshaping is mostly editorial.

- **Model** (p4) — "think of a model as a very large, very elaborate 'recipe'…"; analogy already present. Maps cleanly to all four layers.
- **Training a model** (p4) — "imagine showing someone millions of examples…"; clear analogy. The "expensive, one-off" framing gives *Where you'll meet this* for free.
- **Parameters** (p4–5) — "thousands of tiny sliders…"; clear analogy.
- **Context window** (p5) — "how much text a model can 'hold in mind'…"; the million-token growth is a natural *Go deeper*.
- **Fine-tuning** (p5) — clean one-liner available ("a lighter, cheaper follow-up training step").
- **Inference** (p5) — clean contrast against Training.
- **Hallucination** (p5) — already defined by behaviour and cause; *Where you'll meet this* is implied ("confident tone is never, by itself, a guarantee of accuracy").
- **Tokens** (p5) — practical pricing/length-limit framing makes *Where you'll meet this* trivial.
- **Open-weight vs. proprietary** (p6) — clean one-liner plus examples (Llama/Mistral vs. GPT/Claude/Gemini).
- **Local AI** and **Edge AI** (p7) — defined with explicit contrast, which is exactly what *A little more* wants.
- **AGI** (p20–21) — defined in one line; contested-status naturally supplies *Go deeper*.
- **AI sovereignty** (p22) — one-line definition present; the Fable/Mythos anecdote is a perfect *Where you'll meet this*.

That is **~13 terms** that seed with minimal reshaping.

### Terms that need reshaping (medium effort)

- **LLM** (p4) — current definition is only ~40 words and points to Section 2 (a self-reference the site must avoid). Needs a real one-liner plus an analogy.
- **Prompt** (p4) — short and slightly circular ("the input you give the model"). Needs *Where you'll meet this* (every ChatGPT text box).
- **GPU** (p6) — current definition leans on NVIDIA; needs *In a line* that doesn't mention a company.
- **Compute** (p6) — currently defined almost entirely by what it is *not* ("not the software or ideas"). Needs positive framing.
- **Model weights** (p6) — heavily overlaps with Parameters; the site must decide whether to merge them or keep both as separate entries with cross-links. Recommend merge.
- **Multimodal** (p6) — too thin (one sentence); needs an analogy and a real-world example.
- **Agent / agentic AI** (p6) — definition is fine but the term has a heavy *buzzword* flavour; *Where you'll meet this* should call out that the industry overuses the word.

### Terms that need substantial work (higher effort)

- **Transformer** (p8) — named only as "a breakthrough method"; the guide never defines it. The site must write this from scratch.
- **Constitutional AI** (p10) — named only; undefined.
- **Foundation model** (p10) — named only; undefined.
- **Technology assisted review** (p16) — named only; undefined.
- **Prompt injection** (p28) — strong inline definition exists (~60 words) but lives buried inside a security chapter; needs to be promoted to a first-class term entry with a worked example.

### Layered model: terms where *Where you'll meet this* is already strong

The guide repeatedly ties terms to real products (ChatGPT, Copilot, phone features like translation/photo search/scam-call flagging). *Where you'll meet this* is the easiest layer to populate from this source — there is no shortage of grounded examples.

---

## 8. Recommended Phase 1 Seed Set

Based purely on what the guide already provides, the smallest credible Phase 1 launch content set is:

1. **18 glossary terms** (Section 2 verbatim, reshaped into four layers). ~13 are clean; ~5 need light rewriting.
2. **4–6 additional first-class term entries** promoted from inline definitions: AI, AGI, Prompt injection, Transformer (write from scratch), Constitutional AI (write from scratch), Foundation model (write from scratch).
3. **8 FAQ / myth entries** (Section 13 verbatim — already question-titled and reassuring in tone).
4. **5–6 plain-language explainer articles** seeded from chapters: "What is AI, and why now?" (ch3), "What are LLMs?" (ch4), "Who are the big players?" (ch5), "Where is AI today?" (ch6), "What does AI mean for my job?" (ch7+8 condensed), "Is AI safe to use?" (ch12 condensed).
5. **Concept map** built from the 18 glossary terms plus the 4–6 promoted terms, with edges drawn from the cross-references the guide already makes (model → training → parameters → weights → hallucination; LLM → multimodal; agent → prompt injection; compute → GPU → sovereignty).
6. **Citation pool**: the 38 references in Section 14 as the initial source set, with a "last reviewed" date of July 2026 inherited from the guide.

This seed set is achievable without writing substantial new content — the work is mostly reshaping, layering, and cross-linking existing material. Substantial *new* writing is only needed for the ~5 undefined-but-named terms (Transformer, Constitutional AI, Foundation model, Technology assisted review, and a fuller LLM definition).

---

## 9. Observations and Flags

- **Length is richer than expected.** At 35 pages and ~14,000 words of body text, the guide is closer to a short book than a leaflet. There is comfortably enough material to seed a Phase 1 site without writing new content for most sections.
- **Tone already matches the project brief.** The prose is plain, warm, and non-condescending; it explicitly addresses the "non-technical reader" and uses analogy generously. This is a major asset — the site can adopt the guide's voice almost verbatim.
- **Layered structure is implicit in the source.** The guide's author naturally writes "one-line summary, then analogy, then fuller explanation" within each term paragraph. Splitting this into the four UI layers is mostly an editing job, not a writing job.
- **The concept map is the biggest gap.** The guide has no prior art for visual relationships between concepts; the project's headline differentiator will need to be designed from a blank slate.
- **Citations are already in place** but several are 2026-industry-specific and will date fast. Define a refresh cadence up front.
- **Illustration style is the second-biggest gap.** Structural inventory is solid, but no visual style review was possible in this pass. Recommend a follow-up ticket before any UI visual direction is locked.
- **The guide is openly bylined** to Morph Management AB and dated July 2026. The "last reviewed" date required by the project's design principles can start from this.
