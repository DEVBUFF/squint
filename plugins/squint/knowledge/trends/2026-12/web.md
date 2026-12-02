---
platform: web
period: 2026-12
researched_at: 2026-12-02
previous: 2026-11
sources: 74
---

# Web — UI/UX trends · December 2026

## TL;DR
- Scroll-driven animations are now Baseline newly available. web.dev's October roundup (2026-10-29) says Firefox 159 completed support. Ship them as a normal enhancement with a reduced-motion guard. Cross-document view transitions still lack Firefox. [66][18]
- Native component styling has matured. Customizable `<select>` shipped in Safari 27.0 and was refined in 27.2 (`::field-content`). Chrome 154 added `scroll-marker-group` modes (`links`/`tabs`) and `text-decoration-inset`. Grid Lanes (`display: grid-lanes`) is in Safari and renamed `flow-tolerance` to `fit-tolerance`. Retire custom JS select, carousel and masonry code where the support matrix allows. [64][68][12]
- Safari 27.3 beta adds Adaptive Dark Mode, which auto-darkens light sites. Declare `color-scheme: light dark` in the head, or opt out with `light only`. It is a beta only, so check before you rely on it. [65]
- The "AI default" look is still a tell, and its fixes (cream plus terracotta, broadsheet hairlines) are becoming tells too. Every visible choice must come from the brand. Type with character and anti-AI craft keep rising. [52][53][54][40]
- Agent UX is moving from "add oversight UI" to "design the harness". NN/g (2026-11-06) says designers should define when approval is needed and what tools the model gets. Agents are also users of your site (semantic HTML, WebMCP origin trial). [70][29][21]
- Compliance has dates. The DOJ pushed ADA Title II web deadlines to 2027-04-26 (50k+ population) and 2028-04-26, still on WCAG 2.1 AA. EAA enforcement is live in the EU, and Carrefour's six-month order ends around December 2026. Build to WCAG 2.2 AA and INP ≤ 200 ms. [71][25]
- Image formats: JPEG XL is on by default in Chrome 155 and Firefox 158 (decode only). Use it as an enhancement through `<picture>`. [69][66]

## Platform baseline (expected now, not a trend)
- **Native overlay stack** — `popover` (Baseline Jan 2025), invoker commands `command`/`commandfor` (Baseline Dec 2025), `<dialog>` and the `:open` pseudo-class (Baseline May 2026) cover menus, modals and toasts without JS libraries. Core anchor positioning is in Chrome 125+, Safari 26+ and Firefox 147+ (2026-01-13). Safari 27 beta notes mention transform-aware anchor positioning (search-reported, not opened). [10][1][6][11][17]
- **Layout primitives** — container size queries (Widely available Aug 2025), `:has()` and CSS nesting (Widely available June 2026), subgrid (Widely available March 2026). Build components that respond to their container. [10][7][4]
- **Newly Baseline in 2026 to use now** — container style queries (May), `field-sizing: content` (June), `contrast-color()` (April), `shape()` (February), `sibling-index()`/`sibling-count()` (August), Navigation API (January), `@scope`. Also CSS typed arithmetic in math functions and scoped custom element registries (both Newly available, completed by Firefox 158/159, October). [6][7][5][3][9][2][8][1][10][66]
- **Scroll-driven animations** — Baseline Newly available. Chrome 115+, Safari 26+, Firefox 159 (2026-10-27). Use `animation-timeline: scroll()/view()` and keep a non-animated fallback for older Firefox/Safari. [66][18][19]
- **Customizable select** — `appearance: base-select` plus `::picker(select)`: Chrome 135+, Safari 27.0 (refined in 27.2 with `::field-content`). Firefox: flag only at last check (Firefox 149). Not Baseline yet, so progressive-enhance. The native `<select>` is the fallback. [64][12][11]
- **Color stack** — OKLCH and `color-mix()` (Widely available Nov 2025), relative color syntax and `light-dark()` (Baseline 2024). Safari 27 and Firefox 155 add `alpha()`. Safari 27 adds `<image>` values in `light-dark()`. `progress()` is in Firefox 155. [10][12][67]
- **Entry/exit animation** — `@starting-style` and `transition-behavior: allow-discrete` (Baseline Aug 2024). [10][15]
- **Same-document view transitions** — Baseline since 2025-10-14, with `view-transition-class`. [10]
- **Typography hygiene** — `text-wrap: balance` is Baseline (2024). `text-wrap: pretty` works in Chrome and Safari 26. Variable fonts are the default. `font-width` landed in Firefox 155 and Chrome 154 (`@font-face` descriptor), and Safari already had it. [10][11][40][67]
- **Image formats** — AVIF is the default. JPEG XL decoding is on by default in Chrome 155 (2026-10-06 post) and Firefox 158. Safari support predates both but was not re-verified. Baseline status was not checked. Serve it through `<picture><source type="image/jxl">`. [69][66]
- **Command palette (⌘K / Ctrl+K)** — power users expect one in SaaS. GitHub paused its planned removal after feedback (July 2025). [55]
- **Accessibility floor** — WCAG 2.2 AA: Focus Not Obscured (2.4.11), Dragging Movements (2.5.7), Target Size ≥ 24×24 CSS px (2.5.8), Consistent Help, Redundant Entry, Accessible Authentication. EN 301 549 still points to WCAG 2.1 AA. Level Access expected the new harmonised standard to be cited in the EU Official Journal in November 2026 (I could not confirm this happened). The US DOJ Title II rule keeps WCAG 2.1 AA. W3C says meet 2.2 now. WCAG 3 is still a draft. [23][25][24][71]
- **Performance floor** — INP: good ≤ 200 ms, poor > 500 ms at p75. Chrome 151 adds `soft-navigation` and `interaction-contentful-paint` performance entries for SPAs (Chrome only). [22][74]

## Trends

