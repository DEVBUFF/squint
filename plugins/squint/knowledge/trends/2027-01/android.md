---
platform: android
period: 2027-01
researched_at: 2027-01-01
previous: 2026-11
sources: 90
---

# Android — UI/UX trends · January 2027

## TL;DR
- Compose 1.13 (BOM 2026.11.01) and Material3 1.5.0 are stable since 2026-11-18. Expressive components, `ToggleButtons`, `WavyProgressIndicators`, `TimePickers`, Progressive Blur, Grid/FlexBox and `PolygonShape` are now safe to ship. It needs Kotlin 2.2 and compileSdk 37.1. [75][87]
- Play made adaptive a gate. From April 2027, apps must meet Tier 3 adaptive quality on foldables and upload foldable screenshots. Games follow in August 2027, and so does the API 37 target. Budget the work now. [76][77]
- Android 17 QPR2 shipped to Pixels on 2026-11-10. Android 18 Beta 1 arrived 2026-12-04 (API 38). Platform Stability is targeted for February, and the release is planned for Q2 2027. [78][85]
- Memory is now a UX and Play-ranking issue. Android vitals gets memory and bitmap thresholds in February 2027, and Android 18 adds soft limits for background services. [78][79]
- Google's own apps keep migrating to M3 Expressive (Gmail settings, Meet, Translate, 2026-12). Translate dropped Dynamic Color for a fixed blue accent, so brand-over-dynamic is a live choice. [82][83]
- Agentic UI moved forward. The A2UI Compose renderer is at `material3-a2ui:1.0.0-alpha02`, and Android Studio Rabbit 3 ships agent-driven Views-to-Compose migration. [75][80]
- Compose Material 2, `ConstraintLayout`/`MotionLayout` for Compose and value-based `BasicTextField` are deprecated. [75]

## Platform baseline (expected now, not a trend)
- **Target SDK 36 (Android 16)** — Since 2026-08-31, new apps and updates must target API 36 (Wear OS and Automotive API 35; TV and XR API 34). The extension ended 2026-11-01. Google Play's 2026-11-18 post sets **August 2027** as the date for targeting API 37; the target-sdk page did not list this when fetched. [50][76]
- **Edge-to-edge, no opt-out** — From API 36, `windowOptOutEdgeToEdgeEnforcement` is disabled. Draw behind the system bars, handle insets yourself, and give scrolling content transparent bars. [17]
- **Predictive back on by default** — For targetSdk 36, back-to-home, cross-task and cross-activity animations are on. `onBackPressed` is not called. Use the AndroidX back APIs: Navigation 3 `NavigationBackHandler`, and `DeferredTransition` (stable in Compose 1.13). [17][25][75]
- **Large-screen resizability** — Android 16 ignores `screenOrientation`, `resizeableActivity=false`, aspect-ratio limits and `setRequestedOrientation()` on sw≥600dp. For API 37 targets the opt-out (`PROPERTY_COMPAT_ALLOW_RESTRICTED_RESIZABILITY`) is gone; games are exempt from that platform rule but not from Play's Tier 3 for games (Aug 2027). [17][15][18][77]
- **Android 17 (API 37) is stable** — Shipped to Pixels 2026-06-16. QPR1 arrived in September. QPR2 (SDK 37.2) arrived 2026-11-10 and reached AOSP on 2026-12-03, with App Memory Budgets (`MemoryBudgetManager`). Activities are no longer recreated for keyboard, navigation, touchscreen or color-mode config changes. [14][49][85][86][78]
- **Android 18 (API 38) Beta 1** — 2026-12-04, with biweekly betas and Platform Stability targeted for February. It is the annual major SDK and carries the planned app-breaking changes (Q2 2027). Notable for UI: the lock-free `MessageQueue` applies to every app, so reflection on `mMessages` returns null. Implicit URI grants on `ACTION_SEND`/`ACTION_IMAGE_CAPTURE` stop for API 38 targets, and OEMs can customize the default system font. Don't hardcode Roboto metrics or fixed heights. [78]
- **Compose-first stack** — Stable: Compose UI/Foundation 1.13.1 (2026-12-02), material3 1.5.0 (2026-11-18), BOM 2026.11.01. Next: Compose 1.14 alpha03 and material3 1.6.0-alpha03 (2026-12-16). Over 72% of the top 1,000 apps use Compose in production, and Views are in maintenance mode. Android Studio Rabbit 3 has agent-assisted Views-to-Compose migration. [75][84][80]
- **Permissionless system pickers** — Use the photo picker (Android 18 adds an inline camera tile and tab control to the embedded picker), the contact picker (`ACTION_PICK_CONTACTS`), the system location button and the EyeDropper. For contact writes, use `ACTION_INSERT`/`ACTION_EDIT`; `WRITE_CONTACTS` is being narrowed. [14][70][78]
- **Dynamic color + themed icons** — Since Android 16 QPR2 the launcher auto-tints icons that lack a monochrome layer. Ship a deliberate monochrome adaptive-icon layer and test both dynamic and brand schemes. [45]
- **Play Billing Library 8+** — Required for new apps and updates since 2026-08-31. The latest seen is 9.1.0 (2026-06-18). [51]
- **Adaptive app quality tiers** — Tier 3 (ready) becomes mandatory on foldables in April 2027. Tier 2/1 earn Play badging and merchandising. Foldable listings need 3 foldable screenshots plus 2 phone screenshots (games: 3 plus 1). [76][77][26]
- **Android vitals memory thresholds (Feb 2027)** — Play will apply thresholds for memory (anonymous RSS + swap), background/cached bitmap memory and DEX optimization. Decode bitmaps to display size. Widget `RemoteViews` bitmaps are capped on API 37. [78][79][15]
- **Wear OS 7 and Android XR (brief)** — Wear OS 7 is based on Android 17. Tiles become Wear Widgets. Jetpack XR core libraries are stable, and there are 200+ Made for XR apps. Build for XR only with a spatial use case. [62][69][88]

