**Audience:** agent
**Status:** draft
**Purpose:** Ask box interaction & retrieval mechanism

## Body

_To be drafted. Owning tickets: G6 (#15 ask box UX), G12 (#21 mechanism choice), P3 (#30 prototype)._

Will include:
- The ask-box interaction model — input, default answer path, opt-in LLM rephrase, trending-on-idle, autocomplete behaviour
- The retrieval mechanism — Postgres FTS + pgvector hybrid, LLM rephrase as opt-in toggle (R4 / G12)
- The trust/editability stance: the default answer is what an editor wrote, never a model paraphrase
- Match-explanation line for semantic hits
- Last-reviewed + sources stamp
- "Unanswered question" queue as the editorial backlog

## Open questions

## References

- R4 — Ask box mechanism options (closed; recommends Postgres FTS + pgvector hybrid).
- [P3 — Prototype the ask box experience](https://github.com/morph-man/understanding-ai/issues/30) — closed; locked the six baked-in UX choices.
