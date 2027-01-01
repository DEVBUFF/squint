---
period: 2027-01
researched_at: 2027-01-01
---

# Design trends digest · January 2027

## The month in five lines
- Platform vendors are converging on "declare your intent": Safari 27.3 Adaptive Dark Mode, Play's adaptive quality tiers and Apple's iOS 27 SDK deadline all reward apps that state their support for dark mode, large screens and new SDKs.
- Programmable, native CSS is now cross-engine (Safari 27.3 `@function`, `if()`, `corner-shape`; Firefox 162 additions), so motion and theming need fewer libraries.
- Apple and Google keep moving chrome controls to the bottom and brand colour into content (Apple Music's black-and-white icon, Calendar's bottom buttons, Translate's fixed accent).
- Material 3 Expressive is stable in Compose (1.13 / M3 1.5.0) and Google's own apps are migrating.
- Branding: 2026 closed as the year "the logo took a back seat". Type, motion, sound and voice carry identity, and "human-made" proof matters because AI can fake handmade.

## What changed since last month
**Web**
- new: `web-adaptive-dark-mode-readiness`
- ↑: `web-css-native-motion`, `web-anti-ai-craft-texture`, `web-agent-legible-sites`, `web-kinetic-oversized-type`

**iOS**
- ↑: `ios-brand-in-content-layer`, `ios-toolbar-priority-overflow`, `ios-siri-ai-app-schemas`, `ios-bottom-trailing-prominent-slot`, `ios-resizable-foldable-layouts`
- Corrected: iOS 27.2 and 27.3 have shipped. The April 2027 iOS 27 SDK requirement is confirmed (month only).

**Android**
- new: `and-expressive-input-controls`
- ↑: `and-m3-expressive-components`, `and-emphasized-type-flex`, `and-adaptive-multipane-layouts`, `and-agentic-generative-ui`, `and-system-blur-translucency`
- Corrected: QPR2 is already stable. Android 18 Beta 1 is out.

**Branding**
- new: `brand-logo-back-seat`
- ↑: `brand-custom-type-families`, `brand-motion-sound-native`, `brand-proof-of-human`
- Resolved: Pantone 2027 is Aqua Splash.

See each platform file for Fading items.

## Cross-platform themes
- **Brand beyond chrome:** `ios-brand-in-content-layer`, `and-shape-morphing`, `brand-logo-back-seat`.
- **Human craft versus AI sameness:** `web-anti-ai-craft-texture`, `brand-proof-of-human`, `brand-tactile-imperfect`.
- **Agents as users and UI:** `web-agent-legible-sites`, `ios-siri-ai-app-schemas`, `and-agentic-generative-ui`, `brand-system-as-code`.
- **Adaptive and foldable layouts:** `ios-resizable-foldable-layouts`, `and-adaptive-multipane-layouts`.
- **Native motion and blur:** `web-css-native-motion`, `ios-purposeful-morph-motion`, `and-spring-motion-physics`, `and-system-blur-translucency`.

## Safe bets vs. risky bets
**Safe:** declare `color-scheme` and test Adaptive Dark Mode; use native platform components; adaptive multi-pane layouts; CSS-first motion with reduced-motion fallbacks; a multi-mode logo and icon kit.
**Risky:** prompt-box heroes and AI gradient or glow (generic); cutting-edge CSS without `@supports` fallbacks (Firefox lags); retro or pixel looks, which are already widening and can turn into a costume; over-polished "handmade" that AI can mimic.

## Positioning & branding signals
- Kantar: brands must be distinct to both human and machine audiences. 75% of marketers plan more spend on visibility in AI answers, so write plainly what you do and for whom.
- Evolve-don't-erase is still the default, but critics call 2026 over-cautious. A point of view is the differentiator.
- Visa's template (keep the wordmark, add a standalone glyph and custom type) is the current model for small-screen identity.
- Pantone Aqua Splash and WGSN Luminous Blue are fashion mood signals, not web evidence.

## Caveats
Unverified: the exact April 2027 iOS SDK day, the API 37 date (Play blog only), and the Apple Music icon in stable 27.2 (secondary source).
