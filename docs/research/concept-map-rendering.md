# Research: Concept map rendering for Simplifying AI

**Ticket:** wayfinder #6 (blocks G13)
**Branch:** `research/concept-map-rendering`
**Author:** research agent
**Date:** 2026-08-05
**Status:** Recommendation ready for review

## TL;DR

**Recommend Cytoscape.js** as the primary renderer for the concept map. It is the only mature option in this set that shipped touch-first gestures (pinch-to-zoom, three-finger box-select, tap-hold, drag-pan) as first-class, documented, default-on behaviours — exactly the mobile UX the product bets on. It carries 70+ extensions including production-grade force layouts (fCoSE, cose-bilkent, cola, d3-force), an NIH-funded maintenance cadence with weekly patch releases through 2026, and zero runtime dependencies. It is framework-agnostic, so it survives a future React-to-Next/Astro migration either way.

React Flow is the right answer for a *different* product (a node-editor UI where users author graphs). It is the wrong answer here: it is HTML/SVG-DOM-based, optimised for drag-to-connect editing on desktop, and its touch behaviour on a phone-sized, read-only, force-laid-out map is the weakest of all candidates.

Astro over Next.js is suggested in G13 because the surrounding site is content-heavy and largely static (term entries, explainers, FAQ). The map itself loads client-side regardless of framework, so the choice of metaframework mostly affects bundle hygiene and content rendering — not the map library.

## The constraints, restated so they drive every comparison

Before scoring libraries, fix the product constraints in mind. They are unusually restrictive and they rule out most of the obvious choices:

1. **Audience.** Non-technical adults on a phone, mid-conversation. The map cannot feel like a developer tool. A 200 ms gesture lag, a 44 px tap target missed, a label that won't render below zoom 2 — any of these lose the user.
2. **One-handed phone is the median device**, not the desktop dashboard. Pinch-zoom, drag-pan, and tap-target sizing are not optional; they are the product.
3. **Read-only, not editor.** Users do not author the graph. They explore it. Anything built for editing (drag-to-create-edge, snap-to-grid, multi-select-then-act) is dead weight.
4. **100–300 nodes, growing slowly.** This is well under the threshold where WebGL stops being a requirement and starts being a nice-to-have. Canvas is fine here.
5. **Solo dev, sustained.** Every abstraction the library adds is one the dev must learn, debug, and relearn in two years. Maintenance health and SHIPPED-on-mobile history outweigh feature count.
6. **Containerised deploy.** Whatever we pick has to render predictably inside a Docker-built static bundle — no native binaries, no headless browser on the server unless we explicitly choose it.

A library that fails (1), (2), or (3) is disqualified regardless of how well it scores elsewhere.

## The candidates

### 1. D3 force-directed (roll-your-own)

D3 is not a graph renderer; it is a toolbox of scales, selections, and the `d3-force` simulation. Building a concept map "on D3" means writing your own SVG-or-canvas render loop, your own zoom/pan handlers, your own touch gesture pipeline, and your own hit-testing.

- **Interactivity.** Unlimited, because you build it all. Hover, click, expand, drill-in, multi-select — all possible, all your problem.
- **Mobile UX.** This is where it hurts. You must implement pinch-zoom yourself (`d3-zoom` does pinch on touch trackpads but its touch story on a phone is not great), handle `touchstart`/`touchmove`/`touchend` clusters, debounce taps vs. long-presses, and prevent the page from scrolling while the user pans the graph. Each of these is a one-week problem on its own, and there are a half-dozen of them.
- **Performance (100–300 nodes).** Fine on SVG for ~150 nodes, degrades past that; Canvas gives you 1–2k easily.
- **Bundle size.** `d3-force` is ~10 KB gzipped. `d3` (the umbrella) is ~75 KB; tree-shake hard or import per-module.
- **Framework fit.** Excellent. D3 is pure JS; React/Astro wrap it in a `useEffect` that owns a `<svg>` ref. Idiomatic pattern is "D3 owns the DOM inside the ref, React owns the surrounding page."
- **Solo effort.** High. Plan 4–8 weeks for a polished mobile map. Most of that is gesture handling, accessibility, and the render loop — none of it is the actual graph layout.
- **Momentum.** D3 is mature and not going anywhere; Observable now maintains it. But the energy has moved to higher-level wrappers.

