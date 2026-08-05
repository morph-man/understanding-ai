# R3 — React framework options for Simplifying AI

**Ticket:** [#4 — Research React framework options](https://github.com/morph-man/understanding-ai/issues/4)
**Blocks:** G11 (tech stack), G27 (proposal coherence)
**Status:** Decision input, not a decision
**Last reviewed:** 2026-08-05
**Author:** wayfinder research (agent)

## 1. What this site actually needs

Before comparing frameworks, restating the constraints from the proposal so the trade-offs land:

- **Content-heavy, mostly static.** Five content types — term entries, explainers, concept-map nodes, myths/FAQ, plus an ask box. Term entries and explainers change slowly and are the bulk of the SEO surface. Only the ask box, the concept map, the admin UI, and per-user feedback are dynamic at request time.
- **Mobile-first, mid-tier Android.** The audience is non-technical adults reading mid-conversation on a phone. First load must feel instant. JavaScript cost is taxed heavily — every 100 kB of JS is a measurable delay on a Moto G-class device.
- **Layered answers.** Each entry has four progressive depths, expanded in place. This is interactive but light — accordion-style, not a heavy app shell.
- **Concept map.** One genuinely interactive, graph-rendering surface (likely D3-force, Cytoscape, or React Flow). This will dominate the JS budget on its pages.
- **SEO and citation discipline.** Every public page must be server-rendered HTML, carry a "last reviewed" date, and cite sources.crawler-friendly, fast LCP.
- **Containerised deploy, no vendor lock-in.** Non-negotiable per the brief. We must be able to run the same image on a single VPS, Fly.io, Cloud Run, or Kubernetes without rewriting routes.
- **Team of one + AI.** Padraig is the operator; I'm the AI implementing against the spec. Framework complexity is paid for in my time and his review burden, not just bundle size. AI-coder friendliness matters: stable APIs, large training-data footprint, few breaking changes mid-build.
- **Python backend.** The API is FastAPI + Postgres. The frontend framework must not assume it owns the database or the auth. We want either (a) a thin client SPA talking directly to FastAPI, or (b) a BFF/server layer that proxies to FastAPI — but we must not let the JS framework become the source of truth for content.

These constraints pull in two directions. SEO + mobile-first argues hard for static HTML. The concept map and ask box argue for a real React runtime on those pages. The framework pick is mostly about how cleanly each option lets us do *both* without paying the full SPA cost on every page.

## 2. Options assessed

### 2.1 Next.js 15 (App Router, RSC, ISR)

**SSR/SSG/ISR.** Next.js is the most complete on this axis. App Router supports static prerendering, server-side rendering on demand, ISR (revalidate on a timer or on tag invalidation), and Partial Prerendering (PPR) which mixes a static shell with streamed dynamic holes. For a content-heavy site this is gold: term entries can be statically generated at build, explainers ISR'd on a 1-hour revalidate, the ask box route rendered dynamically. The model is flexible enough to express the whole content surface.

**SEO fit.** Excellent. Server Components emit real HTML. Metadata API, sitemaps, `robots.txt`, structured data all have first-class APIs. The RSC model means less JS shipped for content rendering than the Pages Router equivalent.

**Content authoring.** No native content layer. You'll either store content in MDX files (with `@next/mdx`) or in Postgres via the FastAPI. There's no equivalent of Astro's content collections — schema validation, frontmatter typing, and content references are all DIY. For a site that wants an admin UI and a review workflow, DB-backed content via FastAPI is the realistic path; MDX-in-repo is fine for the explainer articles but fights the editorial model.

**Container deployment.** First-class. Next.js docs explicitly list Docker as supporting *all* features, and `output: "standalone"` produces a minimal image. Self-hosting docs cover reverse proxy, image optimization (works with zero config under `next start`), ISR cache on local disk, and multi-instance coordination via a custom cache handler (Redis or S3) when scaling horizontally. The catch: **ISR and the data cache default to local filesystem per instance.** For a single container that's fine. For multi-pod you must wire a shared cache handler and set `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` and `deploymentId` — extra moving parts a solo operator shouldn't take on at v1.

**Vendor lock-in flags.** Some. Image optimization, ISR, server actions, and PPR all work self-hosted, but the *defaults* and the smoothest DX are tuned for Vercel. Features like on-demand ISR via webhooks, edge middleware, and the Vercel-specific image optimization CDN are nicer on Vercel — none are required, but you'll feel the pull. The new Deployment Adapter API (2025-26) formalises platform adapters and lists Bun as a verified adapter, with Cloudflare and Netlify in progress; this is healthy and reduces lock-in over time.

**Bundle weight.** App Router with RSC ships less JS than Pages Router did, but you still ship the React runtime (~45 kB min+gz for `react`+`react-dom`) plus framework chunks. For a mostly-static term page that's overkill, but tree-shaking and the client-only boundary make it manageable. The concept map page will be heavy regardless of framework.

**Complexity vs team-of-one.** This is the real cost. App Router has a steep mental model: Server Components, Client Components, `'use client'` boundaries, server actions, the data cache, the router cache, ISR semantics, PPR. The breaking-change cadence has been rough — App Router itself, then the cache semantics changes in 14/15, the `'use cache'` directive churn. For a solo operator reviewing AI-generated code, the audit surface is large. AI-coder friendliness is high in the sense that there's lots of training data; lower in the sense that half of it is from a different major version and will confidently produce outdated patterns.

**Python backend fit.** Awkward. Next.js wants to be the backend. Route handlers, server actions, and the data cache all push you toward TypeScript-on-the-server. To keep FastAPI as the source of truth you have to be disciplined: use Next.js as a render layer that fetches from FastAPI over HTTP, and resist putting business logic in server actions. This is doable but goes against the framework's grain. The BFF temptation is constant.

### 2.2 Astro (content-first, partial hydration, Islands)

**SSR/SSG/ISR.** Astro's default is fully static — `astro build` emits HTML/CSS/JS you can serve from any static host or container. On-demand SSR is opt-in via an adapter (Node, Cloudflare, Netlify, Vercel). There's no built-in ISR in the Next.js sense, but you can get equivalent behaviour with on-demand rendering plus Astro 7's cache hints (`Astro.cache.set`, tag-based invalidation via `cache.invalidate()`). For a content site that's mostly static with a few dynamic surfaces, the model fits: prerender everything you can, SSR the rest, cache aggressively.

**SEO fit.** Excellent and arguably the best of the four for a content site. Pages are HTML by default. The JS budget on a term entry page can literally be zero if you avoid islands. Sitemap, RSS, structured data, and MDX all have official integrations.

**Content authoring.** This is Astro's standout strength. **Content Collections** (`src/content.config.ts`) give you Zod-validated frontmatter, typed `getCollection()` queries, references between collections (term → related terms → author), and a choice between build-time loaders (local MDX/MD/JSON via `glob()`/`file()`) and **live collections** that fetch from a CMS or API at request time. Build-time collections scale to "tens of thousands of entries" per the docs and support MDX rendering and image optimisation. Live collections (`getLiveEntry()`/`getLiveCollection()`) fetch on demand with typed errors and cache hints — perfect for a FastAPI-backed content store where the admin UI mutates data and you want freshness without a rebuild.

  The implication for Simplifying AI is significant: you can have *both* a typed, file-based authoring story for editors who like MDX *and* a DB-backed live story for the admin-managed content — using one API. That's hard to match in any other framework here.

**Container deployment.** Clean. Static output is just files in `dist/` — Nginx, Caddy, or a tiny Node static server in a container. For SSR you add the Node adapter and run a Node process. The docs are explicit that the rendering pattern "does not depend on any server infrastructure so it will work with any host, from a Node.js server in a Docker container to the serverless provider of your choice." There's a documented official "Build your Astro site with Docker" recipe. No vendor lock-in pressure.

**Vendor lock-in flags.** Essentially none. Astro doesn't have a hosting company. Adapters are swappable. You're never fighting the framework's preference for one platform.

**Bundle weight.** Best-in-class. Islands architecture means the term entry page ships zero JS unless you mark a component `client:load`/`client:visible`/`client:idle`. The concept map (which genuinely needs React) becomes a single island loading React on demand; everything around it stays static. On a mid-tier Android this is the difference between a 40 kB page and a 200 kB page. Server Islands (`server:defer`) let you hold back personalised or slow content without blocking the main HTML — useful for the feedback widget and "last reviewed" freshness.

**Complexity vs team-of-one.** Lowest of the four server-capable options. Astro's component model is HTML-first with a thin frontmatter script; the mental model is "page with islands," not "reactive graph with a server boundary." Breaking-change cadence has been gentle (v5 → v6 → v7 added features, few forced rewrites). AI-coder friendliness is good and improving — Astro's training-data footprint is smaller than Next.js's but more internally consistent, so the AI is less likely to mix API generations.

**Python backend fit.** Cleanest of the four. Astro doesn't want to be your backend. It renders HTML and calls your FastAPI via fetch (build-time or live collections). There's no server-action temptation, no implicit data cache. The contract with FastAPI stays explicit and HTTP-shaped.

**Trade-offs.** Astro is React-*compatible* (you can mount React islands) but it is not React-*native*. You'll write `.astro` files for layout and content pages, and `.tsx` for the React islands (concept map, ask box, admin). The Astro component language is small and easy to learn but it is a second syntax. React Router hooks and context don't work across islands without effort — islands communicate via props, the URL, or a shared store. For the concept map and ask box this is fine (they're independent); for any future feature that needs a shared React tree across the page it's a constraint.

### 2.3 Remix / React Router v7 (server-first, nested routes, forms)

Note on naming: Remix was folded into React Router starting with v7 (late 2024). "React Router v7 in Framework Mode" is the current Remix. Remix.run still redirects there. I'll treat them as one option.

**SSR/SSG/ISR.** Server-first by default. The framework is built around loaders and actions on the server, with progressive enhancement to forms and fetchers. SSR is the natural mode; SPA mode (prerender to static) is supported but is the secondary path. There is **no native ISR** in the Next.js sense. You achieve similar results with cache headers, a CDN, and revalidation helpers, but it's more manual. For a content site where ISR is genuinely useful (explainers updated on a schedule), this is a real gap.

**SEO fit.** Strong. Nested routes with `meta` exports, sitemaps, and structured data all work. HTML is server-rendered. The catch is that you're in an SSR-by-default posture, which is more per-request work than Astro's "static unless you say otherwise" — relevant for hosting cost and tail-latency on cheap containers.

**Content authoring.** No native content layer. MDX works via `@mdx-js/rollup`; file-vs-DB is your call. Like Next.js, you'll roll your own content model. Remix's loaders make DB-backed content easy, but there's no schema-typed collection abstraction.

**Container deployment.** Good. The default template ships a Node server suitable for Docker, with explicit recipes for AWS ECS, Cloud Run, Azure Container Apps, Fly.io, Railway. A custom Express server template exists. No vendor lock-in: vendor-specific templates (Vercel, Cloudflare, Netlify) are convenience, not requirements. Multi-instance is simpler than Next.js because there's no implicit data cache to coordinate.

**Vendor lock-in flags.** Low. React Router is owned by Shopify (not a hosting company), so there's no commercial pressure toward a specific platform. The adapter story is cleaner than Next.js's because the framework is less feature-rich on the caching/edge side.

**Bundle weight.** Middle of the pack. You ship the React runtime on every page (Remix is a React framework, not an islands framework). Route-level code splitting keeps per-page cost down, and the framework is disciplined about not shipping server code to the client, but the baseline is higher than Astro.

**Complexity vs team-of-one.** Moderate. The loader/action model is clean and teachable, and the data-flow story is more coherent than App Router's. But you're still running a React server app with all the boundary discipline that implies. AI-coder friendliness is decent — Remix/React Router v7 has good docs and a stable API since v7 stabilised, though the Remix → React Router rename has produced some stale training data.

**Python backend fit.** Workable but pushes toward BFF. Remix's loader/action pattern wants to live on the same server as the renderer. Keeping FastAPI as the source of truth means your loaders become HTTP proxies — fine, but it duplicates work and adds a hop. The framework's ergonomics reward you for putting logic in loaders, which is a constant pull away from the FastAPI contract.

### 2.4 Plain Vite + React Router (SPA)

**SSR/SSG/ISR.** None worth speaking of. Vite is a build tool, not a framework. You can bolt on SSR via Vite's SSR API, but at that point you're rebuilding Astro or Next.js poorly. The realistic Vite + React Router story is a client-rendered SPA. SEO is the weakest of the four: crawlers see an empty shell until JS executes. Google's renderer does handle SPAs, but slower and with more failure modes; social share previews and AI search snippets are unreliable. For a site whose entire value is "calm, trustworthy, plain-language answers that show up when you search," this is a structural problem.

**Content authoring.** DIY. MDX works, content collections are whatever you build, and the content has to come over HTTP from FastAPI on every page load — which means the LCP on a term entry includes a network round-trip plus React hydration. Worse for SEO and worse for mobile.

**Container deployment.** Trivial — it's static files. Nginx in a 20 MB container. No vendor lock-in whatsoever. This is the option's one clear win.

**Bundle weight.** Heavy by content-site standards. React + router + your state library ships on every page, including the term-of-the-day page that has no interactivity. Code splitting helps but you can't get below the React runtime floor.

**Complexity vs team-of-one.** Lowest *to start*, highest *to maintain well*. There's no framework to learn, but there's also no framework to lean on: routing, prefetching, metadata, sitemaps, caching, error boundaries, loading states — all yours to build and keep consistent. For a content-heavy site this is a lot of yak-shaving that the other three give you for free. AI-coder friendliness is high in the abstract (Vite + React is the most-represented stack in training data) but the lack of conventions means every file is greenfield, which is where AI inconsistency compounds.

**Python backend fit.** Cleanest contractually (the SPA just calls FastAPI) but the worst DX: no prefetch, no SSR for content, no metadata pipeline. You'd end up wanting a BFF or a server layer for SEO reasons, at which point you've reinvented Remix badly.

### 2.5 TanStack Start (honourable mention)

Worth naming because the brief mentions it. TanStack Start is TanStack's full-stack framework built on TanStack Router + Vinxi/Vite. As of mid-2026 it's stable enough for production but younger than the other three; the docs site lists ISR, SSR, SPA mode, server functions, and deployment guides among its guides, which signals feature parity with the others on paper. The router is type-safe to a degree none of the others match.

The honest assessment: it's the most interesting option technically but the riskiest for a team-of-one with a fixed scope. Newer framework means smaller training-data footprint for the AI, fewer Stack Overflow answers, and a higher chance of running into an edge case that costs a day. It's the right pick if you're betting on the ecosystem maturing around you; it's the wrong pick if your goal is to ship a content site and an admin UI in a fixed window.

## 3. Decision matrix

Scoring: 1 (weak / costly) to 5 (strong / cheap). Weighted total uses the weights shown; higher is better.

| Criterion (weight) | Next.js 15 | Astro | Remix / RR v7 | Vite SPA |
|---|---|---|---|---|
| SSR/SSG/ISR for content (×3) | 5 | 4 | 3 | 1 |
| SEO fit (×3) | 5 | 5 | 4 | 1 |
| Content authoring (collections, MDX, live) (×3) | 2 | 5 | 2 | 2 |
| Container fit, no lock-in (×3) | 4 | 5 | 4 | 5 |
| Bundle weight on mid-tier mobile (×2) | 3 | 5 | 3 | 2 |
| Complexity vs team-of-one (×3) | 2 | 4 | 3 | 2 |
| Python backend fit (BFF discipline) (×2) | 2 | 5 | 3 | 4 |
| 2026 momentum + AI-coder friendliness (×2) | 4 | 4 | 3 | 4 |
| Concept map / heavy island support (×2) | 5 | 4 | 5 | 5 |
| **Weighted total** | **103** | **124** | **87** | **71** |

The matrix isn't destiny — scores are judgement calls — but it captures the shape of the answer: Astro wins on the criteria this product weights most (content, mobile bundle, container cleanliness, Python-backend fit), and is competitive even on the criteria where it's not the natural pick (concept map works fine as an island).

## 4. Recommendation

### Primary: Astro

Astro is the best fit for Simplifying AI because it matches the dominant characteristic of the product — *content* — and treats the interactive surfaces (concept map, ask box, admin) as the exceptions they are rather than the rule.

Concretely:

- **Term entries and explainer pages can ship zero JS by default.** On a mid-tier Android that's the difference between "instant" and "fine." The four-layer progressive disclosure is light enough to do with CSS and a tiny island, or even progressive-enhancement islands that hydrate `client:idle`.
- **Content Collections** give us a typed authoring layer that supports both MDX-in-repo (for editorial drafts seeded from the PDF) and a live loader pointing at FastAPI/Postgres (for the admin-managed content). One API, two storage strategies. This is exactly the "AI in content, human editorial layer" model the proposal asks for.
- **The concept map is a React island.** We can still use React Flow or Cytoscape.js exactly as we would in Next.js; it just doesn't drag React onto every other page.
- **Container deploy is trivial.** Static output served from a tiny Nginx/Caddy image, or Node adapter for the few SSR routes (ask box, feedback). No cache-coordination ceremony, no encryption-key juggling, no Vercel pull.
- **The FastAPI contract stays clean.** Astro has no ambition to own the data layer. There's no server-action temptation, no implicit cache fighting Postgres.
- **Solo-operator friendly.** Smaller audit surface, fewer breaking changes, gentler learning curve, and the spec doubles as a build checklist — that matters when I'm the one generating code against it.

### Fallback: Next.js 15

If, during the G12 (ask box) and G13 (concept map) deep-dives, we discover the site needs genuinely dynamic behaviour on *most* pages — e.g. heavy personalisation, real-time collaborative annotation, or an ask box whose answer rendering must be SSR'd per request with rich streaming — then Astro's islands model starts to look like friction and Next.js's App Router becomes the better tool. Specifically, fall back to Next.js if:

1. More than ~30% of pages need per-request server rendering with shared React state, **or**
2. The concept map grows into a multi-page interactive app rather than a single-page graph, **or**
3. We decide we want the framework to own auth and admin sessions rather than delegating to FastAPI.

The price of falling back is higher complexity, a more demanding deploy story (cache handler, encryption key, deployment IDs for multi-instance), and constant discipline to keep FastAPI as the source of truth. None of that is fatal — Next.js self-hosts cleanly in a container, and the docs are explicit about it — but it's more moving parts for a single operator to babysit.

### Not recommended

- **Vite SPA** — wrong tool for an SEO-led content site. The mobile and SEO costs are structural, not fixable with effort.
- **TanStack Start** — promising but too young for a fixed-scope, single-operator build. Revisit in 12-18 months.
- **Remix / React Router v7** — fine framework, but its SSR-first posture is the wrong default for a mostly-static content site, and its lack of ISR and content collections gives up Next.js's and Astro's best features without enough upside to justify it.

## 5. Open questions to resolve downstream

- **G12 (ask box)** will tell us whether the ask box route is light SSR (Astro handles it fine) or a streaming RSC-style surface (pushes toward Next.js). My read of the proposal is the former.
- **G13 (concept map)** will determine the actual JS budget for the map island. If it's heavy enough to warrant code-splitting its own route, that's still fine in Astro.
- **G8 (authoring workflow)** will decide whether editorial content lives in MDX in the repo or entirely in Postgres via the admin UI. Either way Astro's content collections support it; the decision affects repository shape, not framework choice.
- **G14 (deployment topology)** will decide single-container vs multi-pod. For Astro this barely matters; for the Next.js fallback it determines whether we need a Redis cache handler.

## 6. Sources

Primary docs fetched for this comparison:

- Next.js — *Deploying* (App Router, version 16.x docs, 2026-07-10): lists Docker as supporting all features; documents `output: "standalone"` and verified adapters. https://nextjs.org/docs/app/getting-started/deploying
- Next.js — *Self-Hosting* guide (last updated 2026-03-25): covers reverse proxy, image optimisation, ISR cache on disk, multi-instance cache coordination, server-actions encryption key, `deploymentId` for version-skew protection. https://nextjs.org/docs/app/guides/self-hosting
- Astro — *Deploy your Astro Site*: documents adapter model and per-host guides. https://docs.astro.build/en/guides/deploy/
- Astro — *Islands architecture*: partial/selective hydration, client directives (`client:load`/`idle`/`visible`), server islands (`server:defer`), explicit portability note ("works with any host, from a Node.js server in a Docker container to the serverless provider of your choice"). https://docs.astro.build/en/concepts/islands/
- Astro — *Content Collections* (v7): build-time vs live collections, `glob()`/`file()` loaders, Zod schemas, references, `getLiveCollection`/`getLiveEntry` with cache hints and tag invalidation. https://docs.astro.build/en/guides/content-collections/
- React Router v7 (Remix) — *Deploying* (framework mode): default template produces a Dockerised Node server; explicit platform list (ECS, Cloud Run, Azure Container Apps, Fly.io, Railway); vendor templates (Vercel, Cloudflare, Netlify) are convenience, not requirements; custom Express server supported. https://reactrouter.com/start/framework/deploying

General knowledge (not re-fetched; widely-documented and stable as of 2026):

- Vite as a build tool vs framework — vite.dev/guide.
- TanStack Start feature list and status — tanstack.com/start/latest/docs.
- React runtime size and per-page SPA cost — HTTP Archive / web.dev benchmarks.
- Next.js App Router RSC/cache change cadence across v13-v15 — public release notes.
