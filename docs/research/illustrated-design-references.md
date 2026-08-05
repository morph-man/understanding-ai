# R8 — Illustrated Design References for Simplifying AI

**Ticket:** [#9 (R8)](https://github.com/morph-man/understanding-ai/issues/9) — Research illustrated design system references (warm, human, non-intimidating)
**Feeds:** G16 (design language decision)
**Author:** wayfinder research agent
**Date:** 2026-08-05
**Status:** Complete

## 0. Purpose and scope

Simplifying AI must feel like relief, not homework. The brand is warm, illustrated, human, and non-intimidating; it must also be a serious, cited, dated reference. That tension — *warm* versus *trustworthy* — is the central design problem of this project, and it is the lens used throughout this audit.

This document reviews nine references chosen for their relevance to that tension: products and publications that pair illustration and friendliness with credibility. For each, we capture what works, what to borrow, what to avoid, and how illustrations interact with body type and UI chrome. The closing synthesis proposes a direction and names the patterns to keep and to discard.

A note on method: the per-reference claims about typography and colour tokens were verified against live CSS where the page allowed it (Duolingo, MDN, Mozilla, Mailchimp, NN/g, Wait But Why, Lenny's Newsletter, Astral Codex Ten). Khan Academy and Crash Course were assessed against their public-facing marketing surfaces and brand documentation. The Morph Management *Understanding AI* guide (the project's source document) was inspected page-by-page to confirm the actual brand baseline the new site must carry over.

## 1. The baseline we are starting from

Before reviewing external references, it is worth stating what the existing *Understanding AI* guide already does, because the new site is an evolution of it, not a replacement of it.

The guide is **flat-vector cartoon illustration on deep navy/blue backgrounds with golden-yellow glow accents**. Characters are friendly humanoid robots: round helmeted heads, large shiny eyes, small cheerful smiles, white gloves — a vocabulary that is closer to 1950s sci-fi tin-toy than to contemporary SaaS illustration. A green circuit-brain glows on a golden pedestal. Server racks, satellites, and rockets sit in the background as flat icons. The mood is "optimistic curiosity", not childishness.

The logo palette is **deep purple (Morph) + leaf green (Management)**. Body text is a clean modern sans-serif on white. Headings are purple. Layout density is moderate, with each concept given a dedicated illustration plus a short text block. Footer is minimal grey.

Two things follow from this baseline that constrain G16:

1. The new site's illustration system is **already chosen** — flat-vector friendly robots on dark blue with golden glow. The design language decision is not "which illustrator style"; it is "how do we make this feel like a serious reference without losing the warmth?"
2. The purple + green logo plus the navy + gold illustration palette must coexist. That is four hues before any UI accent. Discipline matters.

## 2. Per-reference audit

### 2.1 Khan Academy

**What works.** Khan Academy pairs an extremely friendly mascot ecosystem (the "leaf" logo, the historical "Pixel" flamingo and friends, the hand-drawn-feeling lesson graphics) with a sober instructional core. The lesson interface itself is austere — black text on white, a single accent teal, generous line-height — and the warmth lives in the surrounding chrome (badge art, streak animations, encouragement copy) rather than in the body of the explanation. This separation is the most important Khan Academy pattern.

The typography is a humanist sans (Inter-style) at a comfortable size, with code and maths in a monospaced companion. Colour tokens are minimal: one teal accent, one warning red, neutrals, and the illustration palette. The brand "feels" educational without ever feeling childish, because the body content is treated like a textbook and the play is reserved for chrome and rewards.

**What to borrow.**

- The principle of **chrome-warm, body-cool**: keep illustrated characters and bright colour out of the article body. Reserve them for ask-box states, success moments, empty states, navigation, and reward cycles (e.g. "you finished a layer").
- Strong but limited colour discipline: one teal, one red, neutrals. Translating to Simplifying AI: pick **one** warm accent (golden yellow from the existing illustrations) and use it sparingly.
- A rounded humanist sans for UI paired with the same family at a heavier weight for headings, rather than introducing a second display face.

**What to avoid.**

- Mascot overload: Khan Academy has at times diluted its brand by accumulating too many characters. Simplifying AI should commit to one or two recurring robot characters and resist adding more.
- Gamified surface noise (streaks, leagues, leaderboards) — irrelevant to a reference site and corrosive to the "calm" tone.

**Illustration ↔ body interaction.** Body type sits on white, illustration lives in dedicated blocks above or beside the text. They never overlap.

**Mobile.** Illustrations scale to ~40% of viewport width as inline figures; the body column remains a single comfortable measure.

### 2.2 Duolingo

**What works.** Duolingo is the canonical reference for character-led warmth, and the engineering of its brand is unusually well documented. The CSS exposes a custom display face called `feather` (a heavy, slightly rounded sans used for buttons, level numbers, and short labels) alongside `duolingo-sans` for body text. The colour token system is named after animals and objects (`--color-macaw`, `--color-owl`, `--color-fox`, `--color-bee`, `--color-cardinal`, `--color-eel`) rather than functional roles — a deliberate piece of brand world-building that makes the design system itself feel playful.

The signature is a saturated green (#58cc02 in the light theme) used as the primary action colour, with `feather`-weight buttons that have a distinctive three-dimensional "pressable" shadow (a darker green underbelly). Mascots (Duo the owl, Lily, Oscar, Lin, Bea, Vikram) appear in illustrations, empty states, and as small visual punctuation in lessons, but they never appear inside a sentence of body copy.

**What to borrow.**

- **A heavy, rounded display face for short UI strings** (the "feather" idea). Simplifying AI's progressive layers — *In a line* / *A little more* / *Go deeper* / *Where you'll meet this* — are natural candidates for a rounded bold label face that signals approachability without softening the body text.
- **Whimsical internal naming for colour tokens** in the design system. Even if external users never see `--color-robot-helmet`, the team benefits: it keeps the brand's personality inside the engineering vocabulary and discourages drift toward generic `--color-primary` thinking.
- **3D "pressable" buttons with an underbelly shadow**, but only on primary actions. This is one of the most recognisable friendly-UI patterns in the world; using it on the ask-box submit button would instantly read as welcoming.

**What to avoid.**

- Saturated green as a primary brand colour. It is too tightly associated with Duolingo. The Morph illustrations already use deep navy + gold; adding Duo-green would create brand confusion.
- Push-notification-style nagging characters. Duo's guilt-tripping owl is a meme and a warning: a character that judges the user is corrosive to trust. Simplifying AI's robot should never shame a reader for not knowing something.
- Cartoon speech that replaces body copy. Duo lets characters speak in lessons, but only in dedicated dialogue UI, never inside an explanatory paragraph.

**Illustration ↔ body interaction.** Strict separation. Characters occupy their own rectangular zones (the "lesson illustration" area) and the body text below uses a clean sans on white. Buttons are typed in `feather`; body is never set in `feather`.

**Mobile.** Native-app-like: full-bleed character illustrations at the top of a screen, body content scrolling beneath. The web product mirrors this on mobile breakpoints.

### 2.3 Mozilla (brand) and MDN

These are two references in one, because they are the most instructive contrast in this audit.

**Mozilla.org (the consumer/Firefox surface).** Mozilla's *Protocol* design system uses a small palette of saturated colours (m24-green `#00d230`, m24-orange `#ff9456`, m24-pink `#ff97e2`) on a near-monochrome base of true black, off-white `#fafafa`, and a single mid-grey. Typography is the in-house *Mozilla Text* and *Mozilla Headline* (a sharper display cut). The brand feels activist, friendly, and political; the bright pink and green pop against the austere mono base.

**MDN (the developer surface).** MDN is the *opposite* of Mozilla.org and is the more relevant reference for Simplifying AI. The MDN design system uses `Inter` for body text and `JetBrains Mono` for code, with a strictly numbered palette of swatches in five hues (blue, green, orange, purple, red, yellow) each at five steps (10/20/50/80/90). Text uses `light-dark()` to provide automatic dark mode. The home page is dominated by a single large illustration — the *Mandala* — which is the only ornamental element on an otherwise gridded, neutral, code-friendly surface.

This is the same project, but Mozilla deliberately split its language: brand-warm on the marketing site, reference-cool on the docs site. That split is the entire answer to the warm/trustworthy tension.

**What to borrow.**

- **The Mozilla split-identity model.** Simplifying AI should consider the same architecture: an illustrated, warm *entry surface* (the ask box, the homepage, the concept map) and a sober, neutral *reference surface* (term entries, explainer bodies, citations). The illustration lives at the door, not inside the article.
- **MDN's numbered colour ramp** (10/20/50/80/90 per hue). This is the most maintainable reference colour system in the open web. Adopting a single warm hue (yellow/gold, to match the existing illustrations) on a 5-step ramp gives the project headroom for hover states, backgrounds, and dark mode without colour sprawl.
- **MDN's `Inter` + `JetBrains Mono` pairing** as a starting point. Inter is neutral enough not to fight the illustrations, well-hinted for body sizes, and supported everywhere.
- The *Mandala* idea: one large, beautiful, brand-defining illustration on the home page, and discipline everywhere else.

**What to avoid.**

- Saturated pink `#ff97e2` or full-strength green `#00d230` as UI accents — too loud for a cited reference, too associated with Mozilla.
- A strictly dark-mode-default site. Most users will arrive from a quick phone search in daylight; default to a light, paper-like surface.

**Illustration ↔ body interaction.** On MDN, illustration is decoration for the home page only; the article template has none. On Mozilla.org, illustration is integrated into hero sections but always separated from running body text by a section break.

### 2.4 Mailchimp

**What works.** Mailchimp's editorial illustration is the gold standard for "warm without being childish in a B2B context". The brand uses **Graphik** (a neutral grotesk) for body and UI, **Means** (a contemporary didone serif) for editorial display, and **Source Code Pro** for code. The signature Mailchimp black `#241C15` is a warm brown-black, not a neutral black; the brand teal `#007c89` is the only saturated accent on most surfaces; and the famous Freddie the chimp illustration appears in marketing, in empty states, and on email headers but never inside body copy.

The crucial Mailchimp insight is the **warm-black + cream + single accent** palette. The "black" is `#241C15`, the cream backgrounds read as paper, and the single teal carries every interactive state. This is the project that proves a warm brand does not need a saturated palette.

**What to borrow.**

- **Warm-tinted blacks instead of neutral black.** Body text in `#241C15`-style (a black with 5–10% brown) reads as ink-on-paper and immediately signals "book" rather than "app". This single decision does more for the trustworthy side of the tension than any other.
- **A two-family type system**: a neutral sans for UI/body + a contrasting display serif for article titles and section heads. A serif on titles does the heavy lifting for credibility; the sans keeps the body legible on phones. (See synthesis in §3 for the specific recommendation.)
- **Cream or off-white backgrounds** (`#FAF7F2` territory) instead of pure `#FFFFFF`. Paper-like backgrounds soften the entire surface and let illustrations sit more naturally.
- Freddie-style restraint: the mascot appears in marketing and empty states, never inside explanatory paragraphs.

**What to avoid.**

- The full Mailchimp yellow `#FFE01B` — too tightly associated with the brand.
- Heavy didone serifs at small sizes. Means works because Mailchimp uses it large. At body sizes a didone falls apart.

**Illustration ↔ body interaction.** Strictly orthogonal. Illustrations occupy hero bands or sidebar cards; body type sits in a single column on cream.

**Mobile.** Hero illustrations scale to ~50% viewport width and drop below the title; body reflows to a single column with no decorative elements in the margins.

### 2.5 Nielsen Norman Group (NN/g)

**What works.** NN/g is the credibility end of the spectrum — a research-based UX reference whose audience is professional designers. Their article template is the cleanest in this audit: small sans-serif body, generous measure, clear hierarchy, no decorative illustration in the body, dated bylines, "last reviewed" metadata, and numbered figures with captions. The colour palette is muted (dusty rose, slate, mustard, plum — see inline tokens like `#FDD5D5`, `#3F1D47`, `#E2B44B`, `#6F8EE9`) — an editorial palette rather than a tech palette.

The defining NN/g pattern is the **explicit provenance signal**: every article carries author name, date, "last updated", and clear citation formatting. This is what makes NN/g trusted, and it has nothing to do with illustration.

**What to borrow.**

- The "last reviewed" date and author byline on every entry, displayed prominently. Simplifying AI's design principles already commit to this; NN/g shows the implementation pattern.
- Numbered figures with captions for any diagram in the concept map or explainers.
- The muted editorial accent palette (rose, plum, mustard, slate) as a model for how a *non-tech* colour vocabulary reads as authoritative.
- Citation formatting that is visible and consistent, not hidden behind a footnote marker.

**What to avoid.**

- NN/g's visual dryness. The site is credible but not warm; copying its surface directly would lose the project's "relief, not homework" goal.
- The full text-heavy article template. Simplifying AI's layered answers (one-line → paragraph → deep) demand a different body rhythm than NN/g's flowing prose.

**Illustration ↔ body interaction.** No decorative illustration; only charts, screenshots, and diagrams as numbered figures.

**Mobile.** Excellent: single column, generous line-height, no margin decoration, tables reflow.

### 2.6 Crash Course

**What works.** Crash Course (the YouTube education franchise) is the reference for **energetic, illustrated, fast-cut explainer content**. The brand uses bold display type, saturated purple `#7A00DF` as a signature, and heavily illustrated title cards and graphics. Each course has its own colour identity; the pacing is fast and information-dense.

**What to borrow.**

- The idea of a **per-topic accent colour** within a constrained brand palette. Simplifying AI could let each major concept cluster (Foundations, Generative AI, Risks, Society, Practical) carry its own accent within the brand ramp, providing navigation cues without colour chaos.
- Bold, confident display type for section openers — a counterpart to the rounded UI label face.

**What to avoid.**

- Crash Course's information density and pacing. The audience here arrives mid-conversation wanting a calm 30-second answer, not a fast-cut video.
- The saturated purple signature — too close to Morph Management's existing purple logo, and too energetic for a cited reference.

**Illustration ↔ body interaction.** Crash Course is video; the analogy for Simplifying AI is the concept map and any future motion content. For static surfaces, Crash Course mostly offers a cautionary tale about overstimulation.

### 2.7 Wait But Why

**What works.** Tim Urban's long-form blog is the most relevant *single-author* reference for stick-figure/character-led explanation of complex topics. The site uses a custom font (`waitButWhy`) for headings, Arial for body, and inline stick-figure illustrations that are part of the argument, not decoration. The signature move is **illustrations embedded in the running prose** — the characters literally act out the sentence they appear in.

This is the one reference in this audit that breaks the "chrome-warm, body-cool" rule on purpose, and it works because the illustrations are inseparable from the explanatory voice.

**What to borrow.**

- The willingness to **put small inline illustrations inside the *Go deeper* layer** of a Simplifying AI entry, where the reader has explicitly asked for more. Inline character diagrams are appropriate for the deepest layer; they are not appropriate for *In a line*.
- Simple black-line stick figures as a *secondary* illustration tier, used for explanatory analogies. The existing Morph robot illustrations are the primary tier; a lighter black-line vocabulary could exist alongside them for diagrammatic analogies.
- A distinctive custom heading face — Wait But Why's eponymous font is part of its identity.

**What to avoid.**

- The site's overall visual anarchy (default web fonts, no grid, dense paragraphs). Wait But Why succeeds *despite* its typography, because of the voice. Simplifying AI cannot rely on a single charismatic author.
- Hand-written-style fonts at body size — illegible on mobile and corrosive to credibility.

**Illustration ↔ body interaction.** Inline, inside sentences, sometimes replacing words. This is a powerful pattern for the *Go deeper* layer only.

**Mobile.** The site's mobile experience is poor; this is a cautionary reference, not a model.

### 2.8 Substack / newsletter illustration styles

Three Substack newsletters were inspected for current illustration practice.

**Lenny's Newsletter** (product/AI audience, ~1M subscribers). Lenny's brand uses a saturated green signature (`#45D800`), a striking yellow-green accent (`#E0FF4F`), purple secondary (`#6C0095`), and orange `#C56B4E` for warmth. The illustration style is heavy on **custom cover art per post**: a single large illustrated hero at the top of each article, with body type set in Substack's default serif-on-white reading view below. The lesson: a strong custom hero illustration per major entry is achievable and high-impact even for a solo operator.

**Astral Codex Ten** (Scott Alexander; rationalist/long-form). AC10 is the *anti*-illustration Substack: blue link palette, no decoration, body-led. It is included here as a credibility reference — the kind of surface that earns trust through typography and voice alone. The lesson for Simplifying AI: a serious reader will accept an austere body if the surrounding chrome is warm.

**Christmas.coach** (small illustrated Substack). Confirms the broader pattern on Substack: cover illustration per post, austere body. The Substack default — a transitional serif body face on cream-white — is the dominant reading surface across thousands of illustrated newsletters and is a sensible default for Simplifying AI's article template.

**What to borrow from Substack.**

- **One custom hero illustration per concept entry**, in the brand illustration style, sized to fill the top of the article. This gives each entry a unique identity and a shareable visual.
- **A transitional serif body face on cream** for the article reading experience. This is the single most effective move toward the trustworthy side of the tension, and it is well-tested across the entire Substack ecosystem.
- A simple, dated byline ("Last reviewed: 2026-08-05 · Reviewed by: [name]") at the top of every entry, mirroring the Substack author-and-date convention.

**What to avoid.**

- The Substack default of long unbroken prose. Simplifying AI's layered structure must override this.
- Newsletter-typical saturated accent colours (Lenny's green, the AC10 blues) — too brand-coded to other publications.

## 3. Synthesis: the design language direction for Simplifying AI

### 3.1 The tension, resolved

The warm/trustworthy tension is not solved by picking one side. It is solved by **spatial separation**: warmth at the door, trust in the room.

- **Warm surfaces** (the door): the homepage, the ask box, the concept map, empty states, success states, navigation, the *In a line* layer of an entry. These are the places where illustrated characters, the rounded display face, and the golden-yellow accent earn their place.
- **Trustworthy surfaces** (the room): the *A little more*, *Go deeper*, and *Where you'll meet this* layers of an entry; the explainers; the citations. These are the places for a serif body on cream, dated bylines, numbered figures, and the absence of decoration.

The progressive disclosure model the project has already committed to (one line → paragraph → deep → real-world) maps perfectly onto this split: the *In a line* layer is the warm invitation; everything below it is the cited reference.

### 3.2 Three patterns to definitely borrow

1. **Mozilla's split-identity architecture** (§2.3). Warm illustrated entry surfaces, sober Inter/serif reference surfaces. The single most important structural decision.
2. **Mailchimp's warm-black + cream + single accent palette** (§2.4). Body text in a warm brown-black like `#241C15` on cream like `#FAF7F2`, with the existing illustration golden-yellow as the only saturated UI accent. This is the most credible "warm" palette in the audit.
3. **Duolingo's heavy rounded display face for short UI labels** (§2.2), used only on the warm surfaces — the ask box, layer labels, primary buttons. The *feather* pattern gives the chrome approachability without softening the body.

A complementary fourth: **MDN's numbered colour ramp** (§2.3) as the implementation system underneath the Mailchimp-inspired palette, so hover states, dark mode, and accessibility all have headroom.

### 3.3 Three patterns to definitely avoid

1. **Inline character illustrations inside body copy** (§2.7). Wait But Why makes this work because of voice; Simplifying AI is a multi-author reference and cannot. The exception is the *Go deeper* layer, where small black-line analogies may appear as numbered figures.
2. **Saturated brand colours tied to other products** (Duo-green, Mozilla pink, Crash Course purple, NN/g plum). Each carries a competitor's brand memory. The project's existing navy + gold + purple + green is enough.
3. **A mascot that judges the user** (§2.2). The existing Morph robots are friendly observers, never evaluators. They should never appear in error states, never prompt "are you sure?", and never accompany a "your question is unclear" message. They welcome; they do not assess.

### 3.4 How illustrated characters coexist with a cited reference

The Morph guide's flat-vector robots are load-bearing brand assets, not decoration. For them to coexist with a cited, dated reference, four rules apply:

1. **Characters live above the fold of an entry, never inside the body.** A single illustrated hero (the per-entry cover illustration, in the Substack pattern) sits at the top of each term entry. Below the *In a line* layer, the body becomes a serif-on-cream cited reference and characters do not appear.
2. **Characters are observers, not authorities.** They can gesture, point, look curious, look relieved. They cannot speak in speech bubbles inside a definition, because that would make the *character* the source rather than the citation.
3. **Characters are absent from error and validation states.** A 404, a failed search, a "this entry needs review" notice should use typography and layout, not a sad robot. Sad characters undermine trust.
4. **The illustration palette and the UI palette are the same palette.** The golden-yellow accent appears in both the illustrations and the primary buttons, so the brand reads as one system whether the user is looking at a robot or a CTA. This is the Mailchimp lesson applied to the Morph baseline.

### 3.5 Proposed type system (input to G16)

For decision in G16, the audit supports this starting hypothesis:

- **UI / chrome / warm labels:** a heavy rounded sans (the *feather* pattern), candidate families to evaluate: *Recoleta Rounded*, *Tiempos Headline Rounded*, or a custom cut.
- **Body / reference:** a transitional serif on cream, candidates: *Tiempos Text*, *GT Sectra Book*, or *Source Serif* (open-source). Translational serifs read as "book" and pair naturally with the warm-black ink.
- **Code / technical strings:** *JetBrains Mono* (matches MDN, well-supported).
- **Mascot label / micro-text in illustrations:** the existing illustration typography already used in the Morph guide.

This pairing — rounded display + transitional serif body + monospaced code — directly encodes the warm/trustworthy split in the typography itself.

## 4. References (live URLs, accessed 2026-08-05)

- Khan Academy — https://www.khanacademy.org/ (design system behind client challenge; assessed via public surface)
- Duolingo — https://www.duolingo.com/ ; CSS at https://d35aaqx5ub95lt.cloudfront.net/css/app-fb80adb2.css (compressed)
- Mozilla Protocol — https://www.mozilla.org/media/css/protocol-mozilla.54ea44c214ed.css
- MDN Web Docs — https://developer.mozilla.org/ ; global CSS at https://developer.mozilla.org/static/client/styles-global.c2608c3dabc11098.css
- Mailchimp — https://mailchimp.com/about/ ; CSS at https://mailchimp.com/release/plums/cxp/css/critical.8fb54bc2.1.css
- Nielsen Norman Group — https://www.nngroup.com/articles/
- Crash Course — https://thecrashcourse.com/
- Wait But Why — https://waitbutwhy.com/
- Lenny's Newsletter — https://www.lennysnewsletter.com/
- Astral Codex Ten — https://www.astralcodexten.com/
- Project source: Morph Management *Understanding AI* guide, July 2026 (internal PDF)

## 5. Open questions for G16

- Confirm the warm-black + cream direction against the existing Morph Management purple + green logo. A cream background slightly desaturates purple logos; a brand-redesign of the logo lockup may be needed alongside the new type system.
- Decide whether the concept map (the primary differentiator) is a "warm" surface or a "trustworthy" surface. The audit assumes warm (it is illustrated and interactive) but the answer affects whether the rounded display face or the serif body face is used for node labels.
- Choose whether dark mode is supported at launch. The MDN `light-dark()` system makes this cheap, but the warm-cream palette does not have an obvious dark equivalent.
- Commission or source a rounded-display typeface, or fall back to a rounded weight of an existing open family (e.g. *Nunito* or *Quicksand*). The custom-cut option is more brand-distinctive but adds cost and time.