**Verdict:** D3 is the right choice if the map *is* the product and you want full control. For Simplifying AI, where the map is one of five content surfaces and the dev is solo, the cost is unjustifiable.

### 2. Cytoscape.js (recommended)

Cytoscape.js is a graph-theory library born at the University of Toronto Donnelly Centre, funded by the U.S. NIH and the NRNB, and cited in *Bioinformatics* (Oxford, 2016 and 2023). It is the de facto graph visualisation engine in biology and is in production at Amazon, BBN, DARPA, GitHub, IBM, Meta, Microsoft, NHS, NSA, Tencent and Uber — and the only one of those use cases that shows up on a phone is when a researcher checks a pathway on an iPad, which is exactly the kind of "casual, mid-task, on a tablet" use case Simplifying AI targets.

The most recent stable release at time of writing is **3.34.x** (2025), with a documented cadence of weekly patch releases and monthly feature releases. It carries **MIT licence** for core and all first-party extensions.

**Gestures — the part that matters most for us.** From the official documentation, the gesture list reads like a product spec for a mobile-first concept map:

- Grab and drag background to pan — touch and desktop.
- Pinch to zoom — touch and desktop (trackpad).
- Mouse wheel to zoom — desktop.
- Two-finger trackpad to zoom — desktop.
- Tap to select — touch and desktop.
- Tap background to unselect.
- Taphold background to unselect — touch and desktop.
- Multi-select via modifier key (shift/cmd/ctrl/alt) + tap — desktop.
- Box selection — touch (three-finger swipe) and desktop (modifier + drag).

These are documented defaults, not things you configure into existence. They can be toggled programmatically (`userPanningEnabled`, `userZoomingEnabled`, `boxSelectionEnabled`, etc.), and the touch-specific tap thresholds (`touchTapThreshold`) are tuned for finger input.

**Performance.** Canvas2D renderer, written from scratch, with built-in escape hatches for large graphs (`hideEdgesOnViewport`, `textureOnViewport`, `motionBlur`, `pixelRatio` overrides). At 100–300 nodes you are nowhere near the ceiling; people ship 10k-node biology networks with it. Labels are the expensive part and `min-zoomed-font-size` lets you hide labels when zoomed out, which is the right mobile behaviour.

**Layout extensions.** Cytoscape.js ships with built-in layouts (cose, breadthfirst, concentric, grid, circle, preset, random) and has 70+ extensions including the graph-layout gold standards:

- **fCoSE** — fast Compound Spring Embedder; the documentation explicitly says "if you want to use a force-directed layout, fCoSE should be the first layout you try." Supports constraints (fixed position, alignment, relative placement), which is exactly what you want when seeding the map with hand-curated positions for the top ~30 AI terms and letting physics fill in the long tail.
- **cose-bilkent** — higher-quality, more expensive; near-perfect end results.
- **cola**, **d3-force**, **dagre**, **elk**, **klay**, **spread**, **avsdf**, **cise**, **euler**, **ngraph.forcelayout** — basically every force/layout algorithm in the JS ecosystem has a Cytoscape.js adapter.
- **expand-collapse** — compound nodes that expand/collapse on tap. This is the *exact* mechanism for "drill in from `model` to `parameters` to `weights` to `hallucination`" that the product spec calls for.

**Selectors and stylesheets.** Cytoscape.js has its own CSS-like selector engine (`node[weight > 50]`, `:selected`, `:grabbed`, `edge[source = "j"]`) and a stylesheet format that separates presentation from data. This is huge for solo maintenance: styling a node by data attribute (`background-color: data(color)`, `width: mapData(weight, 0, 100, 20, 50)`) is one line and you don't re-render React to apply it.

**Bundle size.** Single file, no dependencies, ~400 KB unminified / ~130 KB gzipped including the renderer. Add fCoSE (~30 KB) and you are at roughly 160 KB gzipped. This is more than D3 but comparable to React Flow and far less than any WebGL option. Tree-shaking does not help (it is one file), but it lazy-loads cleanly on the map route.

