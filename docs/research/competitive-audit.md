# Competitive Audit: AI Glossaries and References

**Ticket:** [#8 — R7 Survey existing AI glossaries and competitors, deeply](https://github.com/morph-man/understanding-ai/issues/8)
**Branch:** `research/competitive-audit`
**Compiled:** 2026-08-05
**Feeds:** PRODUCT.md (the proposal-pack product doc)

## Purpose and method

The proposal's section 3 sketches a three-group competitive landscape — SEO glossaries, interactive explainers, institutional glossaries — and claims the open ground is "question-first + layered answers + visual concept map + warm tone + genuine neutrality, aimed at the everyday reader." This audit verifies that claim against the live 2026 field.

Method: I attempted direct fetches of every named competitor plus an open-ended sweep of what actually ranks on the query "AI glossary 2026" today. Every site below was visited and its content model, structure, tone, dating, and monetisation captured from primary inspection (curl + HTML parsing), not from memory or the proposal's summary. Where a site blocked automated fetch (Cloudflare), I noted that and relied on what could be observed.

**A note on the proposal's source list.** Three of the seven named competitors are inaccurate. "TechEcom" does not resolve as a domain (no DNS); the closest match is a generic product-comparison site of no relevance. "Umbrex" is a marketplace for independent management consultants founded by McKinsey alums — it publishes no AI glossary and has zero AI-terminology content on its homepage. "TechCrunch" did publish a glossary, but it is a single article (URL below), not the A-to-Z reference the proposal implies. These errors do not weaken the proposal's thesis — the field really is crowded and shallow — but the source list itself should not be carried forward into PRODUCT.md as-is.

## What the 2026 field actually looks like

The space has crystallised into six clusters, not three. The SEO-glossary group has grown and specialised; the visual-explainer group has fragmented into "model internals" and "concept-map generator" subtypes; and a new cluster of "everyday beginner" sites has appeared that did not exist when the proposal was drafted.

### Cluster A — Consultancy / publisher SEO glossaries (the crowd)

**Members audited:** Clearlead.ai (285 terms), TechCrunch (single article, ~70 terms), CNET (56 terms), Domo (40+ terms), Zendesk (60+ terms), TeamAI (30 terms), Flowful (15 terms), ILI Digital (40+ terms), DigitalApplied (60 terms, engineering-focused), DizitalAdda, TechJackSolutions, PromptsLove, and dozens of Medium posts.

**Common pattern:** A long, single-page alphabetical or numbered list of definitions, written for "business owners, marketers, and executives." Strong SEO performance (Clearlead ranks #1 for "AI glossary 2026"). Almost all are lead-magnets for the publisher's real business: consulting, SaaS, courses, or affiliate revenue. A-Z navigation assumes you already know the term you need. No question-first entry point anywhere in this cluster. No layered depth. No concept map. Mobile-responsive but text-heavy. Dating is patchy — about half show a "published" or "last updated" year, almost none show a per-entry review cadence.

**The best of the cluster — TechCrunch's glossary** (`techcrunch.com/2026/07/03/artificial-intelligence-definition-glossary-hallucinations-guide-to-common-ai-terms/`) — is genuinely good. Authors Kyle Wiggers and Lucas Ropek, dated 3 July 2026, with a refresh commitment ("a living document, much like the AI systems it describes"). It does what good journalism does: for AGI it gives three competing expert definitions (Sam Altman, OpenAI charter, DeepMind) and admits "Confused? So are experts at the forefront of AI research." That intellectual honesty is rare in the cluster. But it is still a single A-Z page, written for "product meetings, pitches, or panels" — i.e. the target reader is a professional in or adjacent to tech, not a teacher or parent.

**DigitalApplied** is the most rigorous of the SEO-style entries: 60 agent-AI terms, each anchored to a primary source (MCP spec, arXiv paper, vendor doc), with a disambiguation table for confusable pairs ("subagent vs agent," "tool vs function calling") and a stated reference half-life of Q3 2026. Its pitch is explicit: "so engineering teams stop talking past each other on PR reviews and architecture docs." Excellent for its actual audience (engineers), irrelevant to ours.

**Clearlead.ai** is the platonic ideal of the consultancy glossary: 285 terms, "updated 2026," A-Z index, "Clearlead AI Consulting" — exactly the consultancy lead-magnet the proposal describes. Definitions are accurate but flat single-paragraph entries with no layering, no analogy, no map, no "where you'll meet this."

**Where they fall down for our reader:** A-Z assumes the reader already knows the term. Single-paragraph definitions are too shallow for "go deeper" but too jargon-dense for a true first-timer. No question-handling. No concept map. No warm tone. Commercial intent is visible (consulting CTAs, affiliate links, newsletter pop-ups).

### Cluster B — Institutional / authoritative glossaries

**Members audited:** Stanford HAI "AI Definitions" (`hai.stanford.edu/ai-definitions`, ~90 entries), Google Machine Learning Glossary (`developers.google.com/machine-learning/glossary`, 765 entries), Wikipedia "Glossary of artificial intelligence" (last edited 14 June 2026), NIST AI Risk Management Framework, OECD AI Policy Observatory, Microsoft AI 101 (a marketing hub, not a glossary).

**Stanford HAI** is the standout in this cluster and is the proposal's most credible competitor for the "trusted" axis. The URL is question-shaped — every entry is titled "What is X?" or "What are Y?" (e.g. `hai.stanford.edu/ai-definitions/what-are-hallucinations`). That is a real design choice in our direction. But the entries themselves are flat: a single ~50-word academic-register paragraph, no layering, no "go deeper," no analogy, no "where you'll meet this," no examples. Each entry ends with "Explore Similar Terms" (a flat list of three links) and a "See Full List of Terms" button — but no concept map, no visual relationship graph. The tone is clinical and expert-facing ("refers to instances where an artificial intelligence system generates information or responses that are incorrect, misleading, or entirely fabricated"). For a nervous first-timer it reads like a textbook footnote. No visible per-entry review date on the entry I audited; the parent glossary page carries no last-updated stamp.

**Google ML Glossary** is the largest reference in the field (765 entries). Each entry is a tight one-to-three-sentence definition with internal cross-links and occasional #GoogleCloud / #responsible tags. Aimed at ML practitioners. Like HAI, no layering, no analogy, no concept map, no consumer tone. Excellent for what it is; unusable for a teacher who just heard "agentic" at dinner.

**Wikipedia's AI glossary** is actively maintained (last edited June 2026), comprehensive, free, neutral, and ad-free. But it is Wikipedia-shaped: dense, link-heavy, formal register, no visual design, no warmth, no layered depth control.

**Where they fall down for our reader:** Trusted and accurate but written in institutional register. Question-shaped URLs (HAI) are the right instinct, but the entries themselves are still single-paragraph and clinical. None offer layering, none offer a concept map, none carry a warm or illustrated tone. Wikipedia is the strongest free, neutral competitor but its register is wrong and its UX is link-dense text.

### Cluster C — Interactive / visual explainers (single-topic, deep)

**Members audited:** Transformer Explainer (Georgia Tech, `poloclub.github.io/transformer-explainer/`), plus the broader ecosystem of "AI concept map generators" that surfaced in 2026.

**Transformer Explainer** remains the canonical reference in this cluster: built by Alexander Karpekov, Alec Helbling, Jay Wang, Seongmin Lee, Benjamin Hoover, and Polo Chau at Georgia Tech. It runs a live GPT-2 (small, 124M parameters) model in the browser with interactive sliders for temperature, top-k, top-p, and shows the attention mechanism visualised in real time. Single topic (the Transformer architecture), explained brilliantly, for people who already care about model internals. It is not a reference for "what does agentic mean." It does not generalise.

**The "AI concept map generator" sub-cluster** — conceptmap.ai, mapify.so, algoreducation.com, mymap.ai, mindmapai.app, whimsical.com/ai/ai-mind-maps, heuristi.ca, edrawmax, and ~15 others — is new since the proposal was written. These are generic productivity tools: paste any topic or upload a PDF, get an AI-generated concept map. None of them is a curated, human-reviewed concept map of AI terminology. They confirm that the *format* (visual concept map) is now familiar to users — but no one is applying it to AI terminology with editorial rigour. This is white space, not competition.

**Where they fall down for our reader:** Single-topic, not a broad reference. Aimed at the technically curious, not the everyday bystander. The concept-map generator tools are format-only, with no curated content.

### Cluster D — "Plain-English for beginners" sites (new since the proposal)

**Members audited:** AIExplained.app ("AI explained like a patient person is sitting next to you"), JustELI5.com (a generic AI-explanation generator, not a glossary), Enterprisers Project "AI in plain English" (2019, stale), WordsAndWeights.ai, and a long tail of Medium posts.

**AIExplained.app** is the closest spiritual cousin to what the proposal describes. Tagline: "AI explained like a patient person is sitting next to you. Learn what AI is, what it can help with, and what to double-check. No buzzwords. No pressure." Sections: Start Here, Guides, Glossary, Safety. Explicit "No sign-up. No tracking. Educational only." This is the only site in the audit that matches the proposal's tone and posture. But it is small, early-stage, and its glossary is thin compared to Clearlead or Google MLU. It does not appear to have a concept map, a question-first ask box, or layered depth — it is closer to a personal blog with the right instincts than a finished product.

**JustELI5.com** is a prompt-driven AI generation tool: type any topic, pick an age level (5 / 10 / 15) and a tone (playful / story / serious / rhyming), get a generated explanation. It is not a curated glossary — it is a wrapper around an LLM. It confirms user appetite for the "explain simply" experience but does not itself compete on curation, neutrality, or trust.

**Where they fall down:** Small. Thin content. Not yet a destination. None combine the question-first entry point with a curated concept map and layered depth.

### Cluster E — Parent / kid AI explainers (a parallel niche)

**Members audited:** Raising Humans 2.0 ("AI Glossary for Parents: 18 Terms Explained in Plain English, January 2026"), LittleLit.ai, SafeAIKids.com, JetLearn, KidsAIExplained, draw-to-life, gohenry, plus UNICEF Parenting and Teachers College Digital Futures Institute perspectives pieces.

This is a busy niche but it is framed for *children* ("how to explain AI to a child," "AI for kids"), not for capable adults. Raising Humans 2.0 is the strongest: 18 terms, plain-English, "Last updated: January 2026," but every entry is pitched as "terms your kids are probably already using." The audience is a parent explaining AI to a child, not an adult who wants to understand it for themselves. Newsletter-gated.

**Where they fall down for our reader:** The audience is wrong. The proposal's reader is not "a parent of a child" — it is *the adult themselves*, the one who heard "agentic" at dinner and wants the answer. This cluster confirms demand but does not occupy the proposal's position.

### Cluster F — Vendor marketing glossaries

**Members audited (lightly):** Microsoft AI 101, IBM Think "topics/artificial-intelligence," OpenAI (returned 403 — they publish a glossary but block automated access).

These are not references — they are marketing surfaces that happen to define terms. Microsoft AI 101 is a navigation hub for Copilot, Azure AI, and industry solutions. IBM Think is a content-marketing vertical. Neither is a destination a neutral reader would choose. Listed only for completeness; they are not competitors on trust.

## Comparison table

| Dimension | Clearlead (SEO) | TechCrunch (SEO, best-in-class) | Stanford HAI (institutional) | Google MLU (institutional) | Transformer Explainer (interactive) | AIExplained.app (beginner) | Raising Humans 2.0 (parents) | **simplifying-ai.tech (proposed)** |
|---|---|---|---|---|---|---|---|---|
| Entry count | 285 | ~70 | ~90 | 765 | 1 (deep) | thin | 18 | 50 at launch, growing |
| Entry shape | A-Z, flat paragraph | A-Z, ~100–200 words, cited | Question URL, ~50-word paragraph | A-Z, 1–3 sentences, cross-linked | Interactive demo + prose | Guides + small glossary | Numbered, plain-English | Question-first, **4 layers** (line → paragraph → deeper → where-you'll-meet) |
| Question-first ask box | No | No | Question-shaped URLs only | No | No | No | No | **Yes — primary entry point** |
| Visual concept map of AI terms | No | No | No (flat "similar terms" list only) | No | No (single-topic demo) | No | No | **Yes — core feature** |
| Layered depth (reader controls) | No | No | No | No | No | No | No | **Yes — default pattern** |
| Mobile-first responsive | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes (required) |
| Warm, illustrated, human tone | No | No | No | No | No | **Yes** | Partial | **Yes — from the guide** |
| Neutral / nothing being sold | No (consultancy CTA) | Mostly (newsletter + events) | **Yes** | **Yes** | **Yes** | Mostly | Newsletter-gated | **Yes — non-negotiable** |
| Per-entry "last reviewed" date visible | No | Article-level only | No | No | No | No | No (page-level only) | **Yes — required** |
| Citations to primary sources | No | **Yes** (links to charters, papers) | Implicit | Implicit | **Yes** (paper, model) | No | No | **Yes — required** |
| Kept visibly current | "updated 2026" | "living document," dated Jul 2026 | No visible cadence | No visible cadence | Static since publish | Unknown | "Jan 2026" | Built-in review cycle + "what changed" |
| "Where you'll meet this in real life" | No | Partial | No | No | No | Partial | Partial (parent context) | **Yes — explicit layer** |

## What the field gets right (and where the bar is already high)

Before claiming white space, it is worth being honest about what the field already does well.

1. **Stanford HAI's question-shaped URLs are the right instinct.** Every entry at `hai.stanford.edu/ai-definitions/what-are-hallucinations` is already a question. The proposal's "question-first" idea is not unique in 2026 — but HAI applies it only to URL shape, not to the entry experience (no ask box, no plain-language question handling, no layering).
2. **TechCrunch's multiple-perspective definitions are the right instinct for trust.** For AGI it cites Altman, OpenAI's charter, and DeepMind side-by-side and admits experts disagree. That is a higher trust bar than most SEO glossaries clear, and it matches the proposal's "where experts disagree, the site says so explicitly."
3. **DigitalApplied's primary-source anchoring is the right instinct for citations.** Every entry links to the spec, paper, or vendor doc that defines the term, with a stated reference half-life. The proposal's "cite sources, stamp each entry with a last-reviewed date" should be implemented with at least this rigour.
4. **Google MLU's sheer breadth (765 terms) and cross-linking is the right instinct for connectedness** — but executed as flat text, not a visual map.
5. **AIExplained.app's tone ("a patient person is sitting next to you, no buzzwords, no pressure") is the right instinct for warmth** — confirming the proposal's posture lands with real users.
6. **The "AI concept map generator" boom confirms the format is now familiar.** Users have seen concept maps; no one needs to invent the mental model. But every existing tool is generic and AI-generated, not curated and editorial.

## Where the open ground actually is (white-space opportunities)

The audit confirms the proposal's central thesis: **no one has combined question-first entry, layered plain-language answers, a curated visual concept map, warm human tone, and genuine neutrality into a single destination aimed at the everyday adult reader.** Each ingredient exists in isolation; the combination is unclaimed. Specifically:

### White-space #1 — A curated, human-reviewed concept map of AI terminology

This is the proposal's single strongest differentiator and the audit sharpened the claim. Every existing concept-map product in 2026 (conceptmap.ai, mapify.so, heuristi.ca, the long tail) is an *AI-generated map of whatever topic you paste in* — generic, unreviewed, and not AI-specific. Every existing AI glossary (Clearlead, Google MLU, HAI, Wikipedia) is *text with maybe cross-links*. Stanford HAI's "Explore Similar Terms" is the closest cousin but it is a flat three-link list, not a navigable graph. **Nobody has built and curated a visual map of how AI concepts connect (model → training → parameters → weights → inference → hallucination) as the central feature of a reference site.** This is the proposal's largest uncontested opportunity.

### White-space #2 — A true question-handling ask box, not a term-search

Every audited site treats the entry point as either alphabetical browse (Clearlead, Google MLU) or term-search (search the page for a word). Stanford HAI's question-shaped URLs come closest, but there is no evidence the site handles plain questions ("why does AI make things up?") as input — the URLs are pre-baked editorial titles, not a runtime ask box. None of the 25+ sites audited has a front-door ask box that accepts plain-language questions and lands the user on a calm answer rather than a list of blue links or a list of term matches. **The "ask in your own words" experience is unclaimed.**

### White-space #3 — Layered depth as a default interaction pattern

This is the most surprising finding. Even in 2026, after "layered answers" has been a recognised UX pattern for years, **not a single audited AI reference uses progressive disclosure as its default answer shape.** Every glossary entry is a single block of text — either too shallow (HAI's 50 words) or too dense (Google MLU's technical paragraph). The proposal's "In a line → A little more → Go deeper → Where you'll meet this" pattern is genuinely unclaimed. This is a real design opening, not a marketing claim.

### White-space #4 — The "capable adult, not a child, not a marketer" register

The audit surfaced a clear gap in audience targeting. The field has bifurcated: SEO glossaries pitch "business owners, marketers, executives" (commercial register); parent-kid sites pitch "explaining AI to your child" (pedagogical register); institutional glossaries pitch researchers and policymakers (academic register). **Nobody is writing for the proposal's reader — a capable adult with no technical background and no desire to acquire one, who just wants to understand what a word means in the next thirty seconds.** The proposal's tone ("would this make sense and feel welcoming to a capable adult reading it on their phone for the first time?") is unoccupied. AIExplained.app gestures at it but is thin and not yet a destination.

### White-space #5 — Visible trust signals (per-entry review dates, primary citations, named disagreement)

Most SEO glossaries show no review date at all; the best (TechCrunch) shows a single article-level date. None of the audited sites shows a per-entry "last reviewed" stamp alongside named citations and an explicit "experts disagree" treatment. DigitalApplied anchors to primary sources but for engineers, not for everyday readers. **Visible, per-entry trust signalling aimed at a non-technical reader is unclaimed** — and it is the proposal's strongest defence against being out-competed by a future LLM-summary answer that the reader cannot verify.

### White-space #6 — "Where you'll meet this in real life" as an explicit layer

No audited competitor has this. A few sites gesture at context (TechCrunch mentions where a term might come up; the parent sites contextualise for family life), but no one makes "where you'll meet this" a structural layer of every entry. This is small enough to be a tactic, not a moat — but it directly serves retention and shareability, and is currently uncontested.

## What the proposal should reconsider

Two findings temper the proposal's framing and should inform PRODUCT.md.

**First, the proposal's named competitor list is partly wrong and should not be reused verbatim.** TechEcom does not resolve; Umbrex is a management-consulting marketplace with no AI content; TechCrunch's "glossary" is a single article (a good one, but not the standing A-Z reference the proposal implies). The proposal's three-group taxonomy also understates the field: there are six clusters in 2026, not three, and the new "beginner-plain-English" cluster (AIExplained.app et al.) plus the "concept-map generator" cluster are direct adjacency threats the proposal did not anticipate. PRODUCT.md should map the field with the six clusters above, not the proposal's three.

**Second, the question-first ask box and the concept map are the two features that decisively differentiate.** Layered depth, warm tone, neutrality, and visible trust signals are all necessary but, in isolation, no longer unique — AIExplained.app already does warm tone, Stanford HAI already does question-shaped URLs, DigitalApplied already does primary-source citations. The combination is still unclaimed, but the *visual concept map of AI terminology* and the *runtime plain-question ask box* are the only two features that no 2026 competitor has at all. PRODUCT.md should treat those two as the load-bearing differentiators and fund/build them first. The other four (layered depth, warm tone, neutrality, trust signals) are necessary table stakes to be in the proposal's target cluster, but they will not by themselves win the position.

## Sources (primary, captured 2025-08-05)

- `hai.stanford.edu/ai-definitions` — Stanford HAI AI Glossary (institutional)
- `hai.stanford.edu/ai-definitions/what-are-hallucinations` — HAI sample entry
- `developers.google.com/machine-learning/glossary` — Google ML Glossary (765 entries)
- `en.wikipedia.org/wiki/Glossary_of_artificial_intelligence` — last edited 14 June 2026
- `techcrunch.com/2026/07/03/artificial-intelligence-definition-glossary-hallucinations-guide-to-common-ai-terms/` — TechCrunch glossary (Kyle Wiggers, Lucas Ropek; 3 July 2026)
- `www.cnet.com/tech/services-and-software/artificial-intelligence-ai-terms-glossary/` — CNET 56-term glossary (Imad Khan; 2 July 2026)
- `www.clearlead.ai/ai-glossary` — Clearlead AI Consulting glossary (285 terms, "updated 2026")
- `www.digitalapplied.com/blog/ai-agent-glossary-2026-60-essential-terms` — DigitalApplied agent glossary (16 May 2026; primary-source-cited)
- `teamai.com/blog/generative-ai-and-business/ai-terms-everyone-should-know/` — TeamAI 30-term glossary
- `www.domo.com/blog/the-ai-glossary-demystifying-terms-you-need-to-know` — Domo glossary
- `flowful.ai/blog/ai-glossary-2026/` — Flowful 15-term glossary (12 February 2026)
- `ili.digital/resource/new-ai-vocabulary-2026/` — ILI Digital vocabulary
- `www.zendesk.com/blog/ai/generative-ai/generative-ai-glossary/` — Zendesk generative-AI glossary (updated 12 January 2026)
- `www.svlg.org/svlg-releases-agentic-ai-glossary-to-help-policymakers-navigate-the-next-phase-of-artificial-intelligence/` — SVLG policymaker glossary (70 terms, 16 June 2026)
- `poloclub.github.io/transformer-explainer/` — Transformer Explainer (Georgia Tech, Karpekov/Helbling/Wang/Lee/Hoover/Chau)
- `aiexplained.app/` — AIExplained.app (beginner, plain-English)
- `justeli5.com/` — JustELI5 (generic AI explanation generator, not a glossary)
- `raisekidswhothink.com/glossary/` — Raising Humans 2.0 parent glossary (18 terms, January 2026)
- Concept-map generator cluster: `conceptmap.ai`, `mapify.so`, `algoreducation.com/en/ai-concept-map-generator`, `mymap.ai`, `mindmapai.app`, `whimsical.com/ai/ai-mind-maps`, `heuristi.ca/concept-map-maker` — generic tools, not curated AI references

### Named in the proposal but not viable as competitors

- **TechEcom** — domain does not resolve (no DNS). Likely a mis-recollection; no comparable site exists under this name.
- **Umbrex** (`umbrex.com`) — a marketplace for independent management consultants (McKinsey-alum-founded). Publishes no AI glossary. Zero AI-terminology content on its homepage or in its site navigation.
- **Script by AI** (`scriptbyai.com`) — exists but is behind a hard Cloudflare 403 for non-browser clients. Its actual glossary URL (`scriptbyai.com/ai-glossary-terms-beginner/`) appears in search rankings, confirming it is a real SEO-glossary competitor in the Cluster A mould. Could not be inspected directly; treated as a Cluster A member based on its title and ranking behaviour.
