---
platform: web
period: 2027-01
researched_at: 2027-01-01
previous: 2026-11
sources: 76
---

# Web — UI/UX trends · January 2027

## TL;DR
- Safari 27.3 (2026-12-14) ships Adaptive Dark Mode: Safari darkens light-only sites for users who opt in. Declare `color-scheme: light dark` (and ship a real dark theme) or opt out with `light only`, and test both. [65][66][76]
- CSS is converging on "programmable CSS". Safari 27.3 shipped `@function`, `if()`, `corner-shape`, `popover="hint"`, dialog `closedby` and `headingoffset`. Chrome already had most of these, and Firefox 162 (2026-12-08) added `background-clip: border-area` and `:heading()`. Use them as progressive enhancement, because Firefox still lacks most. [66][68][63]
- Motion is native: scroll-driven animations run in all three engines, and Safari 27.3 moves them off the main thread (Threaded Animations). Use CSS first and keep reduced-motion and `@supports` fallbacks. [66][18][64]
- The anti-AI look keeps widening: hand-made illustration, oversized type, pixel/dither "old screens" and playful sites. Muz.li's 2027 forecast scores "bold colour returns" as a miss for 2026, so warm neutrals and dark themes with one accent still dominate. [64]
- Colour signals for 2027 point to blue-green and blue. Pantone picked Aqua Splash (14-4812) on 2026-12-01 after a white for 2026. WGSN/Coloro picked Luminous Blue. Both come from fashion and have little direct web effect, so use them only as accent inspiration. [72][73]
- Design for two readers, people and agents (semantic HTML, WebMCP, AI-ready design-system docs). Agent oversight UI (previews, autonomy, undo) remains the main AI-UX pattern. [64][75][21]
- Regulation: the US DOJ pushed the ADA Title II web-rule dates to 2027-04-26 (50k+ population) and 2028-04-26 (smaller). Its standard is still WCAG 2.1 AA. The EAA is in force in the EU. Target WCAG 2.2 AA. [74][25]

## Platform baseline (expected now, not a trend)
- **Native overlay stack** — `popover` (Baseline Jan 2025), invoker commands `command`/`commandfor` (Baseline Dec 2025), `<dialog>` and `:open` (Baseline May 2026) cover menus, modals and toasts without libraries. Anchor positioning (`anchor-name`, `position-area`, `@position-try`) works in Chrome 125+, Safari 26+ and Firefox 147+. [10][1][6][17]
- **Layout primitives** — container size queries, `:has()`, CSS nesting, subgrid (all Widely available). Components should respond to their container. [10][7][4]
- **Newly Baseline in 2026** — container style queries (May), `field-sizing: content` (June), `contrast-color()` (April), `shape()` (Feb), `sibling-index()`/`sibling-count()` (Aug), Navigation API (Jan), `@scope`. Baseline digests for Sep to Dec 2026 were not found, so check webstatus.dev for later additions. [2][3][5][6][7][8][9][10]
- **Scroll-driven animations** — Chrome 115+, Safari 26+, Firefox 159+ (2026-10-27). Use `animation-timeline: scroll()/view()` inside `@supports`. Safari 27.3 Threaded Animations can run them off-thread. [18][19][66]
- **Colour stack** — OKLCH, `color-mix()`, relative colour, `light-dark()`. Safari 27 adds `alpha()` and multi-colour `color-mix()`. Chrome 152 ships relative `alpha()` colours. [12][71]
- **Dark mode declaration** — Ship `color-scheme: light dark` and `<meta name="color-scheme" content="light dark">`. Safari 27.3 Adaptive Dark Mode recolours any page that does not declare dark support, once the user opts in. [65]
- **Entry/exit animation** — `@starting-style` and `transition-behavior: allow-discrete` (Baseline Aug 2024). [10][15]
- **View transitions** — same-document is Baseline (since 2025-10-14). Cross-document works in Chrome 126+ and Safari 18.2+. Firefox 162 notes list `@view-transition`, but it is unclear whether that shipped in 162 (see Watchlist). [10][68]
- **Typography hygiene** — `text-wrap: balance` is Baseline. `text-wrap: pretty` is in Chrome and Safari. Variable fonts are the default. Safari 27.3 adds font-metric overrides (`ascent-override`, etc.) to cut layout shift. [10][11][66]
- **Command palette (⌘K / Ctrl+K)** — expected in SaaS. GitHub paused its removal after pushback (2025-07-16). [55]
- **Accessibility floor** — WCAG 2.2 AA (Focus Not Obscured, Target Size ≥ 24×24, Dragging Movements, Accessible Authentication). WCAG 3 is still a draft. EN 301 549 still points to WCAG 2.1. [23][24][25]
- **Performance floor** — INP good ≤ 200 ms, poor > 500 ms at p75. [22]

