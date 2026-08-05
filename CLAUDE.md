# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

**Simplifying AI** (simplifying-ai.tech) is a plain-language online reference for non-technical people encountering AI terminology. It turns an existing "Understanding AI" guide into a living, searchable web service. The audience is not developers — it's teachers, nurses, parents, and managers who want a calm, trustworthy answer in under thirty seconds.

The project is currently pre-code. The only file in the repo is `Simplifying-AI-Proposal.pdf`, which is the authoritative source of product intent.

## Core product architecture

The site is structured around five content types:

1. **Ask box** — the entry point. Users type plain questions ("why does AI make things up?"), not search terms. The site translates jargon, not the user.
2. **Term/concept entries** — each entry has four progressive layers the user expands: *In a line* (one sentence) → *A little more* (short paragraph with analogy) → *Go deeper* (optional fuller explanation) → *Where you'll meet this* (real-world context). Always layered; never a wall of text.
3. **Concept map** — an interactive visual graph showing how ideas relate (e.g. model → training → parameters → weights → hallucination). This is the primary differentiator from all existing competitors, which are text-only.
4. **Plain-language explainers** — longer question-titled articles ("What is AI, and why now?") seeded from guide chapters.
5. **Myths & FAQ** — short reassuring answers to questions people are embarrassed to ask.

## Design principles that constrain every decision

- **Question-first, not A-Z.** People arrive with a question, not a letter. Navigation and search must assume this.
- **Layered by default.** The one-line answer is always visible on page load; depth is hidden until requested. No user should be handed a wall of text.
- **Mobile-first.** Most users arrive mid-conversation on a phone wanting a fast answer. Optimise for that moment.
- **Neutral and cited.** No vendor selling anything. Every entry carries a "last reviewed" date and cites sources. Where experts disagree, the site says so explicitly — this is what separates it from marketing blogs and chatbots.
- **Warm and human.** The tone is plain, never condescending. The test for any piece of content: would it make sense and feel welcoming to a capable adult with no technical background, reading on their phone for the first time?

## Launch phases (from the proposal)

| Phase | Focus | Key deliverable |
|---|---|---|
| 1. Seed | Get the guide online | ~50 core term entries + 4–5 explainers in the layered format |
| 2. Connect | Add what's unique | Concept map, depth toggle, "where you'll meet this" notes |
| 3. Widen | Usefulness & reach | Practical how-to guides, myths/FAQ, shareable cards |
| 4. Sustain | Keep current & funded | Review cycle, "what changed" thread, funding model active |

Phase 1 is explicitly a small, genuinely finished site — not a big plan. The concept map and guides come after the core content bet is validated.

## Content model for term entries

Every term entry should carry: slug, one-line answer, short paragraph (with analogy), optional deeper explanation, "where you'll meet this" real-world note, related concept slugs (for the map), sources cited, and last-reviewed date.

## What this is not

- Not a tech blog or a consultant lead-magnet
- Not alphabetical (A-Z is an anti-pattern for this audience)
- Not behind a paywall (free public core is non-negotiable)
- Not targeted at developers, marketers, or "business owners" — the audience is the general public
