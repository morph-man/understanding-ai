# Concept Map Prototype (P2 · wayfinder #29)

**Status:** PROTOTYPE — throwaway. Captures the interaction feel for the concept-map surface. Not production code, not the final tech, not real data.

## The question

> What does it feel like to interact with the concept map?

The map surface has to support five interactions (from ticket #29):

1. An entry point (arriving from a term entry)
2. The map layout (focused node + neighbours)
3. Click/hover behaviour
4. Mobile touch (pinch-zoom, pan)
5. A path from the map back to a term entry

## How to view

```bash
# from repo root
python3 -m http.server 8766 --directory docs/prototypes/concept-map
# → http://localhost:8766/?variant=A   (or B, or C)
```

Switch variants with the floating bottom bar (above the CTA), the **←/→** keyboard arrows, or the `?variant=` URL param.

The top bar's "Entered from" dropdown lets you change the entry term — that's the term whose entry page the user hypothetically arrived from.

## The three variants — what they disagree about

The variants differ on the **mental model** of how you interact with the graph, not just the visual treatment.

### Variant A — Ego-centric (focus-ring)

The focused concept sits in the middle with its direct neighbours in a ring around it. Tap a neighbour → it slides to centre, the old focus slides out to the ring, the layout re-arranges around the new attention. Relationship labels on the edges ("is a", "uses", "trained via").

**Bet:** the user is "at" a concept; the layout adapts to their attention. Each concept is a room you stand in.

**Risk:** you never see the whole territory — only ever one room and its neighbours. Bigger structures (clusters, bridges) stay invisible.

### Variant B — Cartographic (fixed layout, pan & zoom)

All ten concepts are laid out once in a fixed spatial arrangement. You pan with one finger, pinch-zoom with two (wheel-scroll on desktop). Tap a node → it highlights, its direct connections highlight, everything else dims. A tooltip shows the *In a line* definition. +/- buttons for zoom.

**Bet:** the map is a territory you navigate. You can see the whole shape; relationships at scale are visible; the user explores.

**Risk:** on a phone, pan/zoom feels app-y not document-y. Harder to "land on a concept" cleanly — too easy to drag when you meant to tap. Ten nodes is fine; a hundred would be cramped.

### Variant C — Sequential spotlight

One concept fills the screen at a time — its name large, its *In a line* definition beneath. Below, neighbour concepts appear as chips with relationship labels. Tap a chip → it becomes the new spotlight. Breadcrumb at the top tracks the path you've walked; tap any prior step to jump back.

**Bet:** concepts are encountered one at a time, like slides. Removes the spatial reasoning load of A and the navigation load of B. Strongest for "I'm mid-conversation on a phone" use.

**Risk:** throws away the "see how it all connects" promise — the headline differentiator. Becomes a glossary with breadcrumbs, not a map.

## What's shared across all variants

- **Fake data**: 10 concepts + 14 edges seeded from the R1 inventory (LLM, training, model, parameters, weights, hallucination, prompt, inference, transformer, neural network).
- **Chrome**: top bar "Entered from <term>" with back arrow + dropdown, sticky bottom CTA "Open <focused term> entry →" — that's the path back to the term page.
- **Touch**: tap-to-focus on every variant; pinch-zoom + pan only on B (A and C don't need it).
- **Visual tokens** carried from R8 / P4: cream + warm dark ink + golden-yellow accent + Nunito display + Lora serif body. The active/focus node uses the golden-yellow halo.

## Out of scope for this prototype

- Real concept-map data and edges (R6 storage decision and G4 content model supply the real graph)
- Real "open entry" navigation (CTA is a stub `href="#"`)
- Final visual polish (no edge curves, no animated transitions beyond A's reposition, no reduced-motion guard)
- Accessibility beyond basics (semantic HTML + keyboard switcher only)
- Search/filter ("where's 'parameters'?") — none of these variants handles a 50+ node graph yet
- Final mobile gesture tuning (no double-tap-to-zoom, no fling momentum on pan)
- Real "back to entry page" behaviour (the back arrow is decorative)

## Visual references

The flat-vector style and colour tokens come from closed research:
- **R8** — illustrated design references (Mozilla split-identity, Mailchimp warm-black-on-cream, golden-yellow accent)
- **R1** — content inventory (the 18-term seed list, from which I picked 10 that form a clear graph)
- **R5** — concept-map rendering options (closed; the chosen tech lives there, this prototype deliberately uses none of it — vanilla SVG + DOM)
- **R7** — competitive audit (the concept map is the headline differentiator: every competitor is text-only)

## Capturing the answer

When Padraig picks (or pieces together a hybrid), the resolution lands on #29 as a comment, the file moves to a `prototype/concept-map` throwaway branch (out of main), and the map's Decisions-so-far gets a one-line gist linking the ticket.

The interesting feedback is usually about the **mental model**, not the visual treatment — *"I want A's animation with B's sense of a fixed territory"* or *"C is right for mobile, B for desktop"*. That hybrid is the actual answer.