## Trends

### web-expressive-serif-revival — Expressive & high-contrast serif revival
- **Status:** rising
- **Momentum:** →
- **What:** High-contrast and "mutant heritage" serifs return for headlines and brand voice, a reaction against uniform neo-grotesk and AI polish.
- **Seen in:** Little Bird (Meraki serif on cream), Flamingo Estate (Exposure VAR), Post Post Hotel (BR-Post), Olive + Gourmando (HAL Timezone). [40]
- **Fits:** AI assistants that want warmth, DTC, hospitality, editorial, premium B2B.
- **Avoid when:** dense data UI or small labels. Cream plus serif plus terracotta is already a known second-wave AI combination. [54]
- **Implement:** Serif for display (≥ 32 px) with a neutral sans for UI. Use a variable serif with `font-optical-sizing: auto`, `font-size: clamp(2.5rem, 4vw + 1rem, 6rem)`, `text-wrap: balance` on headings, `preload` on the display face, and use the new `size-adjust`/`ascent-override` metrics to limit CLS. Check stroke contrast at the smallest size. [66]
- **Sources:** [40], [41], [54], [66]

### web-kinetic-oversized-type — Oversized, kinetic display type ("type is the hero image")
- **Status:** mainstream
- **Momentum:** ↑
- **What:** Large, often condensed or cropped type replaces the hero photo. Muz.li's 2027 list puts it first. Motion is driven by variable axes and scroll.
- **Seen in:** Spotify Wrapped microsite, Apex Wheels "GO FAST." (Gold Front), Shopify Editions Spring '26, and portfolios such as Jasmine Gunarto and Arestov Design. [40][41][48][64]
- **Fits:** campaigns, launches, brand and portfolio sites, events.
- **Avoid when:** the headline must carry meaning in a narrow viewport. Avoid looping motion with no pause (WCAG 2.2.2). Never ship text as canvas or image.
- **Implement:** `@property --wght { syntax: '<number>'; inherits: true; initial-value: 400 }` with `font-variation-settings: 'wght' var(--wght)`. Stagger with `animation-delay: calc(sibling-index() * 30ms)`. Wrap in `prefers-reduced-motion: no-preference`. Use `text-box: trim-both cap alphabetic`. Chrome 150 `text-fit` is Chrome-only, so keep a `clamp()` fallback. [15][9][63]
- **Sources:** [40], [41], [48], [64], [15], [9], [63]

### web-anti-ai-craft-texture — Anti-AI craft: hand-made, texture, retro-digital
- **Status:** rising
- **Momentum:** ↑
- **What:** A pushback on slick generated visuals: illustration, mascots, hand marks, grain, collage, real photography. Muz.li's 2027 list adds "old pixels" (dithering, pixel fonts, scan lines) and "sites that play back" (games, toys). Muz.li scored its 2026 "retro and brutalism" bet as alive but niche.
- **Seen in:** Burberry Cross-Stitch campaign and Madalena Studio for Crucible [41]; Tidal Magazine [40]; Clipo, Maxima Therapy, Alkor, Unseen Studio's 2025 Wrapped, Lacoste Ace Breaker [64]; textured backgrounds on SaaS homepages [49].
- **Fits:** consumer brands, creative tools, culture and media, AI products that want to stand out.
- **Avoid when:** texture lowers text contrast or adds heavy raster payloads (LCP). Avoid it in task-heavy app UI. Pixel fonts hurt legibility at small sizes.
- **Implement:** Decorative layers only (`::before`, `pointer-events: none`). Tileable noise (SVG `feTurbulence` or ≤ 20 KB WebP) with `mix-blend-mode`. For dither, use a pre-rendered image or `image-rendering: pixelated`. Re-check contrast over the texture. Games and toys need keyboard and reduced-motion paths. [4]
- **Sources:** [41], [40], [49], [64], [4]