## Trends

### and-m3-expressive-components — Material 3 Expressive component set
- **Status:** mainstream
- **Momentum:** ↑
- **What:** Material3 1.5.0 went stable on 2026-11-18. Almost every new expressive component graduated, and experimental annotations dropped from 120 to 58. Google's apps keep migrating: Gmail settings (six icon-led groups, 2026-12-30), Meet settings, and Translate (floating bottom bar, 2026-12-01).
- **Seen in:** Gmail settings (2026.12.07+), Google Translate 10.44 (floating bottom bar), Google Drive, Pixel Now Playing, Phone by Google, Google Tasks widget.
- **Fits:** Consumer and productivity apps that want to feel native on Pixel; any app starting a redesign now.
- **Avoid when:** Your brand is strongly non-Material (luxury, games). Floating toolbars hurt on small screens, so keep them to a few actions. Moving to 1.5.0 needs Kotlin 2.2 and compileSdk 37.1.
- **Implement:**
  - Theme: `MaterialExpressiveTheme(colorScheme = expressiveLightColorScheme(), motionScheme = MotionScheme.expressive())`.
  - Components: `ButtonGroup`, `SplitButton`, `FloatingActionButtonMenu`, `HorizontalFloatingToolbar`, `FlexibleBottomAppBar`, `ShortNavigationBar`, `WideNavigationRail`, `ToggleButtons`, `WavyProgressIndicators`.
  - Carousel: `maxItemWidth` was renamed `preferredItemWidth`.
  - `Slider`/`RangeSlider` now use `SliderState`; add the `material3-ripple` artifact for inset focus rings.
  - Views: MDC-Android 1.14.0 has Expressive themes for 11 components.
  - Compose Material 2 is deprecated; migrate to M3.
- **Sources:** [2], [3], [75], [87], [82], [83], [46], [47], [48]

### and-expressive-input-controls — Scrolling pickers and expressive inputs
- **Status:** emerging
- **Momentum:** new
- **What:** Material added a scrolling time picker (inline, vertical scroll with a keyboard-icon switch to text input) and scroll fields for units such as distance, weight and temperature. The dial and input pickers got higher contrast and expressive AM/PM toggles. Compose 1.13 moves text fields to the state-based model.
- **Seen in:** Material 3 Expressive guidance (2026-11-17). Named product adopters are not verified.
- **Fits:** Alarms, scheduling, health and fitness logging, and forms with bounded numeric values.
- **Avoid when:** Precise or long-range entry (use the text-input picker). Scroll pickers inside scrolling pages can cause gesture conflicts.
- **Implement:**
  - `TimePicker`, and `TimeInput` for the keyboard variant, from material3 1.5.0. Check the release notes for the name of the scroll variant before adopting it (unverified).
  - State-based `TextField`/`OutlinedTextField` with `TextFieldState`; replace `VisualTransformation` with `InputTransformation`/`OutputTransformation`.
  - Keep a visible keyboard fallback and announce the value changes for TalkBack.
- **Sources:** [81], [75]

### and-spring-motion-physics — Spring-based motion schemes
- **Status:** rising
- **Momentum:** →
- **What:** Material's motion physics replaces easing+duration with springs. One scheme (expressive or standard) is set at theme level; components read spatial and effects tokens in three speeds. Expressive overshoots; standard settles with minimal bounce. Compose 1.13 also stabilizes `DeferredTransition` and adds `CapturedAnimatedVisibility`, so exit animations no longer need the old state kept alive.
- **Seen in:** Pixel system UI on Android 17 QPR1/QPR2, Material 3 Compose components (bottom sheets follow `motionScheme` during drag), Wear OS physics-based motion.
- **Fits:** Gesture-heavy UIs, hero transitions, toggles, sheets. Expressive suits consumer apps; standard suits utilitarian and enterprise apps.
- **Avoid when:** Dense data tools where bounce reads as imprecision. Always honor the system "remove animations" setting, and don't overshoot opacity or color (use effects springs).
- **Implement:**
  - Read springs from `MaterialTheme.motionScheme`: `fastSpatialSpec()`, `defaultSpatialSpec()`, `slowSpatialSpec()` and the `*EffectsSpec()` variants.
  - Expressive spatial: fast 0.6/800, default 0.8/380, slow 0.8/200 (damping/stiffness). Effects: damping 1.0 with stiffness 3800/1600/800.
  - Standard spatial: damping 0.9 with stiffness 1400/700/300.
  - Spatial springs drive position, size, rotation and corner radius; effects springs drive color and opacity.
  - `CapturedAnimatedVisibility` for detail panes whose state is cleared on close (about 7–8% faster frames on exit per Google, but keep `AnimatedVisibility` when children use `animateEnterExit()`).
- **Sources:** [4], [5], [3], [75], [49]

### and-shape-morphing — Shape-led identity and shape morphing
- **Status:** rising
- **Momentum:** →
- **What:** M3E added a 35-shape library, built-in shape morphing and larger corner tokens. Shape carries identity and morphs to communicate state. Compose 1.13 brings polygon shapes and morphing into `foundation`, with no `graphics-shapes` dependency needed. Material warns against abstract shapes without meaning.
- **Seen in:** Google Workspace icons (each app gets its own shape), Google Tasks widget (pill-shaped add button), Google Drive, Gemini (circle-based shape language).
- **Fits:** Selected and pressed states, avatars and media thumbnails, loading moments, empty states, brand moments.
- **Avoid when:** Shapes would carry meaning on their own (accessibility); dense lists; low-end devices animating many morphs at once.
- **Implement:**
  - `PolygonShape.circle()`/`PolygonShape.star(numPoints, innerRadiusRatio, outerRounding = CornerRounding.fraction(0.5f))` with `Modifier.clip(shape)`.
  - `MorphPolygonShape(start, end, progress = { progress })`; the progress lambda is read at draw time, so there is no recomposition.
  - `MaterialShapes.*` (e.g. `Cookie9Sided`) for Material's own set.
  - Corner tokens: large-increased 20dp, extra-large-increased 32dp, extra-extra-large 48dp, "full" for pills.