### web-expressive-serif-revival — Expressive & high-contrast serif revival
- **Status:** rising
- **Momentum:** →
- **What:** After a decade of uniform neo-grotesk branding, high-contrast and "mutant heritage" serifs (classic forms re-cut with an off-kilter, hand-made edge) are returning for headlines and brand voice. Practitioners frame it as a reaction to AI's uniform polish.
- **Seen in:** Little Bird AI assistant (Meraki serif on cream), Flamingo Estate (Exposure VAR), Post Post Hotel (BR-Post), Olive + Gourmando (HAL Timezone). [40]
- **Fits:** AI assistants that want to feel humane, DTC, hospitality, editorial and publishing, premium B2B brands.
- **Avoid when:** dense data UI or small UI labels (keep a neutral sans for chrome). Thin hairlines fail at small sizes. Cream plus serif plus terracotta is already a known "second-wave AI" combination, so it needs a real brand reason. [54]
- **Implement:** Serif for display (≥ 32 px) paired with a neutral sans for UI and body. Use a variable serif with an optical-size axis (`font-optical-sizing: auto`). Fluid size: `font-size: clamp(2.5rem, 4vw + 1rem, 6rem)`. `text-wrap: balance` on headings, `pretty` on paragraphs. Check stroke contrast (WCAG 1.4.3) at the smallest rendered size. Subset and `preload` the display face to protect LCP.
- **Sources:** [40], [41], [54]

### web-kinetic-oversized-type — Oversized, kinetic display type
- **Status:** mainstream
- **Momentum:** →
- **What:** Type becomes the main visual: huge, cropped and often animated (on-beat, scroll-linked or variable-axis morphing). 60s–70s photo-lettering proportions are being recut digitally. With scroll-driven animations Baseline, scroll-linked type needs no JS.
- **Seen in:** Spotify Wrapped microsite, Apex Wheels "GO FAST." cropped lettering (Gold Front), Shopify Editions Spring '26 (particle-dispersing type). [40][41][48]
- **Fits:** campaigns, launches, brand and portfolio sites, event pages, product reveals.
- **Avoid when:** the headline must carry meaning in a narrow viewport (cropped words lose legibility). Avoid looping motion with no pause control (WCAG 2.2.2). Never ship text as canvas or image without real DOM text.
- **Implement:** Animate variable axes with a registered property: `@property --wght { syntax: '<number>'; inherits: true; initial-value: 400 }` and `font-variation-settings: 'wght' var(--wght)`. Stagger per-letter spans with `animation-delay: calc(sibling-index() * 30ms)`. Wrap motion in `@media (prefers-reduced-motion: no-preference)`. Try `text-box: trim-both cap alphabetic`. Chrome 150 `text-fit` is Chrome-only, so keep a `clamp()` fallback. Chrome 154 `text-decoration-inset` gives animated underlines without background-gradient hacks (Chrome only). [15][9][10][63][68]
- **Sources:** [40], [41], [48], [15], [9], [63], [68]

### web-anti-ai-craft-texture — Anti-AI craft: texture, grain and visible human touch
- **Status:** rising
- **Momentum:** →
- **What:** Landor's Graham Sykes calls this "Anti-AI Crafting". Designers push back on slick, generated visuals with analogue surfaces, collage, hand marks, real photography and deliberate friction in type. Homepage audits also list textured backgrounds among 2026 patterns.
- **Seen in:** Burberry Cross-Stitch campaign and Madalena Studio for Crucible (brand-level) [41]; Tidal Magazine's Bashar Murad interview [40]; textured backgrounds across 2026 SaaS homepages [49].
- **Fits:** consumer brands, creative tools, culture and media, AI products trying not to look like competitors.
- **Avoid when:** texture lowers text contrast or adds large raster payloads (LCP). Avoid it in task-heavy app UI.
- **Implement:** Keep texture on decorative layers only (`::before` with `pointer-events: none`). Use small tileable noise (SVG `feTurbulence` or a ≤ 20 KB WebP) with `background-blend-mode`/`mix-blend-mode`. Prefer real photography and illustration over stock 3D blobs. Serve with `image-set()` (Widely available March 2026), and consider JPEG XL for photo-heavy pages via `<picture>`. Re-check contrast over the textured area. [4][69]
- **Sources:** [41], [40], [49], [4], [69]