**Framework integration.** Cytoscape.js is framework-agnostic. `react-cytoscapejs` is the official React wrapper (community-maintained, last release 2024). For Next.js/Astro you typically mount Cytoscape in a `useEffect` that owns a `<div>` ref, set `elements`/`style`/`layout` from props, and tear down on unmount — this is a 100-line wrapper component. Same pattern works in Astro with a `<script>` or a React island.

**Headless mode and server rendering.** Cytoscape.js runs headless on Node.js for graph analysis (no rendering). The `cytosnap` package renders images of graphs on the server using Puppeteer — useful for OG preview images of the map or for prerendering a static SVG snapshot for SEO. This is a meaningful bonus for Simplifying AI because it means the map can ship a static preview to crawlers and lazy-hydrate the interactive version.

**Maintenance health (2026).** Active: weekly patches, monthly feature releases, NIH grant funding through at least the current NHGRI award (U24 HG012107), an active extensions ecosystem, and a 2023 Oxford *Bioinformatics* update paper confirms continued academic investment. Bigger risk is single-maintainer dependency at the top; the consortium structure mitigates it.

**Risks.**

- Documentation is voluminous but biochemical-flavoured. A solo dev reading the gesture section will see a lot of `compound parent` and `SBGN stylesheet` context that is irrelevant here. Filter aggressively.
- The renderer is Canvas2D, not WebGL. For 100–300 nodes this is the right trade-off, but if the map ever needs to push past ~2k nodes (highly unlikely for an AI glossary) you'd want a WebGL renderer or the `cosmos-over-cytoscape` GPU layout extension.
- React story is "bring your own wrapper" rather than native. Not a blocker but it adds ~50 lines of glue.

### 3. React Flow (xyflow)

React Flow (now `@xyflow/react`, mono-repo with Svelte Flow at xyflow/xyflow, 37.9k stars, MIT) is the dominant library for **node-based UIs** — workflow editors, pipeline builders, diagramming tools, low-code builders. Think n8n, Zapier-style flow editors, database schema designers. It is excellent at that job.

For Simplifying AI's concept map it is the wrong tool, for a specific and important reason: React Flow is HTML/SVG-DOM based. Every node is a React component rendered into a positioned DOM element. This gives you unlimited node UI (any HTML inside a node) but costs you on touch and on density.

- **Interactivity.** Excellent on desktop. Hover, click, expand, custom handles, drag-to-create-edge, multi-select via shift-drag, keyboard navigation, and a clean hooks API (`useNodesState`, `useEdgesState`, `onConnect`). This is its superpower.
- **Mobile UX.** This is where it loses. React Flow's documentation is candid that mobile/tablet support is best-effort. Pinch-zoom works but feels laggier than Cytoscape because the DOM is heavier. Pan works but competes with page scroll. Tap targets are at the mercy of your node component CSS. Three-finger box selection does not exist. There is no taphold concept. The library is optimised for "two hands on a trackpad in front of a laptop," which is the workflow-editor use case, not the "one thumb on a phone" use case.
- **Performance (100–300 nodes).** Workable but heavier than Canvas. Each node is a React component with its own reconciliation cost. At 200+ nodes you'll want virtualisation or `nodesDraggable={false}` for read-only mode. The team has improved this meaningfully in v12 but the architecture is fundamentally DOM-based.
- **Bundle size.** `@xyflow/react` v12 is ~50 KB gzipped plus its required CSS. Lightest of the serious candidates. Excellent tree-shaking.
- **Framework fit.** React-only (or Svelte via Svelte Flow). Tight, idiomatic integration. This is its second-biggest advantage after desktop interactivity.
- **Solo effort.** Lowest for a desktop editor UI; medium for a mobile read-only map. You'd end up disabling most of the editor affordances and writing custom node components for layered content.
- **Momentum (2026).** Best of any candidate. xyflow is a funded commercial entity (React Flow Pro), 37.9k stars, active Discord, regular releases, and Svelte Flow has joined as a sibling. Long-term health is strong.

**Verdict:** If the product were "an admin UI where the editorial team draws the concept map by hand," React Flow would be the answer and this document would be much shorter. It is not the answer for the user-facing, mobile-first, force-laid-out, read-only map.

### 4. visx-network