- **Sources:** [6], [75], [3], [43], [46], [42]

### and-emphasized-type-flex — Emphasized type scale and variable type
- **Status:** rising
- **Momentum:** ↑
- **What:** The M3 type scale has 30 styles (15 baseline, 15 emphasized). Material3 1.5.0 is stable, so the emphasized styles are usable without a beta dependency. Compose 1.13 adds `LineHeightStyle.Mode.PerLine` for tall scripts and merge overloads on `FontVariation.Settings`. Android 18 lets OEMs swap the default system font.
- **Seen in:** Google Clock 9.0 (large timer and stopwatch digits), Gemini app (large centered greeting).
- **Fits:** Hero numbers (timers, prices, scores), onboarding headlines, empty states, editorial content.
- **Avoid when:** Body copy and long lists; emphasis everywhere kills hierarchy. Fixed-height containers break with OEM system fonts and tall scripts (Thai, Burmese, Khmer).
- **Implement:**
  - `MaterialTheme.typography.displayLargeEmphasized` and siblings (verify the exact names against 1.5.0).
  - `LineHeightStyle(mode = LineHeightStyle.Mode.PerLine)` for multilingual text.
  - `val bold = base.merge(FontVariation.weight(700))` with Google Sans Flex from Google Fonts.
  - Views: MDC 1.14.0 ships the emphasized scale.
- **Sources:** [7], [2], [75], [87], [78], [67]

### and-segmented-lists-contained-search — Segmented lists, vibrant menus, contained search
- **Status:** rising
- **Momentum:** →
- **What:** Lists come in standard or segmented (grouped, gapped) styles with better selection. Vertical menus get vibrant color, gaps and submenus. Search defaults to a persistent filled "contained" container and a search app bar. Gmail's new settings use grouped, icon-led categories.
- **Seen in:** Google Drive (search app bar), Pixel Now Playing, Gemini settings, Gmail settings.
- **Fits:** Settings, inboxes, file browsers, catalogs, any search-first app.
- **Avoid when:** Very long, uniform data tables; segmented cards waste vertical space. Don't put gaps in scrollable menus.
- **Implement:**
  - Lists: expressive `ListItem`, segmented list items.
  - Search: `SearchBar` with `SearchBarState`, `ExpandedFullScreenContainedSearchBar`, `ExpandedDockedSearchBarWithGap`.
  - Menus: `SelectableDropdownMenuItem`, `CheckableDropdownMenuItem`.
  - Search spec: 8dp vertical padding, 8dp gaps, 24dp horizontal margins (12dp when focused).
- **Sources:** [1], [13], [8], [3], [82], [41]

