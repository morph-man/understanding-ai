# Homepage Prototype (P4 · wayfinder #31)

**Status:** PROTOTYPE — throwaway. Not production code. Not the real visual system. Decisions recorded here feed G16 (design language) and the proposal pack; the file itself will move to a throwaway branch once the variant is chosen.

## The question

> What does landing on the site for the first time feel like?

The homepage has to surface four things from the project brief (CLAUDE.md, ticket #31):

1. The **ask box** as the front door
2. **Featured concepts** — curated entry points
3. **Entry to the concept map**
4. The **brand / illustration** direction in first impression

Mobile-first. Warm and illustrated, not minimal/Notion, not polished/Stripe (locked preference from the map Notes; reinforced by R8).

## How to view

```bash
# from repo root — any of these work
open docs/prototypes/homepage/index.html
# or
python3 -m http.server 8000 --directory docs/prototypes/homepage
# then visit http://localhost:8000
```

Switch variants with the floating bottom bar, the **←/→** keyboard arrows, or the `?variant=A|B|C` URL param.

## The three variants — what they disagree about

The variants differ on **information hierarchy**, not on colour or copy. They answer "what is the front door?" three different ways.

### Variant A — One door (ask box dominant)

The ask box is *the* affordance. Featured concepts and the concept map are footnote links below the fold. Robot illustration peeks from the corner as an observer (per R8: characters are observers above the fold, never judges).

**Bet:** question-first means literally one door. Users who don't want to type bounce.

### Variant B — Three doorways (equal weight)

Three equal cards: Ask anything / Browse the map / Start with the basics (a featured explainer). Each is a credible front door. Below: featured concepts scroll.

**Bet:** question-first doesn't mean *only* question-first. Some visitors want to browse; equal-weight doors respect that. Risks diluting the brand promise.

### Variant C — Map-led (graph is the home)

The concept map *is* the homepage. Ask box is a sticky dark pill at the bottom — present on every scroll but recessive. The map is the differentiator the competitors don't have (R7), so put it first.

**Bet:** the concept map is the product's headline distinction — make it the entire first impression. Risks overwhelming first-time visitors who don't yet know what they're looking at.

## Visual direction (carried in from R8)

- **Cream** background (`#FAF7F2`) with **warm dark** ink (`#241C15`) — the Mailchimp warm-black-on-cream pattern R8 flagged.
- **Golden-yellow** (`#F4C430`) as the only saturated UI accent — carries the glow from the existing *Understanding AI* guide illustrations.
- **Morph purple + green** brand mark.
- **Nunito** (rounded display sans) for warm UI; **Lora** (transitional serif) for body. The Mozilla split-identity pattern (R8): warm at the door, cited serif in the room.
- **Flat-vector robots** as observer characters — they never judge, never evaluate.

The exact type and colour tokens are illustrative; G16 (#25) locks the system. Don't read this prototype as the visual source of truth — only as a hierarchy proposal.

## Out of scope for this prototype

- Real copy (the placeholder strings are first-draft; G16 / content model G4 will produce final voice).
- Real data (featured concepts are hardcoded from the R1 inventory of 18 glossary terms).
- Responsiveness beyond phone and desktop (no tablet tuning).
- Accessibility beyond basics (semantic HTML is in place; full WCAG audit happens when the variant is folded into the real code).
- Routing, data fetching, persistence — all skipped per the /prototype skill.

## Capturing the answer

When Padraig picks (or pieces together a hybrid), the resolution lands on #31 as a comment, the file moves to a `prototype/homepage` throwaway branch (out of main), and the map's Decisions-so-far gets a one-line gist linking the ticket.

The interesting feedback is usually **"I want the ask box from A, the map-led first impression from C, the featured scroll from B"** — that hybrid is the actual answer.