visx is Airbnb's low-level React+d3 visualisation component library. It is **not a graph library**. `@visx/network` provides primitives — `<Graph>`, `<Nodes>`, `<Links>` — that render SVG from a node/edge array you supply. There is no built-in force layout (you bring `d3-force`), no built-in zoom/pan (you bring `d3-zoom`), no built-in gestures, no built-in hit-testing.

- **Interactivity.** Whatever you build. React events on SVG elements, basically.
- **Mobile UX.** Whatever you build. You start from zero on pinch, pan, tap-target sizing.
- **Performance.** SVG-based; fine to ~500 nodes, sluggish past that without canvas.
- **Bundle size.** Excellent. `@visx/network` is ~3 KB gzipped, `@visx/zoom` ~5 KB. You pay only for what you import.
- **Framework fit.** React-native. The most idiomatic React visualisation library that exists.
- **Solo effort.** High. You are building a graph renderer from primitives. This is the D3 path wearing a React coat.
- **Momentum.** Healthy (v4 stable, React 18/19 compatible), but it is a general-purpose vis library, not a graph product. You will not benefit from graph-specific community work.

**Verdict:** visx-network is the right answer to a question we are not asking: "How do I draw a custom one-off diagram with full React control?" For a real interactive concept map with force layout and mobile gestures, it is one or two layers of abstraction below where we want to be.

### 5. AntV G6

G6 (AntV, Ant Group) is a serious graph visualisation engine, v5.1.x in 2026, MIT licence, with the broadest feature surface of any candidate here. Multi-environment rendering (Canvas, SVG, WebGL, WebGPU/WASM-accelerated layouts), 20+ layout algorithms (force, dagre, fruchterman, forceatlas2, compact-box, mindmap, radial, d3-force-3d, etc.), 10+ built-in interaction behaviours (drag-canvas, drag-node, brush-select, lasso-select, collapse-expand, hover-activate, fisheye, etc.), plugin ecosystem (minimap, legend, toolbar, tooltip, hull, edge-bundling, timebar, fisheye), React-node support, dark/light themes, 20+ community palettes.

- **Interactivity.** Best-in-class. Brush select, lasso select, fisheye, hover-activate, collapse-expand are all built in. The `CollapseExpand` behaviour maps cleanly onto our layered-content requirement.
- **Mobile UX.** Decent but not specifically optimised. Pinch-zoom is supported via `ZoomCanvas` behaviour; pan via `DragCanvas`; the touch gesture story is closer to Cytoscape's than React Flow's, but it is not as battle-tested on actual phones. Documentation and discussion are heavily Chinese-language; the English docs exist but the community is centred on DingTalk and Chinese-language issues.
- **Performance (100–300 nodes).** Excellent. WebGPU/WASM acceleration means you can scale to tens of thousands of nodes if you ever need to. At our scale this is overkill.
- **Bundle size.** Heavier than Cytoscape — core plus renderer plus behaviours can be 250+ KB gzipped before you add a layout. Webgpu/wasm add further bytes. Tree-shaking helps but the entry cost is real.
- **Framework fit.** Framework-agnostic, like Cytoscape. Has a React wrapper (Graphin) but it is less actively maintained than Cytoscape's React ecosystem. Astro/Next integration follows the same useEffect-owns-a-div pattern.
- **Solo effort.** Medium-low if you stay in the happy path; the built-in behaviours cover 90% of what you need. Higher when you hit an edge case, because English-language Stack Overflow coverage is thinner than Cytoscape's.
- **Momentum.** Strong, Ant Group-funded, regular releases, but the centre of gravity is the Chinese-speaking web. For a solo English-speaking dev, this raises the effective maintenance burden: every GitHub issue, every blog post, every Stack Overflow answer you find will be in a language you may not read.

**Verdict:** G6 is the technically superior renderer and the right choice for a data-vis team building a graph-heavy analytics product in a Chinese-speaking market. For an English-speaking solo dev on a mobile-first glossary, the language gap and the bundle weight are real costs that buy capability (10k+ nodes, WebGPU) the product will never use.

### 6. reagraph

reagraph is a WebGL-based 3D-first graph library built on top of `three.js` and `react-three-fiber`. It is fun to look at. It is the wrong choice for this product.