### web-warm-neutral-palettes — Warm neutrals with a single accent (dark stays)
- **Status:** rising
- **Momentum:** →
- **What:** Neutral bases stay warm and low-chroma (Linear's March 2026 refresh, Tailwind `mauve`/`olive`/`taupe`). Muz.li finds dark stays and colour is an accent, with blue gaining as a background, and it says "bold colour returns" did not happen in 2026. Pantone's 2027 pick, Aqua Splash, is a blue-green and WGSN's is Luminous Blue, so cooler accents on warm neutrals are the likely next step.
- **Seen in:** Linear [35]; Tailwind CSS palettes [38]; Little Bird [40]; Studio K95, Dave Holloway, Pear (dark with accent) [64].
- **Fits:** productivity SaaS, AI assistants, content sites, wellness.
- **Avoid when:** it is the only idea. Cream plus terracotta is a second-wave AI tell [54]. Going too warm looks muddy [35]. Pantone and WGSN picks come from fashion and have no web evidence yet, so do not rebrand on them [72][73].
- **Implement:** `--surface: oklch(97% 0.008 85)`, dark `oklch(19% 0.01 85)`, and one accent, e.g. `--accent: oklch(68% 0.12 200)` for an aqua-leaning action colour. Use `color-scheme: light dark` with `light-dark()` per token. [10]
- **Sources:** [35], [38], [40], [54], [64], [72], [73]

### web-oklch-token-systems — OKLCH-generated themes, relative colour & automatic contrast
- **Status:** mainstream
- **Momentum:** →
- **What:** Themes are generated from a few perceptual inputs. Linear builds themes from base, accent and contrast. Tailwind v4's palette is OKLCH. `contrast-color()` is Baseline (April 2026). Chrome 152 adds relative `alpha()` colours.
- **Seen in:** Linear [35]; Tailwind v4 [37]; Chrome DevRel guidance [15].
- **Fits:** anything with dark mode, user themes, white-labelling, data-viz scales.
- **Avoid when:** `contrast-color()` is used alone for tinted text (it returns only black or white). Clamp to the gamut and test.
- **Implement:** `--accent-hover: oklch(from var(--accent) calc(l - 0.06) c h)`, `--on-accent: contrast-color(var(--accent))`, `color-mix(in oklch, var(--accent) 14%, var(--surface))`, `--accent-ghost: alpha(from var(--accent) / 20%)` (Chrome 152 and Safari 27; fall back to `rgb(from ...)`). Verify WCAG pairs in CI. [5][6][12][71]
- **Sources:** [35], [37], [5], [6], [12], [15], [71]

### web-adaptive-dark-mode-readiness — Dark mode as a declared contract (Safari Adaptive Dark Mode)
- **Status:** emerging
- **Momentum:** new
- **What:** Safari 27.3 (2026-12-14) offers users Adaptive Dark Mode. It inverts luminosity and keeps hue, aims for 4.5:1 text contrast, darkens gradients, recolours SVG, and may invert simple black-and-white bitmap logos. It applies to pages that do not declare dark support and is hidden from page JavaScript. Michael Tsai's 2026-12-02 update quotes Craig Hockenberry saying it breaks older pages and cannot be tested in Safari Technology Preview.
- **Seen in:** Safari 27.3 on macOS, iOS and iPadOS [65][66][76]. No named sites reported yet.
- **Fits:** every public site. Marketing and content sites with light-only themes are most exposed.
- **Avoid when:** you treat it as a replacement for a real dark theme. Auto-inversion can break brand colours, photos in masks, `mix-blend-mode` and logos.
- **Implement:** Best: ship a real theme with `:root { color-scheme: light dark }` and `light-dark()` tokens, which leaves Safari's feature untouched. Otherwise opt out with `<meta name="color-scheme" content="light only">` or `color-scheme: light only` on `:root` or single elements. The `only` keyword arrived in a later 27.3 beta, so verify on the release build. Supply a dark logo via `<picture>` with `media="(prefers-color-scheme: dark)"`. Add Safari 27.3 dark to your visual-regression matrix. [65]
- **Sources:** [65], [66], [76]

### web-immersive-3d-webgpu — Cinematic real-time 3D storytelling (WebGL → WebGPU)
- **Status:** rising
- **Momentum:** →
- **What:** Scroll-sequenced 3D "films" (Three.js, GSAP, Lenis) anchor flagship launches, and WebGPU with WebGL fallback is starting to ship. Muz.li's 2027 list puts "objects you want to touch" (3D product shows) in its ten bets. Awwwards SOTM in 2026 still skews this way. Sep 2026 went to ERA Residence and Oct 2026 to EDOLUS, and I did not review either.
- **Seen in:** Oryzo AI by Lusion [43][45]; Cartier Watches & Wonders 2026 by Immersive Garden [48]; GQ × Audemars Piguet Extraordinary Lab [43]; Why Zero [46]; Jesko Jets and HyPrSpace Lift-off Challenge [64].
- **Fits:** luxury, automotive, product launches, campaign microsites.
- **Avoid when:** SaaS conversion pages or mid-range Android. Awwwards Dev accessibility sub-scores trail animation scores on these sites [44][45]. Don't hide core content in canvas.
- **Implement:** Keep the LCP element as HTML. Lazy-init 3D on idle or first interaction. Use Three.js `WebGPURenderer` with WebGL fallback. Use glTF with Draco/Meshopt. Gate quality with Chrome 152's CPU Performance API (tier hint) plus `prefers-reduced-motion` and a static poster. Keep a semantic HTML layer. [48][71]
- **Sources:** [43], [45], [46], [48], [64], [71]

### web-editorial-storytelling — Editorial, magazine-style long-form layouts
- **Status:** mainstream
- **Momentum:** →
- **What:** Reports, launches and brand pages designed like magazines with strong hierarchy and motion-paced chapters.
- **Seen in:** Ai in Design Report 2026 (SOTD 2026-08-26) [44]; Shopify "The Renaissance Edition" [43]; GQ × Audemars Piguet [47].
- **Fits:** annual reports, product "Editions", thought leadership, D2C.
- **Avoid when:** users need to scan or compare. Broadsheet cosplay on a SaaS brief is a second-wave AI tell [54].
- **Implement:** Grid with named lines and `subgrid`. 60–75ch measure with `text-wrap: pretty`. Sticky chapter nav with `scroll-margin-top`. `animation-timeline: view()` for data reveals. Chrome 154 `scroll-marker-group: tabs | links` can give chapter navs native semantics (Chrome only, progressive). Keep a real h1–h3 outline. [4][18][69]
- **Sources:** [44], [43], [47], [54], [4], [69]

### web-bento-feature-grids — Bento feature grids
- **Status:** peaking
- **Momentum:** →
- **What:** Varied-size card grids remain the default for 6–9 features on SaaS homepages. Overuse makes them generic.
- **Seen in:** Linear, Notion, Customer.io, Huly, Payhawk (SaaSFrame, 43 implementations). [51]
- **Fits:** feature-dense B2B SaaS, changelog highlights.
- **Avoid when:** content is linear or cells are identical stock cards. 2026 adoption and conversion stats are unsourced. [51]
- **Implement:** 3–4 columns → 2 → 1, a 2×2 hero cell for the #1 feature, 16–24 px gutters, `grid-auto-flow: dense`, container queries inside cards, real product UI, and hover limited to one or two properties. [51]
- **Sources:** [51], [49]

### web-css-native-motion — Native, declarative motion and programmable CSS
- **Status:** rising
- **Momentum:** ↑
- **What:** Scroll reveals, page transitions and entry/exit move from JS to CSS. Scroll-driven animations run in all engines. Safari 27.3 adds Threaded Animations, which can run an element's scroll-driven and time-based animations off the main thread. Safari 27.3 also adds `@function`, `if()`, `attr()` and `corner-shape`, so Chrome and Safari both support the emerging "programmable CSS" layer. Muz.li lists "motion moves into CSS" in its 2027 bets.
- **Seen in:** No verified production list. Award sites still mostly use GSAP/Lenis [48][46]. Demos at scroll-driven-animations.style [64].
- **Fits:** MPAs and marketing sites, content sites, e-commerce listing→detail, dashboards.
- **Avoid when:** motion carries meaning without a reduced-motion path, or scroll-jacking. Cross-document transitions are same-origin only. Firefox < 159 and Safari < 26 lack scroll timelines. `@function`/`if()` are not in Firefox (Firefox 162 ships only `random-item()`/`inherit()`/`ident()` behind flags).
- **Implement:** `@view-transition { navigation: auto; }` on both pages plus `view-transition-name`. `animation-timeline: view(); animation-range: entry 0% cover 50%;` inside `@supports (animation-timeline: view())`. `@starting-style { opacity: 0; translate: 0 8px }` with `transition-behavior: allow-discrete`. `linear()` easing for springs. Use `@supports (corner-shape: squircle)` before `corner-shape`. Wrap everything in `prefers-reduced-motion`. [16][15][10][18][66][70]
- **Sources:** [10], [11], [15], [16], [18], [64], [66], [70]

### web-prompt-first-hero — Prompt box as the landing-page hero
- **Status:** mainstream
- **Momentum:** →
- **What:** For AI builders and creation tools, a large prompt input with suggestion chips replaces headline plus two buttons.
- **Seen in:** Replit, Bolt, Figma Make. [57][58][59]
- **Fits:** generative tools, AI agents, research and developer tools.
- **Avoid when:** the product is not prompt-driven, or users cannot say what they want (NN/g's Qwen study found newcomers needed categorised entry points). [28]
- **Implement:** A real `<form>` with a visible `<label>` and a `<textarea>` using `field-sizing: content` and `max-block-size`. Chips are `<button type="button">` that insert text. Enter submits, Shift+Enter adds a newline. Defer auth until the first result. [7][28]
- **Sources:** [57], [58], [59], [28], [7]

### web-interactive-product-demos — Interactive demos & "Take a tour" CTAs
- **Status:** rising
- **Momentum:** →
- **What:** Homepages let visitors click through the real product. Navattic data: interactive-demo CTAs on 18% of ~5,000 B2B SaaS sites (12% in 2024), one vendor's data. [50]
- **Seen in:** Linear and Stripe (live product widgets) [49]; "Take a tour" is the top CTA among top demos [50].
- **Fits:** B2B SaaS, dev tools, PLG funnels.
- **Avoid when:** the demo is a screenshot slideshow, traps focus or autoplays sound.
- **Implement:** CTA above the fold. Open the demo in `<dialog>` via `<button command="show-modal" commandfor="demo">`. HTML captures, 5–8 guided steps, clear exit. Track completion. [50][1]
- **Sources:** [50], [49], [1]

### web-agent-oversight-ui — Agent oversight UI: previews, autonomy levels, status & undo
- **Status:** rising
- **Momentum:** →
- **What:** A control-and-transparency layer for agents that act: plan previews, autonomy levels, specific status, action logs with undo, escalation. NN/g calls trust a major design problem for 2026. Smashing's Dec 2026 pieces add decision-support patterns (evidence, assumptions, impacts, controls, rationales) for AI recommendations.
- **Seen in:** Linear [36][49]; Notion agents [49]; Figma agent [34]; Qwen agent per NN/g [28].
- **Fits:** SaaS automations, finance and ops tools, any feature that writes, sends, buys or deletes.
- **Avoid when:** confirmation fatigue on trivial reversible actions, or raw logs shown unsanitised. [30]
- **Implement:** Intent Preview card ("Proceed / Edit plan / Do it myself") for irreversible actions. Autonomy dial per task type. Status = verb + object + constraint via `role="status"`. Audit log with "Undo available for 15 minutes". Show totals before commit. [29][30][28][75]
- **Sources:** [29], [30], [26], [28], [34], [36], [49], [75]

### web-generative-ui-in-assistants — Generative UI & product UIs inside AI assistants
- **Status:** emerging
- **Momentum:** →
- **What:** Assistants render interactive UI. Google's generative UI composes pages per prompt. MCP Apps (launched 2026-01-26) lets products ship sandboxed HTML UIs inside Claude, ChatGPT, VS Code and Goose.
- **Seen in:** MCP Apps hosts [33]; Gemini dynamic view and AI Mode [32].
- **Fits:** SaaS with high-frequency lookups, commerce, maps and data.
- **Avoid when:** flows need heavy navigation. Google's own evaluation rated expert-designed sites above generative UI. [32]
- **Implement:** Compact, one-task cards with tokens compiled in. `_meta.ui.resourceUri` → `ui://` bundle in a sandboxed iframe, JSON-RPC over `postMessage`. Expect host theming and approval of UI-initiated tool calls. Prefer a component registry. [33][32]
- **Sources:** [32], [33], [31]

### web-agent-legible-sites — Agent-legible sites: semantic UI, WebMCP & AI-ready docs
- **Status:** emerging
- **Momentum:** ↑
- **What:** "User" no longer means only human (NN/g). Chrome opened the WebMCP origin trial in Chrome 149. Muz.li's 2027 list names "two readers: people and agents". Smashing (2026-12-08) reports on roughly 1,000 agent runs over design-system docs, with advice on making them AI-ready.
- **Seen in:** Wispr Flow (AI-summary buttons) [49]; Chrome WebMCP [20][21]; HUMAN.md by Briana May [64]. Webflow's report summary says 52% of marketing leaders plan to prioritise AI-search optimisation [56].
- **Fits:** e-commerce, booking, SaaS forms, documentation, design systems.
- **Avoid when:** the visit is the product or flows are regulated. WebMCP is not on a W3C standards track. [27][21]
- **Implement:** Semantic landmarks and headings, accessible names on all controls, `autocomplete` tokens, and `headingoffset` (Safari 27.3 and Firefox 162) so component headings stay correct. Expose actions via API/MCP. Pilot WebMCP behind the trial. Test with the accessibility tree. [27][20][21][66][68]
- **Sources:** [27], [20], [21], [49], [56], [64], [66], [75]

### web-calm-dense-saas-ui — Calm density in SaaS (Linear-style), keyboard-first
- **Status:** mainstream
- **Momentum:** →
- **What:** Pro tools stay dense but quiet: dimmed chrome, softer dividers, warm neutrals, ⌘K as the entry point.
- **Seen in:** Linear's March 2026 refresh [35]; GitHub command palette [55].
- **Fits:** productivity, dev tools, PM, CRM, admin consoles.
- **Avoid when:** novices need visible affordances. Meaningful separators still need 3:1 (1.4.11). Targets ≥ 24×24 px (2.5.8). [23]
- **Implement:** Surface steps (OKLCH L ±2–4%) in place of borders. ⌘K as `<dialog>` with APG combobox. Hover cards via `popover="hint"` (Chrome and Safari 27.3 only, so keep a click path). Toolbars use Chrome 150 `focusgroup` where present, else roving tabindex. [35][55][63][66]
- **Sources:** [35], [55], [23], [36], [63], [66]

## Fading — now looks dated
- **The first-wave "AI default" landing page** — indigo gradient blob, Inter everywhere, centred pill-badge hero, three emoji cards. [52][53][54]
- **Copy-paste bento grids** — the critique targets stock execution. [51]
- **Decade-long neo-grotesk "blanding"** — character type replaces it. [40]
- **Cool blue-gray neutrals and glaring pure white** — leaders moved warmer (Pantone's white of 2026 was divisive; the 2027 pick is coloured). [35][38][72]
- **Light-only sites with no dark theme** — Safari now darkens them unasked (for opted-in users), so a missing dark theme is both dated and risky. [65]
- **Purposeless glassmorphism and glow** — appears on lists of AI tells. [54]
- **Generic "Loading…" spinners and binary "failed" errors in AI features.** [30]
- **Chat as the only AI interface inside products.** [31][28]
- **JS scroll-listener animations and positioning libraries for simple overlays** — replaced by scroll-driven animations, popover and anchor positioning. [18][14][10][17]
- **Legacy `grid-template-rows: masonry` syntax** — removed in Firefox 159 in favour of `display: grid-lanes`. [18]

## Watchlist — verify next month
- Interop 2027 focus areas: proposals closed 2026-09-23 and the final list is expected early Feb 2027. Search on 2027-01-01 found no announcement. [60]
- Cross-document view transitions in Firefox: Firefox 162 notes describe `@view-transition`, but the page lists it under related changes and I could not confirm it first shipped in 162 (unverified). [68]
- `grid-lanes` (masonry): no engine confirmed shipping by default. Safari 27.3 notes do not mention it (checked). [18][66]
- Customizable `<select>`: Chrome 135+ and Safari 27 (27.3 fixes). Firefox still behind a flag as of last check. [12][66]
- `@function`, `if()`, `corner-shape`: Chrome and Safari 27.3. Firefox not shipping (experimental prefs only). Watch for Interop 2027 inclusion. [66][68]
- Safari Adaptive Dark Mode adoption and bug reports (Tsai notes breakage on older pages). Confirm `light only` behaviour on the final 27.3 build. [65][76]
- Chrome 155 (beta post 2026-09-16) lists `corner` shorthands, `margin-trim`, `symbols()` and JPEG XL decoding. Stable status confirmed only via search summary, so verify in release notes. Chrome 156 notes were not read. [70]
- Chrome 154 `frame-sizing: content-height` and `<meta name="responsive-embedded-sizing">` (responsive iframes, Chrome only) could affect embeds and widget vendors (early). [69]
- Firefox cadence looks like ~2 weeks (Firefox 160 on 2026-11-10, 162 on 2026-12-08), consistent with last month's note. No announcement seen. [67][68]
- Chrome 150 `focusgroup`, `text-fit`: Chrome-only. `background-clip: border-area` now in Chrome 150 and Firefox 162. [63][68]
- Safari 27 `<model>` element for 3D embeds (early). [12]
- WebMCP general availability timing (unverified). [21]
- A claim that Google lowered the INP "good" threshold to 150 ms (unverified; web.dev says 200 ms). [22]
- "Second-wave AI tells" (cream plus terracotta, broadsheet hairlines, mono microcopy) may become the next dated look (single source). [54]
- Retro "old pixels" and playful/game sites: single-source forecast from Muz.li, and it scored 2026 retro as niche (early). [64]
- Aqua Splash or Luminous Blue showing up in web brand palettes: none verified yet. [72][73]
- Carrefour's six-month accessibility deadline (~Dec 2026) outcome, EN 301 549 revision, US ADA Title II dates (2027-04-26 / 2028-04-26). [25][74]
- Awwwards Nov 2026 Site of the Month not located. Land-book, Lapa Ninja and SiteInspire still unreviewed (gap). Monotype 2026 Type Trends not located.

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
10. [Web Platform Status](https://webstatus.dev/) — Google / WebDX CG, 2026-10-18 (accessed; not re-checked)
11. [MDN browser-compat-data](https://github.com/mdn/browser-compat-data) — MDN / Open Web Docs, 2026-10-18 (accessed)
12. [WebKit Features for Safari 27.0](https://webkit.org/blog/18325/webkit-features-for-safari-27-0/) — WebKit, 2026-09-17
13. [Announcing Interop 2026](https://webkit.org/blog/17818/announcing-interop-2026/) — WebKit, 2026-02-12
14. [Launching Interop 2026](https://hacks.mozilla.org/2026/02/launching-interop-2026/) — Mozilla Hacks, 2026-02-12
15. [What's new in web UI (Google I/O 2026)](https://developer.chrome.com/blog/new-in-web-ui-io26) — Chrome for Developers, 2026-07-01
16. [Cross-document view transitions for multi-page applications](https://developer.chrome.com/docs/web-platform/view-transitions/cross-document) — Chrome for Developers, 2024-04-14 (last updated)
17. [Firefox 147 release notes for developers](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/147) — MDN, 2026-01-13
18. [Firefox 159 release notes for developers](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/159) — MDN, 2026-10-27
19. [WebKit Features in Safari 26.0](https://webkit.org/blog/17333/webkit-features-in-safari-26-0/) — WebKit, 2025-09-15
20. [WebMCP is available for early preview](https://developer.chrome.com/blog/webmcp-epp) — Chrome for Developers, 2026-02-10
21. [WebMCP origin trial (Chrome 149)](https://developer.chrome.com/blog/ai-webmcp-origin-trial) — Chrome for Developers, 2026-06-09
22. [Interaction to Next Paint (INP)](https://web.dev/articles/inp) — web.dev, 2025-09-02 (last updated)
23. [What's New in WCAG 2.2](https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/) — W3C WAI, 2023-10-05
24. [WCAG 3 Introduction](https://www.w3.org/WAI/standards-guidelines/wcag/wcag3-intro/) — W3C WAI, 2026-09-25 (updated)
25. [EAA compliance in 2026: how enforcement has evolved and what to expect next](https://www.levelaccess.com/blog/eaa-compliance-in-2026-how-enforcement-has-evolved-and-what-to-expect-next/) — Level Access, 2026-06-19
26. [State of UX 2026: Design Deeper to Differentiate](https://www.nngroup.com/articles/state-of-ux-2026/) — Nielsen Norman Group, 2026-01-16
27. [AI Agents as Users](https://www.nngroup.com/articles/ai-agents-as-users/) — Nielsen Norman Group, 2026-04-10
28. [Designing AI Agents: 4 Lessons from China's Qwen Agent](https://www.nngroup.com/articles/designing-ai-agents/) — Nielsen Norman Group, 2026-05-08
29. [Designing For Agentic AI: Practical UX Patterns For Control, Consent, And Accountability](https://www.smashingmagazine.com/2026/02/designing-agentic-ai-practical-ux-patterns/) — Smashing Magazine, 2026-02-11
30. [Practical Interface Patterns For AI Transparency (Part 2)](https://www.smashingmagazine.com/2026/05/practical-interface-patterns-ai-transparency/) — Smashing Magazine, 2026-05-13
31. [Design Patterns For AI Interfaces](https://www.smashingmagazine.com/2025/07/design-patterns-ai-interfaces/) — Smashing Magazine, 2025-07-14
32. [Generative UI](https://research.google/blog/generative-ui-a-rich-custom-visual-interactive-user-experience-for-any-prompt/) — Google Research, 2025-11-18
33. [MCP Apps are here](https://workos.com/blog/2026-01-27-mcp-apps) — WorkOS, 2026-01-27
34. [Config 2026 recap](https://www.figma.com/blog/config-2026-recap/) — Figma, 2026-06-24
35. [Behind the latest design refresh](https://linear.app/now/behind-the-latest-design-refresh) — Linear, 2026-03-12
36. [Linear homepage](https://linear.app/) — Linear, 2026-10-18 (accessed)
37. [Tailwind CSS v4.0](https://tailwindcss.com/blog/tailwindcss-v4) — Tailwind Labs, 2025-01-22
38. [Tailwind CSS v4.3](https://tailwindcss.com/blog/tailwindcss-v4-3) — Tailwind Labs, 2026-05-08
39. [Pantone names its 2026 Color of the Year: Cloud Dancer](https://www.nbcnews.com/pop-culture/pop-culture-news/pantone-names-2026-color-year-rcna247366) — NBC News, 2025-12-04
40. [Top typography trends for 2026](https://www.creativebloq.com/design/fonts-typography/breaking-rules-and-bringing-joy-top-typography-trends-for-2026) — Creative Bloq, 2025-12-28
41. [Big graphic design trends for 2026](https://www.creativebloq.com/design/graphic-design/texture-warmth-and-tactile-rebellion-the-big-graphic-design-trends-for-2026) — Creative Bloq, 2025-12-23
42. [Annual Awards — Winners (2025)](https://www.awwwards.com/annual-awards/winners) — Awwwards, 2026-10-18 (accessed)
43. [Sites of the Month](https://www.awwwards.com/websites/sites_of_the_month/) — Awwwards, 2026-11-01 (accessed)
44. [Ai in Design Report 2026 — Site of the Day](https://www.awwwards.com/sites/ai-in-design-report-2026) — Awwwards, 2026-08-26
45. [Oryzo AI — Site of the Day](https://www.awwwards.com/sites/oryzo-ai) — Awwwards, 2026-04-13
46. [Why Zero — Site of the Day](https://www.awwwards.com/sites/why-zero) — Awwwards, 2026-09-07
47. [Awwwards Blog](https://www.awwwards.com/blog/) — Awwwards, 2026-10-18 (accessed)
48. [8 Best Three.js Websites of 2026](https://www.utsubo.com/blog/best-threejs-websites-2026) — Utsubo, 2026-09-24 (updated)
49. [Deep: Homepage UX Explored](https://departmentofproduct.substack.com/p/deep-homepage-ux-explored) — Department of Product, 2026-03-09
50. [State of the Interactive Product Demo 2026](https://www.navattic.com/report/state-of-the-interactive-product-demo-2026) — Navattic, 2026-10-18 (accessed)
51. [Designing Bento Grids That Actually Work](https://www.saasframe.io/blog/designing-bento-grids-that-actually-work-a-2026-practical-guide) — SaaSFrame, 2026-10-18 (accessed)
52. [How to fix a generic AI landing page](https://superdesign.dev/blog/fix-generic-ai-landing-page) — SuperDesign, 2026-07-13
53. [Why Your AI Keeps Building the Same Purple Gradient Website](https://prg.sh/ramblings/Why-Your-AI-Keeps-Building-the-Same-Purple-Gradient-Website) — prg.sh, 2025-10-26
54. [How to Fix AI Slop in Web Design, Tell by Tell](https://capitalandcompute.net/blog/fix-ai-slop-design/) — Capital & Compute, 2026-09-25
55. [Pausing the deprecation of GitHub Command Palette](https://github.blog/changelog/2025-07-16-upcoming-deprecation-of-github-command-palette-feature-preview) — GitHub, 2025-07-16
56. [The 2026 State of the Website](https://webflow.com/resources/reports/2026-state-of-the-website) — Webflow / Vanson Bourne, 2026-10-18 (accessed)
57. [Bolt homepage](https://bolt.new/) — StackBlitz, 2026-10-18 (accessed)
58. [Replit homepage](https://replit.com/) — Replit, 2026-10-18 (accessed)
59. [Figma Make](https://www.figma.com/make/) — Figma, 2026-10-18 (accessed)
60. [Submit your ideas for Interop 2027](https://webkit.org/blog/18283/submit-your-ideas-for-interop-2027/) — WebKit, 2026-09-03
61. [Recent — Design Inspiration](https://recent.design/) — Recent, 2026-10-18 (accessed)
62. [Firefox release calendar](https://whattrainisitnow.com/) — Mozilla Release Management, 2026-10-18 (accessed)
63. [New in Chrome 150](https://developer.chrome.com/blog/new-in-chrome-150) — Chrome for Developers, 2026-06-30
64. [Web design trends 2027: 10 bets, and how last year's did](https://muz.li/blog/web-design-trends-2027/) — Muzli (Petras Baukys), 2026-12-30
65. [Introducing Adaptive Dark Mode](https://webkit.org/blog/18541/introducing-adaptive-dark-mode/) — WebKit, 2026-11-03
66. [WebKit Features for Safari 27.3](https://webkit.org/blog/18661/webkit-features-for-safari-27-3/) — WebKit, 2026-12-14
67. [Firefox 160 release notes for developers](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/160) — MDN, 2026-11-10
68. [Firefox 162 release notes for developers](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/162) — MDN, 2026-12-08
69. [New in Chrome 154](https://developer.chrome.com/blog/new-in-chrome-154) — Chrome for Developers, 2026-09-22
70. [Chrome 155 beta](https://developer.chrome.com/blog/chrome-155-beta) — Chrome for Developers, 2026-09-16
71. [New in Chrome 152](https://developer.chrome.com/blog/new-in-chrome-152) — Chrome for Developers, 2026-08-25
72. [What is Pantone's Color of the Year 2027? Meet Aqua Splash](https://fashionunited.com/news/fashion/what-is-pantones-color-of-the-year-2027-meet-aqua-splash/2026120176035) — FashionUnited, 2026-12-01
73. [WGSN and Coloro reveal Colour of the Year 2027, Luminous Blue](https://www.wgsn.com/en/wgsn/press/press-releases/wgsn-and-coloro-reveal-colour-year-2027-luminous-blue-and-s-s-27-key) — WGSN, 2025-04-29
74. [Extension of compliance dates for accessibility of web information and services (ADA Title II)](https://www.federalregister.gov/documents/2026/04/20/2026-07663/extension-of-compliance-dates-for-nondiscrimination-on-the-basis-of-disability-accessibility-of-web) — Federal Register (DOJ), 2026-04-20
75. [Smashing Newsletter Issue #590 (Dec 2026 AI and accessibility articles)](https://www.smashingmagazine.com/the-smashing-newsletter/smashing-newsletter-issue-590/) — Smashing Magazine, 2026-12-22
76. [Safari 27.3: Adaptive Dark Mode](https://mjtsai.com/blog/2026/11/04/safari-27-3-adaptive-dark-mode/) — Michael Tsai (with updates to 2026-12-02), 2026-11-04
