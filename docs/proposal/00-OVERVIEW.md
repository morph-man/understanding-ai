**Audience:** both
**Status:** draft
**Purpose:** What this pack is, its status, how to read it, the doc-dependency graph

## What this pack is

A comprehensive, approved **proposal pack** for Simplifying AI — a question-first, layered, plain-language AI reference for non-technical adults (teachers, nurses, parents, managers). The pack must be:

1. **Approved** — Padraig reads it through and recognises it as what he meant.
2. **Build-ready** — an AI coding agent could start Phase 1 from it without further design questions.
3. **Coherent** — reads as one voice across all docs.

Plus a tracked backlog of **GitHub issues** capturing actionable build work, seeded from the pack.

The existing `Simplifying-AI-Proposal.pdf` (in `/docs`) is **input, not contract**. The CLAUDE.md at the repo root is a starting sketch whose components are familiar but open to better recommendations (except containerised deployment, which is locked).

## Status

Draft. The structure is locked (wayfinder #10, G1). Individual docs are stubs awaiting their owning tickets' resolutions.

## How to read it

Read in numerical order, `00` → `13`. Each doc depends on decisions in earlier docs — later docs don't re-explain earlier decisions, they reference them. Reading out of order works only if you've already absorbed the dependencies.

When a later doc needs something not yet specified, that's a graduate-fog signal — don't fabricate. The open question lands in the doc's `Open questions` section and in `13-OPEN-QUESTIONS.md`.

## Doc-dependency graph

Reading order respects dependency order. Cross-references aren't strictly tree-shaped — docs cite siblings and ancestors as needed.

```
00-OVERVIEW ── what this is, how to read
  │
  └── 01-PRODUCT ── vision, scope, principles, homepage
        │
        ├── 02-UBIQUITOUS-LANGUAGE ── domain terms
        │
        └── 03-CONTENT-MODEL ── entry types, fields, layered structure
              │
              ├── 04-ASK-BOX ── ask interaction & retrieval mechanism
              ├── 05-CONCEPT-MAP ── map interaction & rendering
              └── 06-DESIGN ── visual language, components, illustration
                    │
                    └── 07-ARCHITECTURE ── system, tech stack, deployment, analytics*
                          │
                          ├── 08-CONTENT-OPS ── authoring, review, AI-use, editorial
                          ├── 09-ADMIN ── admin UI scope & flows
                          ├── 10-BUILD-METHODOLOGY ── AI-driven build, review guardrails
                          │     │
                          │     └── 11-CICD ── pipeline, testing, deploy automation
                          │
                          └── 12-ROADMAP ── recommended phasing

  13-OPEN-QUESTIONS ── cross-cutting index of fog (titles + links, no content)
```

*analytics & privacy sits in `07-ARCHITECTURE` until G10 (#19) lands; promoted to its own `07A-ANALYTICS.md` if the decision is big enough.

## Maintenance contract

The pack updates **per-ticket**, not per-phase. Closing a wayfinder decision ticket means:

1. Post the resolution comment on the ticket.
2. Close the issue.
3. **Update the owning doc's relevant section** — fold the decision in, link the ticket in `## References`.
4. **Update `13-OPEN-QUESTIONS.md`** if the doc's `## Open questions` section gained or lost an entry.
5. Append a one-line gist to the wayfinder map's Decisions-so-far.

Steps 3–5 are part of "Record the resolution" in the wayfinder skill. The ticket is the conversation; the doc is the contract; the link binds them.

## Open questions

- None at the structural layer. Per-doc open questions live in their own `## Open questions` sections.

## References

- [G1 — Define proposal pack structure](https://github.com/morph-man/understanding-ai/issues/10) (wayfinder #10) — locked this structure.
- [Wayfinder: Simplifying AI proposal pack](https://github.com/morph-man/understanding-ai/issues/1) (map) — the parent effort.