- **Interactivity.** Limited and 3D-oriented. Camera orbit, node click, hover. No 2D force-layout ecosystem to speak of.
- **Mobile UX.** WebGL on a phone is expensive in battery and in JS payload. 3D camera controls fight with page scroll. Pinch is camera-dolly, not graph-zoom. This is the opposite of what a 30-second answer on a phone needs.
- **Performance.** Excellent at the high end (10k+ nodes) but you pay WebGL startup cost regardless of graph size.
- **Bundle size.** `three.js` alone is ~150 KB gzipped; react-three-fiber adds more. The largest payload of any candidate.
- **Framework fit.** React-only. Tight integration with r3f.
- **Solo effort.** Low for "ship a 3D graph," high for "ship a usable 2D concept map that doesn't make non-technical users dizzy."
- **Momentum.** Smaller community than any other candidate here. Fewer shipped production examples.

**Verdict:** Disqualified. 3D does not serve the use case. Non-technical users do not want to orbit a camera to read a definition.

### 7. Custom canvas/WebGL (build from scratch)

The maximal-control option. Write your own renderer, your own force simulation (or use `d3-force` as a library), your own gesture pipeline, your own hit-testing, your own viewport management.

- **Interactivity.** Unlimited. You build it.
- **Mobile UX.** You build every gesture from scratch. This is where most of the effort goes, and it is the hardest part to get right.
- **Performance.** Whatever you optimise for. WebGL can do 100k+ nodes; Canvas2D does 5–10k comfortably.
- **Bundle size.** Minimal — only what you write.
- **Framework fit.** Whatever you want.
- **Solo effort.** Highest. Plan 3–6 months for a polished mobile map. Most of that is gesture handling, accessibility, and the render loop.
- **Momentum.** Whatever you sustain yourself.

**Verdict:** Disqualified unless the map becomes the entire company. The opportunity cost is too high for a solo dev shipping five content surfaces.

## Comparison table

| Criterion                       | D3-force (DIY) | Cytoscape.js | React Flow | visx-network | AntV G6     | reagraph    | Custom canvas/WebGL |
| ------------------------------- | -------------- | ------------ | ---------- | ------------ | ----------- | ----------- | ------------------- |
| Mobile gestures out-of-box      | Build-it       | Excellent    | Weak       | Build-it     | Decent      | Wrong model | Build-it            |
| Pinch-zoom (touch)              | Build-it       | Yes (native) | Partial    | Build-it     | Yes         | Dolly only  | Build-it            |
| Pan (touch)                     | Build-it       | Yes (native) | Yes        | Build-it     | Yes         | Orbit       | Build-it            |
| Multi-select (touch)            | Build-it       | Yes (3-finger) | Shift-drag only | Build-it | Yes (lasso) | No      | Build-it            |
| Tap-target sizing               | DIY            | Configurable | DIY (node CSS) | DIY       | DIY         | DIY         | DIY                 |
| Force layout ecosystem          | Bring-your-own | Excellent (fCoSE, cose-bilkent, cola, d3-force) | None (manual positions) | Bring-d3-force | Excellent (built-in) | Built-in | DIY         |
| Performance at 100–300 nodes    | Fine           | Excellent    | Workable   | Fine         | Excellent   | Excellent   | Excellent           |
| Performance ceiling             | ~1–2k (SVG) / 5–10k (canvas) | ~5–10k | ~500–1k (DOM) | ~500 (SVG) | 10k+ (WebGPU) | 10k+ (WebGL) | Unlimited   |
| Read-only friendly              | Yes             | Yes          | Yes (disable edit) | Yes      | Yes         | Yes         | Yes                 |
| Drill-in / expand-collapse      | DIY            | Built-in extension | DIY via node components | DIY | Built-in behaviour | DIY | DIY                |
| Bundle (gzipped, ready-to-ship) | ~10 KB + render loop | ~160 KB with fCoSE | ~50 KB + CSS | ~10 KB + bring d3 | ~250 KB+ | ~200 KB+ | Your codebase |
| React integration               | DIY ref        | Wrapper component | Native  | Native | Wrapper | Native (r3f) | DIY ref             |
| Astro/SSR friendliness          | Yes            | Yes (headless mode + cytosnap) | Yes | Yes | Yes | Needs client | Yes                 |
| Maintenance health (2026)        | Active (Observable) | Strong (NIH-funded) | Excellent (xyflow Pro) | Healthy | Strong (Ant Group) | Smaller | Yourself           |
| English-language community       | Large          | Large        | Largest    | Medium       | Smaller (CN-centric) | Small | Yourself           |
| Solo effort to ship             | 4–8 weeks      | 1–2 weeks    | 2–3 weeks  | 4–6 weeks    | 2–3 weeks   | 2 weeks     | 3–6 months          |