### web-warm-neutral-palettes — Warm neutrals & soft off-whites replace cool gray and stark white
- **Status:** rising
- **Momentum:** →
- **What:** Neutral bases are moving warmer and less saturated. Pantone named a white, Cloud Dancer (PANTONE 11-4201), its 2026 Color of the Year. Linear's March 2026 refresh moved both themes to warmer gray. Tailwind added "gray with personality" palettes.
- **Seen in:** Linear [35]; Tailwind CSS `mauve`/`olive`/`mist`/`taupe` palettes [38]; Little Bird (cream background) [40]; Pantone Cloud Dancer [39].
- **Fits:** productivity SaaS, AI assistants, content-heavy sites, wellness and lifestyle.
- **Avoid when:** it is the only idea. Cream plus terracotta (≈ #F4F1EA / #D97757) is flagged as a second-wave AI tell [54]. Linear notes that going too warm turns muddy [35]. Warm off-white plus pale text quickly fails contrast.
- **Implement:** Define neutrals in OKLCH with small chroma and a warm hue, e.g. `--surface: oklch(97% 0.008 85)`, `--surface-2: oklch(94% 0.01 85)`, dark theme `oklch(19% 0.01 85)` rather than pure black. Use `color-scheme: light dark` with `light-dark()` per token. Keep one saturated accent for actions. Pantone publishes no web hex for Cloud Dancer, so any hex is an approximation. [39][10]
- **Sources:** [39], [35], [38], [40], [54]

### web-oklch-token-systems — OKLCH-generated themes, relative color, automatic contrast & explicit dark-mode intent
- **Status:** mainstream
- **Momentum:** →
- **What:** Teams generate whole themes from a few perceptual inputs instead of hand-picking dozens of hex values. Linear builds themes from base, accent and contrast. Tailwind v4's default palette has been OKLCH since January 2025. `contrast-color()` is Baseline (April 2026). New this month: Safari 27.3 beta can auto-darken light-only sites, so declare your dark-mode intent explicitly.
- **Seen in:** Linear theme generator [35]; Tailwind CSS v4 palette [37]; Chrome DevRel "respect user preferences" guidance [15]; WebKit's Adaptive Dark Mode guidance [65].
- **Fits:** any product with dark mode, user themes, white-labeling or data-viz color scales.
- **Avoid when:** you rely on `contrast-color()` alone for brand-tinted text, since it returns only black or white. OKLCH hue shifts can leave the sRGB/P3 gamut, so clamp and test. Don't set `color-scheme: light only` just to dodge auto-darkening if your audience uses dark mode (an a11y and comfort cost).
- **Implement:** `--accent: oklch(62% 0.19 255)`, `--accent-hover: oklch(from var(--accent) calc(l - 0.06) c h)`, `--on-accent: contrast-color(var(--accent))`, `--accent-soft: color-mix(in oklch, var(--accent) 14%, var(--surface))`. Declare `<meta name="color-scheme" content="light dark">` (or `:root { color-scheme: light dark }`) in CSS in the head, not via JS. Use SVG logos and icons, CSS gradients instead of tiled bitmaps, and transparent content images so any auto-darkening looks right. Opt out only where needed with `color-scheme: light only` (the `only` keyword arrived in 27.3 beta 2). Verify WCAG contrast pairs in CI. [5][6][37][65]
- **Sources:** [35], [37], [5], [6], [13], [15], [65]

### web-immersive-3d-webgpu — Cinematic real-time 3D storytelling (WebGL → WebGPU)
- **Status:** rising
- **Momentum:** →
- **What:** Award-level sites are scroll-sequenced 3D "films" built with Three.js, GSAP and Lenis, now used for flagship brand launches. WebGPU renderers with WebGL fallback are starting to ship (WebGPU is in Chrome/Edge and Safari 26 but not Baseline). Chrome continues shipping WebGPU updates (Chrome 155–156 post, 2026-10-07, not reviewed in detail). Awwwards SOTM winners in 2026 still lean this way: Oryzo AI, GQ × Audemars Piguet, Why Zero. September 2026 SOTM was Illoca by Unseen Studio, which I did not review. [43]
- **Seen in:** Oryzo AI by Lusion (SOTM Apr 2026) [43][45]; Cartier Watches & Wonders 2026 by Immersive Garden [48]; GQ × Audemars Piguet "The Extraordinary Lab" (SOTM Mar 2026) [43]; Why Zero (SOTD Sep 2026) [46]; IVRESS (WebGPU with WebGL fallback) [48].
- **Fits:** luxury, automotive, product launches, campaign microsites, agency and portfolio sites.
- **Avoid when:** SaaS conversion pages or anything needing fast INP/LCP on mid-range Android. Awwwards Dev Award accessibility sub-scores (≈ 6.8–7.0) trail animation scores (≈ 8.6) on these sites [44][45]. Don't hide core content in canvas.
- **Implement:** Keep the LCP element as HTML text or an image, and lazy-init 3D on idle or first interaction. Use Three.js `WebGPURenderer` with WebGL fallback, writing shaders once in TSL [48]. Use glTF with Draco/Meshopt. Provide `prefers-reduced-motion` and low-power fallbacks (static poster) plus audio opt-in. Keep a parallel semantic HTML layer.
- **Sources:** [43], [45], [46], [48], [42], [10]

### web-editorial-storytelling — Editorial, magazine-style long-form layouts
- **Status:** mainstream
- **Momentum:** →
- **What:** Reports, launches and brand pages are designed like magazines: strong typographic hierarchy, data-viz chapters, motion-paced sections. Research PDFs become editorial sites.
- **Seen in:** Ai in Design Report 2026 (Awwwards SOTD 2026-08-26) [44]; Shopify Design "The Renaissance Edition" (SOTM Feb 2026) [43]; GQ × Audemars Piguet Extraordinary Lab [47].
- **Fits:** annual reports, product "Editions", thought-leadership, D2C storytelling.
- **Avoid when:** users need to scan or compare (pricing, docs reference). "Broadsheet cosplay" (hairline rules, zero radius, dense columns) on a SaaS brief is a second-wave AI tell. [54]
- **Implement:** CSS grid with named lines and `subgrid` to align captions, figures and pull-quotes. Measure 60–75ch with `text-wrap: pretty`. Chapter navigation with `position: sticky` and `scroll-margin-top`. Reveal data viz with `animation-timeline: view()` inside `@supports`. For chapter or tab-style markers, try `::scroll-marker` with `scroll-marker-group` (Chrome only, `tabs` mode since 154). Keep a real h1–h3 outline for SEO and agents. [4][27][66][68]
- **Sources:** [44], [43], [47], [54], [4], [68]

### web-bento-feature-grids — Bento feature grids
- **Status:** peaking
- **Momentum:** →
- **What:** Modular, varied-size card grids remain the default for showing 6–9 features on SaaS homepages. Overuse and stock visuals make them generic. They work best when cell size reflects real priority.
- **Seen in:** Linear, Notion, Customer.io, Huly, Payhawk (cataloged by SaaSFrame, 43 implementations). [51]
- **Fits:** feature-dense B2B SaaS, product overview pages, changelog highlights.
- **Avoid when:** content is linear or deep. Avoid when every cell is the same stock card with an icon. Adoption and conversion stats in 2026 bento articles are unsourced. [51]
- **Implement:** Base unit 80/100/120 px with 16–24 px gutters (12 px mobile), a 2×2 hero cell for the #1 feature, 3–4 columns desktop → 2 → 1 reordered by importance. Visual ≈ 60–70% of card height. Hover limited to one or two properties (4–8 px lift, 200–300 ms). `grid-auto-flow: dense` plus container queries inside cards. Real product UI in cells. [51]
- **Sources:** [51], [49]

### web-css-native-motion — Native, declarative motion (view transitions, scroll-driven, entry/exit)
- **Status:** rising
- **Momentum:** ↑
- **What:** Page transitions, scroll-linked reveals and staggered entry/exit are moving from JS libraries to CSS. Scroll-driven animations are now Baseline Newly available (Firefox 159 completed support; web.dev 2026-10-29). Same-document view transitions are Baseline. Cross-document view transitions (Chrome 126+, Safari 18.2+; not Firefox) remain an Interop 2026 focus area. Chrome 156 adds a CSS `random()` function (per web.dev; table data on other engines was inconsistent, so check before use).
- **Seen in:** No verified production list gathered. Award sites still mostly run on GSAP/Lenis (Cartier W&W 2026, Why Zero) [48][46]. Recent (godly.website's redirect target) is full of micro-interaction pieces [61].
- **Fits:** MPAs and marketing sites (cross-doc transitions, no SPA needed), content sites, e-commerce listing→detail, dashboards.
- **Avoid when:** motion carries meaning without a reduced-motion alternative. Avoid scroll-jacking. Cross-document transitions are same-origin only and need both pages to opt in. Firefox users get no cross-doc transition, so it must never block navigation. Firefox < 159 and Safari < 26 lack scroll timelines, so provide a static fallback.
- **Implement:** Cross-doc: `@view-transition { navigation: auto; }` on both pages, `view-transition-name` on shared elements, `pagereveal`/`pageswap` for logic, `<link rel="expect" href="#hero" blocking="render">` (Chrome only). Scroll: `animation-timeline: view(); animation-range: entry 0% cover 50%;` inside `@supports (animation-timeline: view())`. Entry/exit: `@starting-style { opacity: 0; translate: 0 8px }` plus `transition-behavior: allow-discrete`. Springs: `linear()` easing. Wrap everything in `prefers-reduced-motion`. [16][15][10][19][18][66]
- **Sources:** [10], [11], [13], [14], [15], [16], [18], [19], [66]

### web-native-component-styling — Native, styleable form controls & layout primitives replace JS widgets
- **Status:** emerging
- **Momentum:** new
- **What:** Browsers now let you restyle controls that used to need a JS library. Customizable `<select>` shipped in Safari 27.0 (Chrome 135+) and was refined in 27.2 with `::field-content` and viewport-safe pickers. Chrome 154 added `scroll-marker-group: links | tabs` for carousel/tab markers and `frame-sizing: content-height` for responsive iframes. Grid Lanes (`display: grid-lanes`, masonry) ships in Safari. Safari 27.2 renamed `flow-tolerance` to `fit-tolerance`. Firefox and Chrome had not shipped Grid Lanes stable at last check.
- **Seen in:** No named production sites verified. Evidence is engine release notes and WebKit's Grid Lanes field guide. [64][68][12]
- **Fits:** design systems, e-commerce filters and sorting, galleries and image walls, content cards, docs sites with many embeds.
- **Avoid when:** you need identical behavior in all engines today. Firefox select is flag-only, and Chrome/Firefox Grid Lanes were not confirmed stable. `scroll-marker-group` and `frame-sizing` are Chrome-only. Don't remove the native fallback, and test screen-reader behavior of restyled pickers and `tabs` mode.
- **Implement:** `@supports (appearance: base-select) { select, ::picker(select) { appearance: base-select } }` and style `::picker(select)`, `option:checked`, and `::field-content`. Grid Lanes: `.wall { display: grid; display: grid-lanes; grid-template-columns: repeat(auto-fill, minmax(16rem, 1fr)); gap: 1rem; fit-tolerance: 1em }` (keep the fallback grid declaration first). A higher `fit-tolerance` keeps keyboard focus moving through neighboring columns. Carousels: `scroll-marker-group: tabs` plus `::scroll-marker` where supported, else prev/next buttons. Responsive iframes: `frame-sizing: content-height` plus `<meta name="responsive-embedded-sizing">` in the embedded page (Chrome 154). [64][68][12]
- **Sources:** [64], [68], [12], [11]

### web-prompt-first-hero — Prompt box as the landing-page hero
- **Status:** mainstream
- **Momentum:** →
- **What:** For AI builders and creation tools, the hero is the product: a large prompt input with suggestion chips replaces the headline-plus-two-buttons pattern, and visitors start before signing up.
- **Seen in:** Replit ("What will you build?") [58][49]; Bolt ("What will you build today?" with Website/Slides/App/Prototype chips) [57]; Figma Make ("What do you want to make?") [59]. (Homepages last accessed 2026-10-18, not re-checked.)
- **Fits:** generative and creation tools, AI agents, search and research products, developer tools.
- **Avoid when:** the product isn't prompt-driven (a fake prompt box reads as trend-chasing), or users can't yet say what they want: NN/g's Qwen study found newcomers needed a categorized entry point. [28]
- **Implement:** Real `<form>` with visible `<label>` and `<textarea>` using `field-sizing: content` plus `max-block-size`. Chips are `<button type="button">` that insert text (never auto-submit). Enter submits, Shift+Enter adds a newline. Defer auth until the first result. Respect reduced motion for rotating placeholders and never use the placeholder as the only label. [7][28]
- **Sources:** [57], [58], [59], [49], [28], [7]

### web-interactive-product-demos — Interactive demos & "Take a tour" CTAs
- **Status:** rising
- **Momentum:** →
- **What:** Homepages let visitors click through the real product (HTML-captured, no sign-up). In Navattic's data, interactive-demo CTAs appear on 18% of ~5,000 B2B SaaS sites (12% in 2024), and 48% of top-1% demos sit on homepages (8% in 2024).
- **Seen in:** Linear and Stripe (live product widgets) [49]; "Take a tour" is the most common CTA text among top-1% demos [50].
- **Fits:** B2B SaaS, dev tools, complex products, PLG funnels.
- **Avoid when:** the demo is a screenshot slideshow, traps focus or auto-plays sound. Benchmarks come from one vendor's platform data. [50]
- **Implement:** CTA above the fold or in the navbar (80% of top-1% demo CTAs). Open the demo in `<dialog>` via `<button command="show-modal" commandfor="demo">`. HTML captures over screenshots (86% of top demos), 5–8 guided steps and a clear exit. Track engagement, completion and CTR. [50][1]
- **Sources:** [50], [49], [1]

### web-agent-oversight-ui — Agent oversight UI: previews, autonomy levels, status & undo
- **Status:** rising
- **Momentum:** →
- **What:** As products add agents that act, a standard control-and-transparency layer is emerging: plan previews before acting, per-task autonomy levels, specific status messages, action logs with time-boxed undo, escalation to a human. NN/g (2026-11-06) adds that the "agent harness" (the layer that runs tools and decides when approval is required) shapes what the product can do, so designers should define it with the interface and evaluate whole tasks, not just model output.
- **Seen in:** Linear ("The product development system for teams and agents") [36][49]; Notion agents [49]; Figma agent (chats visible to teammates by default) [34]; Qwen agent (permissions and cost confirmation before payment, per NN/g) [28].
- **Fits:** SaaS with automations, finance and ops tools, agentic browsers, any feature that writes, sends, buys or deletes.
- **Avoid when:** confirmation fatigue on trivial reversible actions, raw chain-of-thought or logs shown unsanitized, binary "failed" errors. [30]
- **Implement:** (1) Intent Preview card: numbered plan plus "Proceed / Edit plan / Do it myself", mandatory for irreversible, financial or sharing actions. (2) Autonomy dial per task type: Observe & Suggest → Plan & Propose → Act with Confirmation → Act Autonomously. (3) Status = verb + specific object + constraint, announced via `role="status"`/`aria-live="polite"`. (4) Audit log with "Undo available for 15 minutes". (5) Clarifying questions as option cards. (6) Document the approval policy per tool (which tools never need approval, which always do) in the spec, not just in code. [29][30][28][70]
- **Sources:** [29], [30], [26], [28], [34], [36], [49], [70]

### web-generative-ui-in-assistants — Generative UI & product UIs rendered inside AI assistants
- **Status:** emerging
- **Momentum:** →
- **What:** Assistants render interactive UI instead of text. Google's generative UI composes custom interactive pages per prompt (Gemini dynamic view, AI Mode). MCP Apps (first official MCP extension, launched 2026-01-26) lets a product ship sandboxed HTML UIs that run inside Claude, ChatGPT, VS Code and Goose. Your design has a second surface you don't control.
- **Seen in:** Claude, ChatGPT, VS Code, Goose (MCP Apps hosts) [33]; Gemini dynamic view and Google AI Mode [32].
- **Fits:** SaaS with high-frequency lookups or actions, commerce, maps and data products.
- **Avoid when:** the flow needs heavy navigation or many screens. Users rated expert-designed sites above generative UI in Google's evaluation, and generation can take a minute or more. [32]
- **Implement:** Design compact, self-contained cards (one task, ≤ 1 screen) with your tokens compiled in. MCP Apps declare `_meta.ui.resourceUri` → `ui://` HTML bundle → sandboxed iframe, JSON-RPC over `postMessage`. Expect no parent-window access, host-imposed theming and user approval of UI-initiated tool calls. Prefer a controlled component registry over open-ended generation. [33][32]
- **Sources:** [32], [33], [31]

### web-agent-legible-sites — Agent-legible sites: semantic UI, WebMCP & AI-search answers
- **Status:** emerging
- **Momentum:** →
- **What:** NN/g argues "user" no longer means only human: browser agents read screenshots, the accessibility tree or APIs, so clear labels and predictable patterns serve both. Chrome opened a WebMCP origin trial (Chrome 149, June 2026) so sites can declare tools for agents. Marketing sites add "summarize us in ChatGPT/Claude/Perplexity" entry points. Chrome 150's declarative `focusgroup` also improves keyboard navigation of composite widgets (Chrome only). Safari now ships an MCP server for web developers (WebKit blog, listed by title only; not opened). [63]
- **Seen in:** Wispr Flow (AI-summary buttons) [49]; Chrome WebMCP early preview → origin trial [20][21]. Per Webflow's 2026 report summary, 52% of marketing leaders plan to prioritize AI-search optimization. [56]
- **Fits:** e-commerce, booking, SaaS settings and forms, documentation.
- **Avoid when:** the visit itself is the product, or flows are regulated or competitively sensitive. WebMCP is not on the W3C standards track and its API will change. [27][21]
- **Implement:** Semantic landmarks and headings, no icon-only buttons without accessible names, no "click here", standard form patterns with `autocomplete` tokens. Expose structured actions via APIs/MCP. Pilot WebMCP's declarative and imperative tool APIs behind the origin trial. Test with the accessibility tree. [27][20][21]
- **Sources:** [27], [20], [21], [49], [56], [63]

### web-calm-dense-saas-ui — Calm density in SaaS (Linear-style), keyboard-first
- **Status:** mainstream
- **Momentum:** →
- **What:** Pro tools keep high density while removing visual noise: dimmed navigation chrome, fewer and softer dividers, smaller icons, warmer neutral surfaces, and a ⌘K palette as the universal entry point.
- **Seen in:** Linear's March 2026 refresh (dimmed sidebar, compact tabs, softer separators, themes from 3 inputs) [35]; GitHub command palette, kept after pushback [55].
- **Fits:** productivity, dev tools, PM, CRM, analytics, admin consoles.
- **Avoid when:** novice or occasional users need visible affordances. Low-contrast separators must still meet 1.4.11 where they convey meaning. Targets stay ≥ 24×24 px (2.5.8). [23]
- **Implement:** Spacing and surface steps (OKLCH L ±2–4%) instead of 1 px borders everywhere. Nav at reduced emphasis. Icon-only tabs need `aria-label` plus tooltips. ⌘K as `<dialog>` with an APG combobox/listbox, mirrored in visible menus. Toolbars can use Chrome 150 `focusgroup` where available, else roving tabindex. Ship changes behind feature flags. [35][55][63]
- **Sources:** [35], [55], [23], [36], [63]

## Fading — now looks dated
- **The first-wave "AI default" landing page** — indigo-to-violet gradient blob, Inter for everything, centred hero with pill badge and two buttons, three identical emoji cards, the same fade-up on every section. Adam Wathan apologized in August 2025 for making Tailwind UI buttons indigo, often cited as a root of the purple default. [52][53][54]
- **Copy-paste bento grids** — stock cards in a varied grid with no hierarchy. The critique now targets execution. [51]
- **Decade-long neo-grotesk "blanding"** — uniform sans identities are giving way to character type. [40]
- **Cool blue-gray neutrals and glaring pure white** — leaders are moving warmer. [35][39][38]
- **Purposeless glassmorphism and glow** — blurred panels with no function appear on lists of AI-generated tells. [54]
- **Generic "Loading…" spinners and binary "failed" errors in AI features** — users expect specific status and partial-success messaging. [30]
- **Chat as the only AI interface inside products** — task-oriented controls beat a lone message box. Builder landing pages are the exception. [31][28]
- **JS scroll-listener animations, JS-built selects and positioning libraries for simple overlays** — scroll-driven animations (Baseline), popover/anchor positioning and customizable select replace them where supported. [66][18][14][10][17][64]
- **JS masonry libraries for simple image walls** — Grid Lanes replaces them in Safari. Keep them only until Chrome/Firefox ship. Legacy `grid-template-rows: masonry` was removed in Firefox 159 in favor of `display: grid-lanes`. [18][64]
- **Light-only sites with no dark-mode support** — Safari 27.3 beta auto-darkens them with imperfect results. [65]

## Watchlist — verify next month
- Firefox now ships every ~2 weeks (Firefox 159 on 2026-10-27, 160 on 2026-11-10), confirming the faster cadence seen in the release calendar. Expect Baseline to move faster. [18][73][62]
- Grid Lanes in Chrome and Firefox: Safari ships it. A search result said Safari 26.4 (not verified in an opened page). Chrome and Firefox were not confirmed stable, and webstatus.dev was not re-checked. [64][12]
- Customizable `<select>` in Firefox (flag only at last check) and whether webstatus.dev marks it Baseline after Safari 27. [12][11]
- Safari 27.3 Adaptive Dark Mode: beta only (2026-11-03). Watch for the release date and any changes to the opt-out behavior. [65]
- Cross-document view transitions in Firefox (Interop 2026; not implemented). [13][16]
- Chrome 150 `focusgroup`, `background-clip: border-area`, `text-fit`, Chrome 154 `scroll-marker-group` modes, `frame-sizing`, `text-decoration-inset`: Chrome-only. Watch other engines (early). [63][68]
- Chrome 156 `random()`: web.dev says Chrome 156, but its compatibility table listed Firefox 161 and Safari 26.2, so the engine matrix is unclear (unverified). [66]
- Chrome 151 `<usermedia>` capability element and Chrome 158 beta declarative install element / Web Install API: early, Chrome-led. [74][66]
- Safari 27.1 Device Posture and Viewport Segments APIs (foldable iPhone; behind feature flags, developer preview). Watch whether foldable layouts matter. [72]
- Interop 2027: proposals closed 2026-09-23. Final focus areas are expected around early February 2027, and none were announced as of 2026-12-02 (not re-confirmed). [60]
- EN 301 549 harmonised-standard citation in the EU Official Journal (expected November 2026 per Level Access; unverified). Carrefour's six-month deadline (~December 2026). Dutch ACM enforcement. [25]
- WebMCP general availability timing: third-party claim of mid-to-late 2026 (unverified). [21]
- Claim that Google lowered the INP "good" threshold to 150 ms (unverified; web.dev says 200 ms). [22]
- "Second-wave AI tells" (cream plus terracotta, near-black with acid green, broadsheet hairlines, mono microcopy) may become the next dated look (single source). [54]
- Liquid/fluid glass on the web after Apple's Liquid Glass: Awwwards "Fluid Glass" case study (2026-05-06); scope unclear (unverified as a trend). [47]
- Sites of the Month for Oct/Nov 2026 not found (the Awwwards page timed out). Land-book, Lapa Ninja and SiteInspire still bot-walled. Galleries not reviewed (gap).
- The web.dev Baseline digests for September and October 2026 were not found (feed latest: August digest, 2026-09-28). The "New to the web platform" posts were used instead. [66][67]
- Monotype's 2026 Type Trends report was not located (unverified for 2026).
- 2027 trend roundups are vendor marketing (WebFX, Hostinger, Fueler, Lovart): dark mode as standard, "websites as tools", neurodiverse design. Not used as evidence (unverified).

## Sources
1. [December 2025 Baseline monthly digest](https://web.dev/blog/baseline-digest-dec-2025) — web.dev, 2026-01-26
2. [January 2026 Baseline monthly digest](https://web.dev/blog/baseline-digest-jan-2026) — web.dev, 2026-03-02
3. [February 2026 Baseline monthly digest](https://web.dev/blog/baseline-digest-feb-2026) — web.dev, 2026-03-30
4. [March 2026 Baseline monthly digest](https://web.dev/blog/baseline-digest-mar-2026) — web.dev, 2026-04-14
5. [April 2026 Baseline monthly digest](https://web.dev/blog/baseline-digest-apr-2026) — web.dev, 2026-05-27
6. [May 2026 Baseline monthly digest](https://web.dev/blog/baseline-digest-may-2026) — web.dev, 2026-06-03
7. [June 2026 Baseline monthly digest](https://web.dev/blog/baseline-digest-jun-2026) — web.dev (Jeremy Wagner), 2026-07-17
8. [July 2026 Baseline monthly digest](https://web.dev/blog/baseline-digest-jul-2026) — web.dev, 2026-08-10
9. [August 2026 Baseline monthly digest](https://web.dev/blog/baseline-digest-aug-2026) — web.dev, 2026-09-28
10. [Web Platform Status](https://webstatus.dev/) — Google / WebDX CG, 2026-10-18 (accessed; not re-checked this month)
11. [MDN browser-compat-data](https://github.com/mdn/browser-compat-data) — MDN / Open Web Docs, 2026-10-18 (accessed)
12. [WebKit Features for Safari 27.0](https://webkit.org/blog/18325/webkit-features-for-safari-27-0/) — WebKit, 2026-09-17
13. [Announcing Interop 2026](https://webkit.org/blog/17818/announcing-interop-2026/) — WebKit (Yulun Wu, Jen Simmons), 2026-02-12
14. [Launching Interop 2026](https://hacks.mozilla.org/2026/02/launching-interop-2026/) — Mozilla Hacks (Jake Archibald), 2026-02-12
15. [What's new in web UI (Google I/O 2026)](https://developer.chrome.com/blog/new-in-web-ui-io26) — Chrome for Developers (Bramus, Una Kravets), 2026-07-01
16. [Cross-document view transitions for multi-page applications](https://developer.chrome.com/docs/web-platform/view-transitions/cross-document) — Chrome for Developers, 2024-04-14 (last updated)
17. [Firefox 147 release notes for developers](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/147) — MDN, 2026-01-13
18. [Firefox 159 release notes for developers](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/159) — MDN, 2026-10-27
19. [WebKit Features in Safari 26.0](https://webkit.org/blog/17333/webkit-features-in-safari-26-0/) — WebKit, 2025-09-15
20. [WebMCP is available for early preview](https://developer.chrome.com/blog/webmcp-epp) — Chrome for Developers, 2026-02-10
21. [WebMCP origin trial (Chrome 149)](https://developer.chrome.com/blog/ai-webmcp-origin-trial) — Chrome for Developers, 2026-06-09
22. [Interaction to Next Paint (INP)](https://web.dev/articles/inp) — web.dev, 2025-09-02 (last updated)
23. [What's New in WCAG 2.2](https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/) — W3C WAI, 2023-10-05
24. [WCAG 3 Introduction](https://www.w3.org/WAI/standards-guidelines/wcag/wcag3-intro/) — W3C WAI, 2026-09-25 (updated)
25. [EAA compliance in 2026: how enforcement has evolved and what to expect next](https://www.levelaccess.com/blog/eaa-compliance-in-2026-how-enforcement-has-evolved-and-what-to-expect-next/) — Level Access (Carolina Souza), 2026-06-19
26. [State of UX 2026: Design Deeper to Differentiate](https://www.nngroup.com/articles/state-of-ux-2026/) — Nielsen Norman Group, 2026-01-16
27. [AI Agents as Users](https://www.nngroup.com/articles/ai-agents-as-users/) — Nielsen Norman Group (Sarah Gibbons, Kate Moran), 2026-04-10
28. [Designing AI Agents: 4 Lessons from China's Qwen Agent](https://www.nngroup.com/articles/designing-ai-agents/) — Nielsen Norman Group (Feifei Liu, Maria Rosala), 2026-05-08
29. [Designing For Agentic AI: Practical UX Patterns For Control, Consent, And Accountability](https://www.smashingmagazine.com/2026/02/designing-agentic-ai-practical-ux-patterns/) — Smashing Magazine (Victor Yocco), 2026-02-11
30. [Practical Interface Patterns For AI Transparency (Part 2)](https://www.smashingmagazine.com/2026/05/practical-interface-patterns-ai-transparency/) — Smashing Magazine (Victor Yocco), 2026-05-13
31. [Design Patterns For AI Interfaces](https://www.smashingmagazine.com/2025/07/design-patterns-ai-interfaces/) — Smashing Magazine (Vitaly Friedman), 2025-07-14
32. [Generative UI: A rich, custom, visual interactive user experience for any prompt](https://research.google/blog/generative-ui-a-rich-custom-visual-interactive-user-experience-for-any-prompt/) — Google Research, 2025-11-18
33. [MCP Apps are here: Rendering interactive UIs in AI clients](https://workos.com/blog/2026-01-27-mcp-apps) — WorkOS (Maria Paktiti), 2026-01-27
34. [Config 2026 recap](https://www.figma.com/blog/config-2026-recap/) — Figma, 2026-06-24
35. [Behind the latest design refresh](https://linear.app/now/behind-the-latest-design-refresh) — Linear (Charlie Aufmann, Maxime Heckel), 2026-03-12
36. [Linear homepage](https://linear.app/) — Linear, 2026-10-18 (accessed)
37. [Tailwind CSS v4.0](https://tailwindcss.com/blog/tailwindcss-v4) — Tailwind Labs, 2025-01-22
38. [Tailwind CSS v4.3: Scrollbars, new colors, and more](https://tailwindcss.com/blog/tailwindcss-v4-3) — Tailwind Labs, 2026-05-08
39. [Pantone names its 2026 Color of the Year: Cloud Dancer](https://www.nbcnews.com/pop-culture/pop-culture-news/pantone-names-2026-color-year-rcna247366) — NBC News, 2025-12-04
40. [Breaking rules and bringing joy: top typography trends for 2026](https://www.creativebloq.com/design/fonts-typography/breaking-rules-and-bringing-joy-top-typography-trends-for-2026) — Creative Bloq (Tom May), 2025-12-28
41. [Texture, warmth and tactile rebellion: the big graphic design trends for 2026](https://www.creativebloq.com/design/graphic-design/texture-warmth-and-tactile-rebellion-the-big-graphic-design-trends-for-2026) — Creative Bloq (Tom May), 2025-12-23
42. [Annual Awards — Winners (2025)](https://www.awwwards.com/annual-awards/winners) — Awwwards, 2026-10-18 (accessed)
43. [Sites of the Month](https://www.awwwards.com/websites/sites_of_the_month/) — Awwwards, 2026-11-01 (accessed; not reachable 2026-12-02)
44. [Ai in Design Report 2026 — Site of the Day](https://www.awwwards.com/sites/ai-in-design-report-2026) — Awwwards, 2026-08-26
45. [Oryzo AI — Site of the Day](https://www.awwwards.com/sites/oryzo-ai) — Awwwards, 2026-04-13
46. [Why Zero — Site of the Day](https://www.awwwards.com/sites/why-zero) — Awwwards, 2026-09-07
47. [Awwwards Blog (Fluid Glass case study 2026-05-06; GQ & Audemars Piguet 2026-06-03)](https://www.awwwards.com/blog/) — Awwwards, 2026-10-18 (accessed)
48. [8 Best Three.js Websites of 2026, Technique by Technique](https://www.utsubo.com/blog/best-threejs-websites-2026) — Utsubo (Jocelyn Lecamus), 2026-09-24 (updated)
49. [Deep: Homepage UX Explored](https://departmentofproduct.substack.com/p/deep-homepage-ux-explored) — Department of Product (Rich Holmes), 2026-03-09
50. [State of the Interactive Product Demo 2026](https://www.navattic.com/report/state-of-the-interactive-product-demo-2026) — Navattic, 2026-10-18 (accessed)
51. [Designing Bento Grids That Actually Work: A 2026 Practical Guide](https://www.saasframe.io/blog/designing-bento-grids-that-actually-work-a-2026-practical-guide) — SaaSFrame, 2026-10-18 (accessed)
52. [How to fix a generic AI landing page](https://superdesign.dev/blog/fix-generic-ai-landing-page) — SuperDesign (Jason Zhou), 2026-07-13
53. [Why Your AI Keeps Building the Same Purple Gradient Website](https://prg.sh/ramblings/Why-Your-AI-Keeps-Building-the-Same-Purple-Gradient-Website) — prg.sh, 2025-10-26
54. [How to Fix AI Slop in Web Design, Tell by Tell](https://capitalandcompute.net/blog/fix-ai-slop-design/) — Capital & Compute, 2026-09-25
55. [Pausing the deprecation of GitHub Command Palette (changelog)](https://github.blog/changelog/2025-07-16-upcoming-deprecation-of-github-command-palette-feature-preview) — GitHub, 2025-07-16
56. [The 2026 State of the Website](https://webflow.com/resources/reports/2026-state-of-the-website) — Webflow / Vanson Bourne, 2026-10-18 (accessed)
57. [Bolt homepage](https://bolt.new/) — StackBlitz, 2026-10-18 (accessed)
58. [Replit homepage](https://replit.com/) — Replit, 2026-10-18 (accessed)
59. [Figma Make](https://www.figma.com/make/) — Figma, 2026-10-18 (accessed)
60. [Submit your ideas for Interop 2027](https://webkit.org/blog/18283/submit-your-ideas-for-interop-2027/) — WebKit (Yulun Wu), 2026-09-03
61. [Recent — Design Inspiration (godly.website 301 target)](https://recent.design/) — Recent, 2026-10-18 (accessed)
62. [Firefox release calendar](https://whattrainisitnow.com/) — Mozilla Release Management, 2026-10-18 (accessed)
63. [New in Chrome 150](https://developer.chrome.com/blog/new-in-chrome-150) — Chrome for Developers, 2026-06-30
64. [WebKit Features for Safari 27.2](https://webkit.org/blog/18515/webkit-features-for-safari-27-2/) — WebKit, 2026-10-26
65. [Introducing Adaptive Dark Mode (Safari 27.3 beta)](https://webkit.org/blog/18541/introducing-adaptive-dark-mode/) — WebKit, 2026-11-03
66. [New to the web platform in October](https://web.dev/blog/web-platform-10-2026) — web.dev, 2026-10-29
67. [New to the web platform in September](https://web.dev/blog/web-platform-09-2026) — web.dev, 2026-10-02
68. [New in Chrome 154](https://developer.chrome.com/blog/new-in-chrome-154) — Chrome for Developers, 2026-09-22
69. [Shipping JPEG XL in Chrome](https://developer.chrome.com/blog/jpeg-xl-in-chrome) — Chrome for Developers, 2026-10-06
70. [Agent Harness: Definition](https://www.nngroup.com/articles/agent-harness/) — Nielsen Norman Group, 2026-11-06
71. [DOJ extends ADA Title II digital accessibility deadlines one year](https://www.duanemorris.com/alerts/doj_extends_ada_title_ii_digital_accessibility_deadlines_one_year_0426.html) — Duane Morris, 2026-04 (DOJ interim final rule 2026-04-20)
72. [WebKit Features for Safari 27.1](https://webkit.org/blog/18486/webkit-features-for-safari-27-1/) — WebKit, 2026-10-23
73. [Firefox 160 release notes for developers](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/160) — MDN, 2026-11-10
74. [New in Chrome 151](https://developer.chrome.com/blog/new-in-chrome-151) — Chrome for Developers, 2026-07-28 (details from search summary, page not opened)