### and-adaptive-multipane-layouts — Adaptive-by-default multi-pane layouts
- **Status:** mainstream
- **Momentum:** ↑
- **What:** Five breakpoints: compact <600dp, medium 600–839, expanded 840–1199, large 1200–1599, extra-large ≥1600. It is now an enforced requirement: Play demands Tier 3 on foldables from April 2027 (fill the display, no letterbox, preserve state across rotate/fold/resize, multi-window) and dedicated foldable screenshots. Apps that fail can't publish or update. Compose 1.13 stabilizes Grid and FlexBox.
- **Seen in:** Notability, Samsung Galaxy Z Fold8, Google Pixel 11 Pro Fold, Angry Birds 2 (Google's games example), Gossip Harbor.
- **Fits:** Every app with content hierarchy (list-detail, feed + supporting pane), commerce, media, productivity, games.
- **Avoid when:** Never skip it. Don't stretch phone UI edge to edge; set max content widths.
- **Implement:**
  - Navigation: `NavigationSuiteScaffold`; Navigation 3 `NavDisplay` with `rememberListDetailSceneStrategy()`/`rememberSupportingPaneSceneStrategy()`.
  - Layout: `FlexBox` (with `maxItemsInEachLine`) replaces `FlowRow`/`FlowColumn` for new code; `Grid` for 2D layouts; `mediaQuery {}` for posture (`UiMediaScope.Posture.Tabletop`).
  - Test on the 1:1 and 4:3 foldable emulators; they also produce compliant Play screenshots.
  - Tier 3: no `screenOrientation` locks, save scroll/input/playback state across config changes.
  - Use the Compose adaptive skill in the Android CLI or Studio.
- **Sources:** [9], [18], [24], [25], [22], [75], [76], [77], [26], [29]

### and-desktop-class-windowing — Desktop-class Android (Googlebook, windowing, pointer UX)
- **Status:** emerging
- **Momentum:** →
- **What:** Googlebook laptops run Android; phones get desktop windowing and connected displays. Android 18 Beta 1 keeps refining desktop windowing (rotation repositions freeform windows and preserves tiled splits; new HID contextual-assistance keycodes). Tier 2 adaptive covers keyboard, mouse, trackpad and stylus basics.
- **Seen in:** Googlebook (HP, Dell, Lenovo, Acer, Asus), Notability, Pixel desktop windowing.
- **Fits:** Productivity, creative, communication, education and finance apps.
- **Avoid when:** One-thumb, glance-only utilities. Tier 3 is still the floor.
- **Implement:**
  - Pointer: hover states, `PointerIcon`, tooltips, right-click menus. Trackpad reports as `PointerType.Mouse`.
  - Keyboard shortcuts via the Keyboard Shortcuts Helper; handle unknown keycodes gracefully.
  - Multi-instance, drag and drop between windows, and state restoration on window resize.
  - Continue On: `setHandoffEnabled(true, null)` plus `onHandoffActivityDataRequested()`.
- **Sources:** [27], [18], [14], [78], [76], [66]

### and-live-updates-status-chips — Live Updates and status-bar chips
- **Status:** rising
- **Momentum:** →
- **What:** Promoted ongoing notifications that pin to the top of the shade, lock screen and AOD with a status-bar chip, for user-initiated, time-bound journeys. Android 17 adds MetricStyle (up to 3 metrics); Wear OS 7 shows them on the watch. No new platform changes found this period.
- **Seen in:** Google Clock 9.0 (timer and stopwatch chip), Wear OS 7 / Pixel Watch 5.
- **Fits:** Rideshare, food delivery, navigation, fitness sessions, timers, travel, calls.
- **Avoid when:** Ads, promos, chat, package tracking or shortcuts; Google disallows these. Never repost after dismissal.
- **Implement:**
  - Declare `POST_PROMOTED_NOTIFICATIONS`; `NotificationCompat.Builder.setRequestPromotedOngoing(true)`, `setOngoing(true)`, set a content title.
  - Not allowed: custom `RemoteViews`, `setColorized(true)`, group summaries.
  - `setShortCriticalText` (under 7 characters fits; chip max width 96dp).
  - `Notification.ProgressStyle`; `MetricStyle` (3 metrics, 3 actions).
  - Check `canPostPromotedNotifications()`.
- **Sources:** [30], [31], [32], [33], [62], [16]

### and-glanceable-widgets-everywhere — Widgets as a retention surface
- **Status:** rising
- **Momentum:** →
- **What:** Widgets are a growth lever with one Compose-based model across phone, Wear and car. Generated previews, dynamic-color backgrounds and interactive content replace static tiles. Glance Wear (1.0.0-alpha25) and Glance Adaptive (1.0.0-alpha06) are still alpha as of 2026-12-16; core Glance 1.2.0 is stable.
- **Seen in:** Gratitude (25% higher retention for widget users), Google Tasks (M3E widget), Pixel VIP widget.
- **Fits:** Habit, wellness, productivity, finance-at-a-glance, weather, media, travel.
- **Avoid when:** You can't keep data fresh, or bitmaps would break the API 37 RemoteViews memory cap.
- **Implement:**
  - Glance 1.2.0; RemoteCompose for animated widgets.
  - `SizeMode.Exact`; generated previews via `GlanceAppWidget.providePreview` + `GlanceAppWidgetManager.setWidgetPreview`.
  - `requestPinGlanceAppWidget(previewSize = …)` from a contextual moment.
  - `GlanceTheme` for dynamic color.
- **Sources:** [35], [36], [37], [34], [84], [15]

### and-ai-gradient-glow — Gradient and glow as the AI signifier
- **Status:** mainstream
- **Momentum:** →
- **What:** Google's AI language is soft, directional gradients with a sharp leading edge, pulsing during processing, plus circles and a pill prompt box. It spread from Gemini to the Workspace icons in 2026, and Translate's Live tab now uses the Gemini spark icon.
- **Seen in:** Gemini app, Gmail, Drive and Calendar icons, Google Translate (Live tab), Google Design's Gemini illustration system.
- **Fits:** AI entry points, assistant and voice states, "thinking" indicators.
- **Avoid when:** Non-AI features (dilutes the signal) and long loops on low-end devices. Offer a static fallback; keep contrast WCAG-safe. It is close to cliché, so use your own palette.
- **Implement:**
  - `Brush.linearGradient`/`radialGradient`/`sweepGradient`, animated via `rememberInfiniteTransition`.
  - Reserve gradient for AI states: idle (static), listening (radial ripple), thinking (directional sweep).
  - Compose 1.13 `Modifier.border` supports `ShaderBrush` with a `RuntimeShader` for animated glow borders.
- **Sources:** [40], [42], [43], [44], [41], [83], [75]

### and-agentic-generative-ui — Agent-driven and generative UI
- **Status:** emerging
- **Momentum:** ↑
- **What:** Apps expose actions to agents (AppFunctions); in-app agents stream results (AG-UI) and render server-described native UI (A2UI). The Compose A2UI renderer is now at `material3-a2ui:1.0.0-alpha02`: it parses messages, validates the schema and feeds snapshot state, with no arbitrary code execution. The ML Kit Decisions API (alpha, 2026-12-08) runs on Gemini Nano 4 for calibrated on-device decisions.
- **Seen in:** Gemini (task automation, side panel with skills and connectors), DoorDash (Google's Wear OS 7 example), Jetpacker (Google's sample).
- **Fits:** Booking, commerce, travel, support, productivity: multi-step tasks.
- **Avoid when:** Regulated or irreversible actions without confirmation, and flows where users must learn the UI. Unconstrained generated layouts break consistency and accessibility.
- **Implement:**
  - `implementation("androidx.compose.material3:material3-a2ui:1.0.0-alpha02")`; `A2uiSurface`; the Basic Catalog or your own versioned composable catalog.
  - `@AppFunction(isDescribedByKDoc = true)` (Jetpack alpha).
  - Stream via the AG-UI Kotlin `HttpAgent`; gate actions with a visible "Confirm …" step.
  - On-device: ML Kit GenAI Prompt API on Gemini Nano 4.
- **Sources:** [75], [38], [39], [14], [62], [41], [69], [89]

### and-system-blur-translucency — Blur and translucency layers
- **Status:** rising
- **Momentum:** ↑
- **What:** Compose 1.13 ships progressive blur as a stable first-party path. Android 17 QPR1 already put translucent background blur across Pixel system UI. Dialogs and popups can now set blur properties directly. It is subtler than iOS-style glass and sits on top of M3E.
- **Seen in:** Pixel system UI (Android 17 QPR1), Haze (community Compose blur library).
- **Fits:** Media and photo apps, overlays and sheets over imagery, floating toolbars over content.
- **Avoid when:** Text-heavy surfaces (contrast), low-end GPUs, battery-sensitive screens. Always provide an opaque fallback.
- **Implement:**
  - `Modifier.blur { blurRadiusSpec = BlurRadiusSpec.linearGradient(start, end, stops = listOf(BlurStop(0f, 0.dp), BlurStop(1f, 28.dp))) }`; radial gradients and custom AGSL `RuntimeShader` maps also work. Use `BlurredEdgeTreatment.Unbounded` for header images.
  - `DialogProperties(blurBehindRadius, backgroundBlurRadius, scrimAlpha, windowShape)`; `PopupProperties` has blurBehindRadius and scrimAlpha.
  - Check `WindowInfo.isCrossWindowBlurEnabled` and fall back to a tonal scrim.
  - Keep blurred-surface text at 4.5:1 contrast.
- **Sources:** [75], [49], [61]

### and-frictionless-credential-onboarding — Passwordless, zero-tap onboarding
- **Status:** rising
- **Momentum:** →
- **What:** Sign-up and sign-in collapse into system bottom sheets. Passkeys via Credential Manager replace passwords, Verified Email replaces OTP, and Restore Credentials signs users in on a new device. The AndroidX Biometric 1.4.0 libraries and a new Biometric Compose 1.4.0 were released in December. The April 2027 Zero-Tap Sign-In requirement from the previous file was not re-verified this period.
- **Seen in:** WhatsApp (passkeys for 1B+ users), Google Password Manager, Google (Verified Email credential).
- **Fits:** Any app with accounts: commerce, fintech, social, subscriptions.
- **Avoid when:** Workspace or supervised accounts, which Verified Email doesn't support. Keep an OTP path for custom domains.
- **Implement:**
  - Credential Manager `getCredential()` covers passkeys, passwords and Sign in with Google.
  - Verified Email via the Digital Credential API, triggered on email-field focus or "Sign up".
  - Create a passkey right after sign-up; Restore Credentials API for new devices.
  - Biometric Compose 1.4.0 for a Compose-native prompt (check the release notes for the API surface).
  - SMS OTP is delayed about 3 hours for API 37 targets; use SMS Retriever or User Consent.
- **Sources:** [57], [58], [59], [15], [90]

### and-play-native-subscription-flows — Day-0 paywalls plus Play-native retention
- **Status:** rising
- **Momentum:** →
- **What:** Median D35 download-to-paid is 0.9% on Android vs 2.6% on iOS, while trial-to-paid is about the same (32.5%). Winning patterns: Day-0 paywall after one value moment, a surfaced trial, your own trial-end reminders. In December Google Play confirmed more of the flow on its side: a 60-day default account-recovery period (up to 18% lower involuntary churn for top developers, Google's own data), delayed charging, multi-quantity subscriptions, usage-based billing and mixed carts, and an in-app subscription management API that triggers Play's cancellation flow with retention offers.
- **Seen in:** Google Play Store (cancellation-flow retention, winback offers), RevenueCat benchmarks (115K+ apps).
- **Fits:** Subscription apps: productivity, health, education, creative.
- **Avoid when:** Network-effect or long-discovery products, where freemium converts later. Hard paywalls before any value are hostile.
- **Implement:**
  - Confirm the Play offer has a free phase before redesigning anything.
  - Paywall in the first session, after one value moment; build trial-end reminders yourself.
  - Call the in-app subscription management API from your settings screen instead of deep-linking to the Play Store.
  - Use replacement modes for upgrades and downgrades; PBL 9.0.0 price-increase messages show at most once every 7 days.
  - `getBillingChoiceInfoAsync()` (PBL 9.1.0) for billing choice in the US, UK and EEA.
- **Sources:** [56], [52], [53], [51], [54], [55], [79]

## Fading — now looks dated
- **Hamburger navigation drawer** — Not recommended in M3E; use the expanded navigation rail. [10]
- **Tall baseline navigation bar** — Replaced by the short/flexible navigation bar. [11]
- **Bottom app bar** — Superseded by the docked and floating toolbars. [12]
- **Fixed easing+duration tweens** — Material treats them as legacy; springs handle interruption better. [4]
- **Portrait-locked, letterboxed phone UI on tablets and foldables** — Ignored on sw≥600dp. Play enforces Tier 3 from April 2027, and games from August 2027. [15][18][76][77]
- **Opaque or colored system bars and `windowOptOutEdgeToEdgeEnforcement`** — Disabled from API 36. [17]
- **Back handling via `onBackPressed` with no preview** — Not called for targetSdk 36. [17]
- **New XML/View screens, Fragments, RecyclerView for new features** — Maintenance mode, and Studio now ships an agent migration. [19][2][80]
- **Compose Material 2, `ConstraintLayout`/`MotionLayout` for Compose, `FlowRow`/`FlowColumn` in new code** — Deprecated or superseded in Compose 1.13 (M3, Shared Elements, FlexBox). [75]
- **Value-based `BasicTextField` and `VisualTransformation`** — Deprecated in 1.13 in favor of `TextFieldState`. [75]
- **Custom RemoteViews and colorized "fake live" notifications** — Ineligible for Live Updates, memory-capped at API 37. [30][15]
- **XML RemoteViews widgets with static previews** — Glance with generated previews is the norm. [35][36]
- **Email OTP steps and re-login after switching phones** — Replaced by Verified Email and Restore Credentials. [57][59]
- **`READ_CONTACTS`/`WRITE_CONTACTS`/location permission walls for simple picks and edits** — Use pickers and contact intents. [14][70]
- **Four-color, page-container Google icon style** — Google moved to single-hue gradients with distinct shapes. [43][44]
- **Nested-Row/Column hacks and hand-rolled breakpoints** — Grid, FlexBox and `mediaQuery` replace them. [75]
- **Manual `derivedStateOf` everywhere** — Google now recommends `computedStateOf` for cheap condition checks. [75]

## Watchlist — verify next month
- **Material3 1.6.0** (alpha03 on 2026-12-16) and **Compose 1.14** (alpha03): check what they add, and whether the experimental Styles API, which was pulled from docs in 1.13, returns. (early)
- **Android 18 Platform Stability (February target)**: final behavior changes and any new UI APIs. The Q2 2027 release is the only one with planned breaking changes. (early)
- **Play Zero-Tap Sign-In requirement in April 2027**: carried from the previous file and not re-verified. (unverified)
- **Scrolling time picker component names** in material3 (the 9to5Google article doesn't name the API). (unverified)
- **Android 17 QPR2 user-facing features** (color, wallpaper and status bar controls) come from press only; no Google design post was found. (partly unverified)
- **Android 17 December Pixel update** adding "require unlock to change quick tiles": single press source. (unverified)
- **WebSurface** (Compose web library, `androidx.web:web:1.0.0-alpha01`): "available soon". (early)
- **Samsung One UI 9 / 9.5 "glass" UI** and **Google apps on iOS** adopting Liquid Glass. (unverified)
- **Google Play "Optimized for large screens" badge**: the Play post mentions badging for Tier 2/1 apps; display criteria are unclear. (early)
- **Googlebook** ship date and **Wear OS 7** stable rollout. (unverified)
- **Dynamic Color abandonment**: Translate dropped it; check whether other Google apps follow. (early)
- **Gemini Intelligence** system UI on Pixel 11. Press only. (unverified)

## Sources
1. [What's new at Google I/O 2026](https://m3.material.io/blog/whats-new-at-io26) — Material Design, 2026-05-19
2. [Material Android is Compose-first](https://m3.material.io/blog/material-is-compose-first) — Material Design, 2026-05-19
3. [Compose Material 3 release notes](https://developer.android.com/jetpack/androidx/releases/compose-material3) — Android Developers, 2026-10-21 (1.5.0 stable 2026-11-18 per [84])
4. [Motion physics system: Specs](https://m3.material.io/styles/motion/overview/specs) — Material Design, 2026-10-18 (accessed; living doc)
5. [ExpressiveMotionTokens.kt / StandardMotionTokens.kt](https://github.com/androidx/androidx/blob/androidx-main/compose/material3/material3/src/commonMain/kotlin/androidx/compose/material3/tokens/ExpressiveMotionTokens.kt) — AndroidX (source), 2026-10-18 (accessed)
6. [Shape: Overview & principles](https://m3.material.io/styles/shape/overview-principles) — Material Design, 2026-10-18 (accessed; living doc)
7. [Typography overview](https://m3.material.io/styles/typography/overview) — Material Design, 2026-10-18 (accessed; Aug 2026 update)
8. [Spacing overview](https://m3.material.io/styles/spacing/overview) — Material Design, 2026-10-18 (accessed; living doc)
9. [Breakpoints overview](https://m3.material.io/foundations/layout/breakpoints/overview) — Material Design, 2026-10-18 (accessed; living doc)
10. [Navigation drawer overview](https://m3.material.io/components/navigation-drawer/overview) — Material Design, 2026-10-18 (accessed; living doc)
11. [Navigation bar overview](https://m3.material.io/components/navigation-bar/overview) — Material Design, 2026-10-18 (accessed; living doc)
12. [Toolbars overview](https://m3.material.io/components/toolbars/overview) — Material Design, 2026-10-18 (accessed; living doc)
13. [Lists overview](https://m3.material.io/components/lists/overview) — Material Design, 2026-10-18 (accessed; Dec 2025 update)
14. [Android 17 is here](https://android-developers.googleblog.com/2026/06/Android-17.html) — Android Developers Blog, 2026-06-16
15. [Behavior changes: Apps targeting Android 17](https://developer.android.com/about/versions/17/behavior-changes-17) — Android Developers, 2026-10-18 (accessed)
16. [Android 17 features and changes list](https://developer.android.com/about/versions/17/summary) — Android Developers, 2026-10-18 (accessed)
17. [Behavior changes: Apps targeting Android 16](https://developer.android.com/about/versions/16/behavior-changes-16) — Android Developers, 2026-10-18 (accessed)
18. [Adaptive development for the expanding Android ecosystem](https://android-developers.googleblog.com/2026/05/android-adaptive-development-ecosystem.html) — Android Developers Blog, 2026-05-19
19. [Android UI Development is Compose First](https://android-developers.googleblog.com/2026/05/android-ui-development-is-compose-first.html) — Android Developers Blog, 2026-05-19
20. [17 Things to know for Android developers at Google I/O](https://android-developers.googleblog.com/2026/05/17-things-android-developers-google-io.html) — Android Developers Blog, 2026-05-19
21. [What's new in the Jetpack Compose April '26 release](https://android-developers.googleblog.com/2026/04/jetpack-compose-april-2026-updates.html) — Android Developers Blog, 2026-04-22
22. [What's new in the Jetpack Compose August '26 release](https://android-developers.googleblog.com/2026/08/jetpack-compose-august-2026-release.html) — Android Developers Blog, 2026-08-12
23. [Compose BOM to library version mapping](https://developer.android.com/develop/ui/compose/bom/bom-mapping) — Android Developers, 2026-10-18 (accessed)
24. [Compose Material 3 Adaptive release notes](https://developer.android.com/jetpack/androidx/releases/compose-material3-adaptive) — Android Developers, 2026-10-07
25. [Navigation 3 release notes](https://developer.android.com/jetpack/androidx/releases/navigation3) — Android Developers, 2026-10-21 (1.2.2 stable 2026-11-18 per [84])
26. [Adaptive app quality guidelines](https://developer.android.com/docs/quality-guidelines/adaptive-app-quality) — Android Developers, 2026-10-03
27. [Land your apps on Googlebook with adaptive development](https://android-developers.googleblog.com/2026/09/adaptive-development-scale-app-googlebook.html) — Android Developers Blog, 2026-09-22
28. [Optimize your apps for the next generation of Samsung Galaxy devices](https://android-developers.googleblog.com/2026/07/optimize-galaxy-screen-sizes.html) — Android Developers Blog, 2026-07-22
29. [Enhance your app for the new Pixel lineup: Unveiled at Made by Google](https://android-developers.googleblog.com/2026/08/pixel-app-experience-made-by-google.html) — Android Developers Blog, 2026-08-12
30. [Create Live Update notifications](https://developer.android.com/develop/ui/views/notifications/live-update) — Android Developers, 2026-10-16
31. [Progress-centric notifications](https://developer.android.com/about/versions/16/features/progress-centric-notifications) — Android Developers, 2026-03-03
32. [Create a metric style notification](https://developer.android.com/develop/ui/views/notifications/metric-style) — Android Developers, 2026-03-18
33. [Google Clock 9.0 adds stopwatch, timer Live Updates on Pixel](https://9to5google.com/2026/08/03/google-clock-9-0-live-updates/) — 9to5Google, 2026-08-03
34. [Building Premium Android Experiences at Google I/O '26](https://android-developers.googleblog.com/2026/06/building-premium-android-experiences-google-io-26.html) — Android Developers Blog, 2026-06-02
35. [Gratitude saw 25% higher retention for widget users](https://android-developers.googleblog.com/2026/05/how-gratitude-widgets-boosted-user-retention-25-percent.html) — Android Developers Blog, 2026-05-08
36. [Glance release notes](https://developer.android.com/jetpack/androidx/releases/glance) — Android Developers, 2026-08-26
37. [Google Tasks rolls out Material 3 Expressive widget redesign](https://9to5google.com/2026/06/04/google-tasks-expressive-widget/) — 9to5Google, 2026-06-04
38. [Top AI on Android updates for building intelligent experiences from Google I/O '26](https://android-developers.googleblog.com/2026/05/android-ai-intelligence-system.html) — Android Developers Blog, 2026-05-26
39. [Build intelligent Android apps: In-app agentic workflows](https://android-developers.googleblog.com/2026/09/android-agentic-workflows.html) — Android Developers Blog, 2026-09-28
40. [Gemini app getting full redesign that overhauls every part of the UI](https://9to5google.com/2026/05/03/gemini-full-redesign/) — 9to5Google, 2026-05-03
41. [Gemini app starts rolling out big side panel simplification, settings redesign](https://9to5google.com/2026/09/28/gemini-side-panel-settings-redesign/) — 9to5Google, 2026-09-28
42. [Illustrating the Gemini App](https://design.google/library/gemini-ai-visual-design) — Google Design, 2026-10-18 (accessed; living doc)
43. [Google Workspace icons finish rolling out on Android](https://9to5google.com/2026/06/04/google-workspace-android-icons/) — 9to5Google, 2026-06-04
44. [Gmail and Google Workspace gradient icon redesign](https://9to5google.com/2026/04/26/gmail-google-gradient-redesign/) — 9to5Google, 2026-04-26
45. [Android 16 auto-themed icons: apps can't opt out](https://9to5google.com/2025/09/16/android-16-auto-themed-icons-apps-cant-opt-out/) — 9to5Google, 2025-09-16
46. [Google Drive regains full Material 3 Expressive redesign](https://9to5google.com/2026/01/06/google-drive-m3-expressive-redesign-complete/) — 9to5Google, 2026-01-06
47. [Google Pixel Now Playing redesign with M3 Expressive rolling out](https://9to5google.com/2026/03/02/pixel-now-playing-redesign-2/) — 9to5Google, 2026-03-02
48. [Google Phone app gets short Material 3 Expressive bottom bar](https://9to5google.com/2026/01/19/google-phone-m3-expressive-bottom-bar/) — 9to5Google, 2026-01-19
49. [Android 17 QPR1 / September Pixel Drop rollout](https://www.androidheadlines.com/2026/09/android-17-qpr1-september-pixel-drop-rollout.html) — Android Headlines, 2026-09-16
50. [Meet Google Play's target API level requirement](https://developer.android.com/google/play/requirements/target-sdk) — Android Developers, 2026-12-31 (accessed; lists API 36 only)
51. [Google Play Billing Library release notes](https://developer.android.com/google/play/billing/release-notes) — Android Developers, 2026-06-18
52. [Driving growth on Google Play: The next era of subscriptions](https://android-developers.googleblog.com/2026/09/unlocking-Google-play-subscription-growth.html) — Android Developers Blog, 2026-09-29
53. [I/O 2026: What's new in Google Play](https://android-developers.googleblog.com/2026/05/io-2026-whats-new-in-google-play.html) — Android Developers Blog, 2026-05-19
54. [Expanded billing choice and lower fees on Google Play](https://android-developers.googleblog.com/2026/06/play-expanded-billing.html) — Android Developers Blog, 2026-06-24
55. [New ways to drive smarter discovery, deeper engagement, and business growth on Google Play](https://developer.android.com/blog/posts/google-play-discovery-engagement-growth) — Android Developers Blog, 2026-10-13
56. [The Android paywall conversion gap](https://www.revenuecat.com/blog/engineering/android-paywall-gap/) — RevenueCat, 2026-03-25
57. [Streamline User Journeys with Verified Email via Credential Manager](https://android-developers.googleblog.com/2026/04/streamline-auth-credential-manager-verified-email.html) — Android Developers Blog, 2026-04-22
58. [How WhatsApp Upgraded to Secure, Seamless Sign-In for 1 Billion Users with Passkeys](https://android-developers.googleblog.com/2026/08/whatsapp-passkeys-secure-sign-in.html) — Android Developers Blog, 2026-08-27
59. [Elevating app quality: Reducing memory usage and improving device migration](https://android-developers.googleblog.com/2026/08/app-quality-memory-optimization-secure-onboarding.html) — Android Developers Blog, 2026-08-26
60. [How Instagram Direct engineers built AI-native UI architecture with Jetpack Compose](https://android-developers.googleblog.com/2026/09/jetpack-compose-ai-native-ui-instagram-direct.html) — Android Developers Blog, 2026-09-30
61. [Celebrating 5 years of Jetpack Compose](https://android-developers.googleblog.com/2026/07/five-years-of-jetpack-compose.html) — Android Developers Blog, 2026-07-28
62. [What's New in Wear OS 7](https://android-developers.googleblog.com/2026/05/whats-new-wear-os-7.html) — Android Developers Blog, 2026-05-19
63. [Jetpack XR SDK core libraries reach beta](https://android-developers.googleblog.com/2026/08/jetpack-xr-sdk-core-libraries-beta.html) — Android Developers Blog, 2026-08-18
64. [How to Design for Transparent Screens (Jetpack Compose Glimmer)](https://design.google/library/transparent-screens) — Google Design, 2026-10-18 (accessed; living doc)
65. [Android Developers Blog is moving](https://android-developers.googleblog.com/2026/10/android-developers-blog-is-moving.html) — Android Developers Blog, 2026-10-15
66. [Get inspired and take your apps to desktop](https://android-developers.googleblog.com/2026/03/Get-inspired-and-take-your-apps-to-desktop.html) — Android Developers Blog, 2026-03-16
67. [Google Sans Flex (Google Fonts CSS API)](https://fonts.googleapis.com/css2?family=Google+Sans+Flex) — Google Fonts, 2026-10-18 (accessed)
68. [Compose release notes (versions table)](https://developer.android.com/jetpack/androidx/releases/compose) — Android Developers, 2026-10-21
69. [Agentic and Flexible: A next era of Android development](https://developer.android.com/blog/posts/build-it-your-way-a-next-era-of-android-development) — Android Developers Blog, 2026-10-28
70. [A more reliable way to add and edit contacts on Android](https://developer.android.com/blog/posts/reliable-way-to-add-and-edit-contacts-android) — Android Developers Blog, 2026-10-21
71. [Android Developers Blog (index, new home)](https://developer.android.com/blog) — Android Developers, 2026-10-28 (accessed)
72. [What's new in Android developer tools and performance at Android Dev Summit](https://developer.android.com/blog/posts/android-dev-summit-26-developer-tools-performance) — Android Developers Blog, 2026-10-28 (index listing only)
73. [Android 17 QPR2 Beta](https://developer.android.com/about/versions/17/qpr2) — Android Developers, 2026-10-31 (accessed)
74. [Your favorite agents are now integrated in Android Studio](https://developer.android.com/blog/posts/ai-agents-android-studio-integration) — Android Developers Blog, 2026-10-28
75. [What's new in the Jetpack Compose November '26 release](https://developer.android.com/blog/posts/jetpack-compose-november-2026-release) — Android Developers Blog, 2026-11-18
76. [Elevating apps: New adaptive quality standards on Google Play](https://developer.android.com/blog/posts/google-play-adaptive-quality-standards) — Android Developers Blog, 2026-11-18
77. [Elevating games: New large screens and foldables quality standards on Google Play](https://developer.android.com/blog/posts/elevating-game-quality-foldables-large-screens-google-play) — Android Developers Blog, 2026-11-18
78. [The first beta of Android 18](https://developer.android.com/blog/posts/the-first-beta-of-android-18) — Android Developers Blog, 2026-12-04
79. [Notes from Google Play 2026: Broader reach, smarter tools, lasting growth](https://developer.android.com/blog/posts/notes-from-google-play-2026) — Android Developers Blog, 2026-12-16
80. [Migrate your Views UI to Jetpack Compose with Android Studio](https://developer.android.com/blog/posts/migrate-views-ui-to-jetpack-compose) — Android Developers Blog, 2026-12-09
81. [Material 3 Expressive adds scrolling time picker, AI Studio upgrades Android app creation](https://9to5google.com/2026/11/17/material-3-expressive-scrolling-time-picker/) — 9to5Google, 2026-11-17
82. [Gmail for Android gets big M3 Expressive settings redesign](https://9to5google.com/2026/12/30/gmail-settings-redesign-android/) — 9to5Google, 2026-12-30
83. [Google Translate rolling out floating bottom bar redesign and new icon](https://9to5google.com/2026/12/01/google-translate-redesign-icon/) — 9to5Google, 2026-12-02
84. [AndroidX release notes feed](https://developer.android.com/feeds/androidx-release-notes.xml) — Android Developers, 2026-12-21 (latest entry)
85. [Android 17 QPR2 for Pixel](https://9to5google.com/2026/11/10/android-17-qpr2-pixel/) — 9to5Google, 2026-11-10 (search result only; not opened)
86. [Android 17 QPR2 is live in AOSP](https://developer.android.com/blog/posts/android-17-qpr-2-is-live-in-aosp) — Android Developers Blog, 2026-12-03 (index listing only)
87. [Compose Material 3 is stable](https://m3.material.io/blog/compose-material-3-is-stable) — Material Design, 2026-12-31 (accessed; date not shown on page)
88. [Meet the developers shaping the next wave of Android XR apps](https://developer.android.com/blog/posts/meet-the-developers-shaping-the-next-wave-of-android-xr-apps-2026) — Android Developers Blog, 2026-12-17 (index listing only)
89. [Fast, trusted calibrated on-device decisions with the new ML Kit Decisions API](https://developer.android.com/blog/posts/fast-calibrated-on-device-decisions-ml-kit-decisions-api) — Android Developers Blog, 2026-12-08 (index listing only)
90. [Introducing the Refreshed AndroidX Biometric Libraries](https://developer.android.com/blog/posts/androidx-biometric-libraries-jetpack-compose-android) — Android Developers Blog, 2026-12-15 (index listing only)