## The mobile UX defence (the most important section)

The user's instruction was explicit: "The mobile UX defence is the most important part of the writeup." So let's be specific about why Cytoscape.js wins this fight, because this is where the recommendation lives or dies.

**Mobile is where every graph library fails.** Graph libraries are written by and for people building developer dashboards, BI tools, and internal analytics UIs. Those users are on laptops with trackpads. Phone support is, across the industry, an afterthought. The list of graph libraries with credible, documented, default-on mobile gesture support is short: Cytoscape.js, AntV G6, and a long tail of "you can probably make it work." React Flow, D3, visx-network, reagraph, Sigma.js, vis-network, and most others fall into the long tail.

**What "credible mobile support" means concretely.** It means all of the following, working out of the box, on iOS Safari and Android Chrome:

1. **Pinch-to-zoom that doesn't fight the page.** When the user pinches inside the map, the graph zooms; the page does not also zoom. This requires the library to call `event.preventDefault()` correctly on touchmove, which is fiddly and frequently broken by passive-event-listener warnings in modern browsers.
2. **Drag-to-pan that doesn't trigger browser back-swipe.** On iOS, an edge-swipe-left navigates back. A library that doesn't suppress this on the map viewport will lose users mid-exploration.
3. **Tap vs. long-press discrimination.** A tap selects a node. A long-press might open a context menu or unselect. A drag pans. The library must distinguish these within a `touchTapThreshold` distance and a `taphold` duration, with sensible defaults. Cytoscape.js ships both as named, documented options. React Flow does not. D3 makes you build it.
4. **Tap targets sized for fingers, not cursors.** The Apple HIG and Google Material guidelines converge on 44×44 dp minimum. A graph library that renders nodes as 12-px SVG circles fails this. Cytoscape.js lets you size nodes via stylesheet (`width`, `height`, `padding`) and gives you `min-zoomed-font-size` to hide unreadable labels rather than rendering them as 4-px mush.
5. **Keyboard navigation and screen-reader semantics.** This is the hardest requirement and no canvas-based library fully meets it — canvas is invisible to screen readers by default. Cytoscape.js mitigates this by rendering labels as DOM elements optionally (via `dom-node` or `node-html-label` extensions), and the right production pattern is to ship a parallel accessible list ("Concepts in this map: model, training, parameters, weights, hallucination…") alongside the visual canvas. The same mitigation applies to every canvas-based option here.
6. **Performance on a mid-range Android.** A Snapdragon 6-series phone running Chrome has roughly 1/4 the single-thread CPU of an M2 MacBook and a canvas fill-rate budget that is meaningfully smaller. Cytoscape's `textureOnViewport`, `hideEdgesOnViewport`, and `pixelRatio: 1` overrides exist specifically for this class of device. React Flow's DOM-based renderer does not have an equivalent lever.

**Cytoscape.js wins the mobile defence because** it was built by a team that shipped it to biologists on iPads as a primary use case (the documentation literally mentions "mobile browsers, like on the iPad" in the introduction), it has per-gesture toggle flags for every touch interaction, and its performance-tuning knobs are documented for exactly the mid-range-hardware regime where Simplifying AI's users will live.

**The runner-up, AntV G6, has comparable technical capability** on touch but its centre of gravity is the Chinese-speaking web. When a future bug surfaces in a Safari touch event edge case, the English-speaking solo dev will find fewer Stack Overflow answers, fewer English-language blog posts, and longer resolution times. Cytoscape.js's English-language corpus is much larger.

**React Flow's mobile story is candidly incomplete** and improving only slowly, because its paying customer base is workflow-editor vendors who care about desktop. Betting on it for a mobile-first product is betting against the library's actual user base.

## Recommendation

**Primary: Cytoscape.js v3.34+ with the fCoSE layout extension.**

- Ship 100–300 nodes with hand-curated seed positions for the top ~30 core AI terms; let fCoSE fill in the rest with constraint-based layout.
- Use the `expand-collapse` extension to implement drill-in (tap a node → its sub-concepts expand inline).
- Use the `popper` + `tippy` extensions for tooltips and the layered-content reveal (In a line → A little more → Go deeper → Where you'll meet this).
- Use `cytosnap` to prerender an SVG/PNG snapshot for OG previews and SEO; lazy-hydrate the interactive canvas on the client.
- Wrap in a thin React component (or Astro island) that owns a `<div>` ref, sets `elements`/`style`/`layout` from props, and tears down on unmount.
- Ship a parallel accessible list view alongside the canvas, hidden visually but available to screen readers and as a "List view" toggle for users who prefer text.
- Set `min-zoomed-font-size` to ~10 px so labels disappear when zoomed out, keeping the canvas readable on small screens.
- Set `pixelRatio: 1` on mid-range Android (feature-detect) and leave it `'auto'` elsewhere.

**Fallback (only if Cytoscape.js proves unworkable in practice): AntV G6.** Set a 2-week spike milestone in G13 to validate Cytoscape.js on a real mid-range Android device with a 200-node prototype; if touch latency or layout stability is unacceptable, switch to G6 and absorb the language-community cost.

**Explicitly reject:** React Flow, reagraph, visx-network, custom canvas/WebGL, vanilla D3-force DIY. Each is the right answer to a different question.

## Framework note (for G13)

The map library choice is independent of the metaframework choice. Cytoscape.js loads client-side regardless. The choice between Next.js and Astro should be made on the merits of the surrounding content (term entries, explainers, FAQ), not on the map:

- **Astro** is the better fit if the content model is mostly static pages with islands of interactivity (the map, the ask box). Smaller bundles, simpler deploy, easier Docker image.
- **Next.js** is the better fit if the editorial team needs server-rendered admin routes, API routes, and a richer React ecosystem for the admin UI.

Either way, the concept map ships as a client-only React island that mounts Cytoscape.js. The recommendation in this document does not change based on the metaframework decision.

## Open questions for G13

1. **Where does the graph data live?** PostgreSQL with a JSONB column for edges is fine at this scale. A graph database (Neo4j, Apache AGE) is overkill for 100–300 nodes and adds an operational surface. Recommend: store nodes and edges as rows in Postgres, hydrate as JSON on the client.
2. **Who curates the seed positions?** A single editorial pass on the top ~30 terms' positions, then physics for the rest. This is a content task, not an engineering task.
3. **Accessibility target.** Canvas-based graphs cannot be made fully WCAG-compliant; the parallel-list-view pattern is the standard mitigation. Confirm with whoever owns accessibility whether this is acceptable or whether a full SVG-text alternative is required for v1.
4. **OG image / social preview.** `cytosnap` (Puppeteer-based) is the obvious path but adds a Chromium dependency to the build pipeline. Worth deciding now whether social previews of the map are in scope for v1.

## References

- Cytoscape.js documentation, https://js.cytoscape.org/ (accessed 2026-08-05; v3.34 current)
- Cytoscape.js factsheet: gesture list, initialisation options, performance optimisations, extensions catalogue (70+)
- xyflow/xyflow README, https://github.com/xyflow/xyflow (37.9k stars, MIT, v12)
- React Flow Quick Start, https://reactflow.dev/learn/ (v12, `@xyflow/react`)
- AntV G6 README and manual, https://github.com/antvis/G6 and https://g6.antv.antgroup.com/manual/introduction (v5.1.x, multi-renderer, 20+ layouts)
- visx README, https://github.com/airbnb/visx (v4, React 18/19)
- fCoSE layout extension documentation (referenced from Cytoscape.js extensions list)
- Cytoscape Consortium funding statement (NIH NHGRI U24 HG012107, NRNB P41 GM103504)

---

*This document blocks G13 (concept map tech decision). Recommend G13 be unblocked on acceptance of the Cytoscape.js primary recommendation and the 2-week validation spike.*
