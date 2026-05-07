You're right to push back. The first version was surface-level in disguise — it *named* concepts without going deep enough on any of them. Let me tear it apart and rebuild it properly. This time I'm going to go genuinely deep on every dimension, including entire modules that were completely missing the first time.

---

# NEXUS-WEB — The Complete Elite Blueprint (Rebuilt From Ground Up)

---

## WHAT WAS WRONG WITH VERSION 1

Before we rebuild, let's be honest about the failures:

- The UX module named psychological laws but never explained *how they produce actual decisions*
- The color engine skipped harmony theory, shadow systems, gradient design, illustration direction, and cultural color psychology entirely
- The responsiveness module missed orientation changes, foldable devices, pointer types, safe area insets, art direction per breakpoint, and scroll architecture
- The component module skipped state management, data fetching patterns, error boundaries, keyboard navigation, focus management, and i18n readiness
- The security module missed the entire headers layer, CORS, CSP, GraphQL-specific attack surfaces, SSRF, timing attacks, GDPR/CCPA compliance, privacy by design, and zero-trust architecture
- The performance module completely skipped Service Workers, PWA, edge computing, Web Workers, WASM, HTTP/3, queue systems, and the Speculation Rules API
- The SEO module skipped crawl budget, international SEO, log file analysis, featured snippet optimization, and most of the technical crawlability layer
- The GEO module skipped AI-specific crawler management, Answer Engine Optimization, Perplexity/Bing Copilot specific strategies, and knowledge graph integration
- **Five entire modules were missing:** Motion & Animation, Typography System, Accessibility (its own engine), Testing & QA, DevOps/CI/CD, Analytics & CRO, API Design, Database Architecture, Monitoring & Observability

Let's fix all of it.

---

# MODULE 01 — UX BRAINSTORM & INFORMATION ARCHITECTURE ENGINE

## 1.1 — Pre-Design Intelligence Phase

Before a single pixel is placed, the engine runs a full project intelligence audit. This isn't a "tell me your goals" questionnaire. It's a structured extraction protocol.

**Business Model Mapping:** What is the monetization mechanism? SaaS subscription, e-commerce transaction, lead generation, content/ad revenue, marketplace commission, or hybrid? The business model determines the conversion architecture of the entire site. A SaaS product and a luxury e-commerce site have fundamentally different UX philosophies — different friction tolerances, different trust signal requirements, different CTA urgency levels.

**User Intent Matrix:** Map every type of user who lands on the site against what they already know and what they're trying to accomplish. A first-time visitor from a paid ad has completely different intent than an existing customer returning from an email link. The engine creates distinct experience paths for each persona — not just a "target audience" description.

**Job-To-Be-Done (JTBD) Framework:** Beyond demographics. What *job* is the user hiring this product to do? "Help me look competent to my boss," "Make me feel like I made a smart financial decision," "Get this done before my meeting." JTBD thinking produces UX decisions that demographic thinking never reaches.

**Emotional Journey Architecture:** The engine maps the desired emotional state at every touchpoint — arrival (intrigue/trust), exploration (confidence/excitement), consideration (reassurance/clarity), decision (urgency/desire), post-conversion (validation/belonging). Every design decision then asks: does this produce the correct emotion at this stage?

## 1.2 — Information Architecture (IA) Depth

**Card Sorting Protocol:** Before building navigation, the engine performs conceptual card sorting — grouping content by user mental models, not by internal company logic. Most navigation fails because it's organized how the company thinks about itself, not how users think about their problems.

**Tree Testing Logic:** After the IA is built, validate it by asking: can a user find X starting from the homepage with zero visual design cues? If not, the IA is broken. Fix the structure before designing the interface.

**Sitemap Methodology:** Every page gets a purpose, a primary keyword, a position in the content cluster, a place in the conversion funnel, and a defined relationship to at least two other pages. Orphan pages are an IA failure and an SEO failure simultaneously.

**Navigation Pattern Decision Tree:** The engine selects navigation patterns based on content volume and user behavior, not trends:
- Fewer than 7 top-level items and low hierarchy depth → Simple horizontal nav
- More than 7 items or deep hierarchy → Mega menu with category grouping
- Mobile-first product → Bottom tab bar (thumb zone native), not hamburger menu
- Dashboard/app → Left sidebar with icon + label, collapsible to icon-only
- Content-heavy site → Sticky nav with search prominent
- Single-page marketing → Progress indicator + smooth scroll nav
- Never use hamburger on desktop. Never use a mega menu on mobile. Never combine both without viewport-specific logic.

**Content Hierarchy Protocol:** Every page has a strict content hierarchy enforced before design begins: Primary message (what this page is about, delivered in 3 seconds), Supporting proof (why it's true), Clarifying detail (answering the obvious objections), and a Singular action (what to do next). Every element on the page is mapped to one of these four roles. If it doesn't serve a role, it doesn't exist on the page.

## 1.3 — Interaction Design Philosophy

**Affordance Architecture:** Every interactive element must visually communicate its behavior before interaction. Buttons look pressable. Inputs look fillable. Draggable items have handles. Links have visual distinction from body text. The engine audits affordance on every component — if you have to tell a user "click here," you've failed the affordance test.

**Gestalt Application (Applied, Not Named):**
- **Proximity** → Elements that belong together are grouped with tighter spacing than elements that don't. The engine enforces a spacing ratio — internal component spacing is always smaller than inter-component spacing by at least 2x.
- **Similarity** → All actions of the same type look identical. If there are three "primary actions" on a page that look different, the user doesn't know which to trust. Enforce visual consistency by action type.
- **Continuity** → The eye follows lines and curves. Use this to direct visual flow toward CTAs. Diagonal compositions create energy. Horizontal creates calm. Vertical creates authority.
- **Figure/Ground** → Every important element needs sufficient contrast with its background not just in color but in visual weight. Glassmorphism fails this when the background content behind the glass is too busy.
- **Common Fate** → Elements that move together are perceived as related. Stagger animations to show relationship through choreography.

**Error State Design as First-Class Citizen:** Most UX systems design for the happy path and retrofit error states. This engine designs error states at the same time as the success state. Every form field has: default, focus, filled (valid), filled (invalid) with inline message, and disabled. Every data-loading component has: loading skeleton, loaded, empty state, error state with recovery action. Empty states are not "no data" — they are *onboarding moments* and should include an explanation and a primary action.

**Friction Calibration:** Not all friction is bad. The engine distinguishes between bad friction (unnecessary steps, confusing copy, slow load) and good friction (confirmation dialogs before destructive actions, intentional pause before high-stakes decisions). Friction is a tool used intentionally, not eliminated blindly.

**Progressive Disclosure Strategy:** The engine never shows everything at once. Information is revealed in layers based on user signal of intent. Tooltips, accordions, expandable sections, drill-down navigation, and modals are all tools for progressive disclosure — but each has a specific use case. The engine has a decision table for which tool to use based on: frequency of need, amount of content, relationship to primary flow, and user expertise level.

**Form UX Architecture:**
- Multi-step forms for anything over 5 fields — split by logical grouping, show progress, allow backward navigation without losing data
- Inline validation fires on blur (leaving the field), not on every keystroke (too aggressive) and not on submit (too late)
- Smart defaults wherever possible — pre-fill known data, use geolocation for country/timezone, default to the most common selection
- Input type accuracy — `type="email"` triggers email keyboard on mobile, `type="tel"` triggers number pad, `type="number"` with `inputmode="decimal"` for prices
- Never clear a form on a failed submission. Never.
- Autofocus on the first field of a modal or page-level form

**Skeleton Screen vs. Spinner vs. Progress Bar Decision:**
- Skeleton screens: when the layout is known before data arrives — preferred for content lists, cards, profiles
- Determinate progress bar: when you know the percentage — file upload, multi-step process
- Indeterminate progress bar/spinner: when duration is unknown but under 10 seconds — API calls, authentication
- Nothing (instant): when under 300ms — no loading state needed, just show the result
- Full-page loading: only for initial app load, never for navigation within the app

---

# MODULE 02 — COLOR, AESTHETIC & VISUAL LANGUAGE ENGINE

## 2.1 — Color Science at the Foundation

**OKLCH as the Working Color Space:**
OKLCH (Lightness, Chroma, Hue) is the correct color space for modern UI work. Unlike HSL, OKLCH is perceptually uniform — changing lightness by 10% looks like 10% regardless of the hue. This matters enormously for generating accessible color scales programmatically and for building gradients that don't have unexpected dark bands or washed-out midpoints. The engine generates all palette tokens in OKLCH and converts to HEX/RGB for output only.

**Color Scale Generation Methodology:**
Every palette color gets a 12-step scale (50, 100, 200, 300, 400, 500, 600, 700, 800, 900, 950, and a pure surface step). The scale is generated by fixing chroma and hue while walking lightness in OKLCH space — this produces a scale that actually looks even, unlike manually picking HEX values. Steps 400-600 are primary interaction territory. Steps 50-200 are surface territory. Steps 700-950 are text territory.

**Color Harmony System:**
The engine selects harmony type based on brand character:
- **Monochromatic** — One hue, full lightness scale. Maximum restraint. Luxury and minimalism. Requires excellent typography to carry visual interest.
- **Analogous** — Three adjacent hues (30° apart on the wheel). Natural, calm, cohesive. Used in health, nature, wellness brands.
- **Complementary** — Two hues 180° apart. High energy, high contrast. Used for clear CTA differentiation (primary blue, accent orange).
- **Split-Complementary** — Primary hue plus two hues adjacent to its complement. More nuanced than pure complementary, less jarring.
- **Triadic** — Three hues 120° apart. Vibrant, balanced. Used for creative and children's brands. Difficult to pull off in sophisticated UI.
- **Tetradic** — Four hues. Most complex, hardest to balance. Requires one dominant, one supporting, two as accents only.
- The engine picks the harmony type based on brand character input, then generates the palette within that harmonic constraint.

**Cultural Color Psychology:**
The engine flags when the chosen palette has cultural meaning conflicts. Red signals danger and urgency in Western markets, luck and prosperity in Chinese markets, mourning in South Africa. White signals purity in Western contexts, mourning in some East Asian contexts. Green signals money and growth in the US, Islam in Middle Eastern contexts, environmental brands globally. If the product has international reach, the engine audits for cultural color conflicts.

**The 60-30-10 Rule Enforced:**
60% of visual weight goes to the neutral/surface system. 30% to the secondary/supporting palette. 10% to the primary brand/accent colors. Most amateur designs fail because they use the brand color at 60% — it becomes exhausting and visually claustrophobic. The engine enforces these ratios as a quality gate on every design output.

## 2.2 — Shadow & Elevation System

Shadows communicate depth. Most systems pick shadow values arbitrarily. This engine builds a systematic elevation model.

**Elevation Levels (6 tiers):**
- Level 0: Flat, no shadow — base surfaces, disabled elements
- Level 1: Very subtle shadow — cards at rest, subtle containers
- Level 2: Card shadow — elevated cards, dropdowns
- Level 3: Navigation shadow — sticky headers, side panels
- Level 4: Modal shadow — dialogs, drawers
- Level 5: Toast/notification shadow — floating elements at the highest layer

Each level is defined by three shadow properties: offset (y increases with elevation), blur radius (increases with elevation), and opacity (decreases as blur increases, to keep it natural). The shadow color is never pure black — it's the darkest shade of the page's primary hue at low opacity. Blue-tinted shadows on blue UIs. Warm-tinted shadows on warm UIs.

**On Dark Mode:** Shadows disappear on dark surfaces (shadow on dark = invisible). The elevation system shifts to using lighter surface colors for higher elevation + subtle ambient glow at the highest levels. Level 4-5 elements on dark mode use a glow effect (box-shadow with spread, no offset) in the brand hue at 20-30% opacity.

## 2.3 — Gradient Design System

**Gradient Anti-Patterns:** Most generated gradients are ugly because they go through the gray zone — two saturated hues on opposite sides of the color wheel will pass through an unsaturated gray midpoint in RGB space. In OKLCH space, gradients are interpolated perceptually, producing vibrant, natural-looking transitions.

**Gradient Types and When to Use:**
- **Linear gradients** — Hero backgrounds, card overlays over images, skeleton screens. Angle should be 135° (diagonal) or 90° (vertical) — 45° feels too mechanical.
- **Radial gradients** — Spotlight effects, button hover states, hero accent elements. Use sparingly.
- **Conic gradients** — Progress indicators, pie charts, unique accent backgrounds.
- **Mesh gradients** — Premium hero backgrounds, app backgrounds. Created with multiple radial gradients layered with blur. Currently requires SVG/canvas or the CSS Paint API — not pure CSS. The engine provides a working implementation.

**Grain/Noise Overlay:** Adding a subtle noise texture (SVG feTurbulence or a noise PNG at 3-5% opacity) over flat gradients dramatically increases perceived quality. It reads as "craft" rather than "generated." The engine includes a standard noise overlay implementation.

## 2.4 — Border Radius System

Border radius should be systematic, not random. The engine defines a scale:
- `--radius-sm: 4px` — Inputs, small badges, tags
- `--radius-md: 8px` — Buttons, cards at default
- `--radius-lg: 12px` — Large cards, modals
- `--radius-xl: 16px` — Feature sections, hero containers
- `--radius-2xl: 24px` — Full sections, decorative containers
- `--radius-full: 9999px` — Pills, avatar images, fully rounded buttons

The aesthetic direction determines the dominant radius: Brutalist = 0px or 2px. Corporate = 4-6px. Modern SaaS = 8-12px. Friendly/Consumer = 16-24px. Luxury = 4-6px (sharp precision reads as premium).

## 2.5 — Illustration, Iconography & Photography Direction

**Icon System Rules:**
One icon style per product. Never mix filled icons with outlined icons in the same interface (unless using fill to communicate active state). The engine defines: stroke weight (1.5px for small UI icons, 2px for decorative icons), corner treatment (round, miter, or butt), size scale (12, 16, 20, 24, 32, 48px), optical correction (icons appear smaller than text at the same px — optically correct them by sizing icons 20% larger than adjacent text).

**Illustration Style Guide:** If illustrations are used, the engine defines: number of colors in the palette (typically 4-6), stroke style (outlined vs filled vs flat), perspective (isometric vs flat vs 3D-lite), character style if people are included (abstract vs realistic), and cultural representation requirements. All illustrations must use brand palette colors — not a different palette.

**Photography Art Direction:**
- Color grading must be consistent — decide on one treatment (warm tones, cool tones, high contrast, muted/film)
- Composition rule — always leave visual breathing room on the side where text will appear
- Subject treatment — lifestyle (people using the product), product (clean on white or contextual), editorial (high-concept, story-driven)
- The engine defines an overlay system for text legibility over photos — gradient overlay from bottom, scrim overlay at 40-60%, or duotone treatment

**Color in Data Visualization:**
Data visualization requires its own sub-palette independent from the brand palette. The engine generates three data palettes: categorical (8 distinct, colorblind-safe hues), sequential (one hue from light to dark for magnitude), diverging (two hues from a neutral center, for positive/negative data). These are generated with colorblind simulation in mind — Deuteranopia and Protanopia are tested against every data palette.

---

# MODULE 03 — TYPOGRAPHY SYSTEM ENGINE

Typography deserved its own module. It was a footnote before — now it's a full system.

## 3.1 — Type Scale Architecture

**Modular Scale System:** The engine picks a scale ratio (1.250 "Major Third" for compact UIs, 1.333 "Perfect Fourth" for balanced editorial, 1.414 "Augmented Fourth" for dramatic hierarchy, 1.618 "Golden Ratio" for expressive display). Every type size in the system is generated by multiplying the base size by the ratio. This creates a mathematically harmonious scale instead of arbitrary px values.

**Fluid Type with Clamp:** Every type size on the scale is expressed as a `clamp()` value for fluid scaling between a minimum (mobile) and maximum (desktop) without breakpoints. The formula:

```
font-size: clamp(
  [min-size]rem,
  calc([min-size]rem + [scale-factor] * ((100vw - [min-viewport]rem) / ([max-viewport] - [min-viewport]))),
  [max-size]rem
);
```

The engine generates all values on the scale using this formula — not guessing.

## 3.2 — Font Pairing Intelligence

The engine has a decision table for font pairing:
- **Display + Body:** A high-contrast display face (Serif or expressive Sans) for headings, a highly legible text face for body copy. The contrast creates hierarchy.
- **Serif + Humanist Sans:** Classic editorial pairing. Authority + warmth. (Cormorant Garamond + DM Sans, Playfair Display + Source Sans)
- **Geometric Sans + Geometric Sans (different weights):** Modern, minimal. Works for SaaS and tech. (Inter + Inter, Neue Haas Grotesk + Neue Haas Grotesk)
- **Humanist Serif + Monospace:** Distinctive, intellectual. Works for developer tools and journals.
- **Variable Font Single-Family:** Use one variable font with weight axis doing all the work. Maximum performance (one file), maximum versatility.

**Font Loading Performance Protocol:**
- Self-host all fonts — eliminate DNS lookup to Google Fonts
- Subset fonts to used character ranges using `unicode-range`
- Preload only the above-the-fold font weight/style
- `font-display: optional` for body text in performance-critical applications (no FOUT)
- `font-display: swap` for display/headline fonts where FOUT is acceptable
- WOFF2 only — no WOFF, no TTF in production

## 3.3 — Reading Comfort System

**Line Length (Measure):** 45-75 characters per line for body text. Never wider. The engine enforces this with `max-ch` width on prose containers. On mobile, 35-50 characters. On ultra-wide, wrap prose at 65ch regardless of container width.

**Line Height Scale:**
- Tight (1.1–1.2): Display headings only. At large sizes, text needs less line height.
- Normal (1.4–1.5): UI labels, navigation, captions
- Comfortable (1.6–1.7): Body copy, long-form reading
- Loose (1.8–2.0): Code blocks, pull quotes

**Paragraph Spacing:** Space between paragraphs should be 1.5× the line height of the text. This creates clear paragraph separation while maintaining connection within a paragraph.

**Kerning & Letter Spacing:**
- Large display text (>48px): Tighten letter-spacing (`-0.02em` to `-0.04em`) — fonts are designed for text size, optical spacing needs correction at display size
- Body text: Never adjust letter-spacing. The font designer already did this correctly.
- All-caps text: Always add letter-spacing (`0.05em` to `0.15em`) — capitals need more breathing room
- Small caps: `font-feature-settings: 'smcp'` with appropriate letter-spacing

---

# MODULE 04 — RESPONSIVENESS & VIEWPORT ENGINE (REBUILT)

## 4.1 — Viewport Unit Complete Reference

The engine understands all viewport units and has a decision rule for each:

**Screen-Relative Units:**
- `vw/vh` — Classic viewport units. Avoid on mobile for height — they don't account for browser chrome.
- `dvh/dvw` — Dynamic viewport. Recalculates when browser chrome appears/disappears. Use for full-screen sections on mobile. Warning: causes reflow/layout shift on scroll in some browsers — test carefully.
- `svh/svw` — Small viewport (assumes chrome is visible). Safe minimum height. Use for `min-height` values that must never be obscured.
- `lvh/lvw` — Large viewport (assumes chrome is hidden). Use for desktop full-screen sections.

**Container-Relative Units:**
- `cqw/cqh` — Container query width/height. The future of component responsiveness. Components define their own breakpoints independent of the screen.
- `cqi/cqb` — Inline/block axis container units (respects writing direction for i18n).

**Typography-Relative Units:**
- `em` — Relative to parent font size. Use for component-scoped spacing that should scale with type size.
- `rem` — Relative to root font size. Use for all global spacing tokens. The engine uses `rem` for everything in the token system except component-internal spacing.
- `ch` — Width of the "0" character. Use for input sizing and prose max-width.
- `ex` — Height of lowercase letters. Use for vertical optical adjustments.

**Viewport Calc Combinations:**
- `min(100%, 1200px)` — Full width up to 1200px (replaces `max-width` + `width: 100%`)
- `max(1rem, 3vw)` — Never less than 1rem, scales with viewport above that
- `clamp(1rem, 2.5vw, 2rem)` — Bounded fluid value

## 4.2 — Breakpoint Strategy (Rebuilt)

The engine rejects device-based breakpoints and uses a layered approach:

**Named Viewport Zones:**
```
Micro:      < 320px   (very small phones, accessibility requirement)
Handheld:   320-479px (standard small phone)
Compact:    480-767px (large phone, small phone landscape)
Tablet-P:  768-1023px (tablet portrait)
Tablet-L:  1024-1279px (tablet landscape, small laptop)
Laptop:    1280-1535px (standard laptop)
Desktop:   1536-1919px (standard desktop monitor)
Wide:      1920-2559px (large desktop)
Ultra:     2560px+    (ultrawide, 4K)
```

**Breakpoint Implementation:** Use `min-width` (mobile-first) exclusively for layout breakpoints. Use `max-width` only for exception overrides. Never use both `min-width` and `max-width` on the same rule (range queries) unless truly necessary — and if so, use the modern `@media (width >= 768px) and (width <= 1023px)` syntax.

**Content Breakpoints Layer:** On top of the named zones, every component defines its own content breakpoint — the exact pixel value where its layout breaks. This is identified by resizing the browser and noting where the content becomes uncomfortable, not by targeting device sizes.

## 4.3 — Layout Behavior Per Zone (Elite Depth)

**Micro & Handheld (< 480px):**
- Single column always — no exceptions
- Minimum touch target: 44×44px (Apple HIG) / 48×48dp (Material) — use the larger standard
- Thumb zone awareness: Primary actions in the bottom 40% of screen. Top of screen is hard to reach with one hand. Never put the primary CTA in the top right corner on mobile.
- Bottom navigation bar for app-like products — 4-5 items max, icon + label
- No hover-dependent interactions — everything must work with tap
- Swipe gestures for cards, carousels, and dismissible items — but never as the *only* way to interact
- Stack all multi-column layouts to single column
- Images go full-width or have 16px horizontal margins — never float
- Remove decorative elements that don't add mobile value
- Font sizes: minimum 16px for inputs (prevents iOS auto-zoom), minimum 14px for body text
- `safe-area-inset-*` padding for devices with notches, home indicators, dynamic islands

**Compact (480-767px):**
- One-and-a-half column patterns emerge — 1 main column + sidebar that collapses into an above/below position
- Navigation: Hamburger menu acceptable here — but with a full-screen overlay, not a tiny dropdown
- Cards: 2-up grid with `minmax(min(100%, 280px), 1fr)` 
- Images: Art direction starts here — consider different crop ratios for vertical vs horizontal compositions

**Tablet Portrait (768-1023px):**
- 2-column grids become comfortable
- Sidebar navigation appears
- Hover interactions begin to work (stylus users on tablets may not hover)
- Data tables appear in simplified form — 3-4 columns max, horizontal scroll for more
- The engine uses pointer and hover media queries here: `@media (hover: hover) and (pointer: fine)` for mouse-specific interactions

**Tablet Landscape / Small Laptop (1024-1279px):**
- 3-column grids viable
- Full desktop navigation
- Sticky sidebars
- Hover micro-interactions fully active
- Data tables in full form

**Laptop (1280-1535px):**
- Full design intent realized
- Multi-column complex layouts
- Ambient animations (parallax, scroll-triggered)
- Complex hover states
- Secondary panels, drawers, tooltips

**Desktop (1536-1919px):**
- Maximum content density where appropriate
- Wider gutters for visual breathing room
- Max-width containers with deliberate centering — never stretch content to 1800px wide

**Ultra-Wide (1920px+):**
- Content max-width enforced — typically 1400-1600px centered
- Decorative side elements can fill the extra space (full-bleed background textures, side patterns)
- Multi-panel layouts possible — reading + sidebar + tools simultaneously
- Never let a line of body text exceed 75 characters at this width

## 4.4 — Orientation & Special Considerations

**Portrait to Landscape Transition:**
The engine defines specific layout adjustments for landscape orientation on mobile — not just tablets. A phone in landscape has approximately 375px height and 812px width. This means:
- Full-screen modals need scrolling — never assume modal content fits in viewport height
- Sticky headers eat disproportionate vertical space — reduce height or hide on scroll
- Hero sections should not be 100dvh in landscape mobile — cap at 85dvh or use `min(100dvh, 600px)`

**Foldable Devices:**
CSS `@media (spanning: single-fold-vertical)` for spanning foldables (like Galaxy Z Fold in half-open). Content can be split across the fold using CSS spanning. The engine notes this as a progressive enhancement — not a requirement for most projects, but flagged as an elite consideration.

**Print Stylesheet:**
Every production site needs a print stylesheet. The engine generates one: hide navigation, hero media, fixed elements, and animations. Force black text on white background. Ensure all links print their URL. Ensure page break logic (don't break inside a card or an article).

**High-DPI / Retina:**
All raster assets (images, icons used as background) provided at 2× minimum, 3× for hero/branding. SVG for all UI icons and logos (scales to any DPI). The engine uses `image-set()` in CSS for resolution-switching background images.

---

# MODULE 05 — COMPONENT ARCHITECTURE & CLEAN STRUCTURE ENGINE (REBUILT)

## 5.1 — Design Token Architecture (3-Tier, Full Spec)

**Tier 1 — Primitive Tokens (the raw values):**
```
--primitive-color-blue-500: oklch(0.55 0.18 250);
--primitive-space-4: 1rem;
--primitive-radius-md: 8px;
--primitive-font-size-base: 1rem;
```
These are never used directly in components. They exist only to be referenced by Tier 2.

**Tier 2 — Semantic Tokens (purposeful meaning):**
```
--color-brand-primary: var(--primitive-color-blue-500);
--color-surface-base: var(--primitive-color-neutral-50);
--color-text-primary: var(--primitive-color-neutral-900);
--space-section-gap: var(--primitive-space-16);
--radius-component: var(--primitive-radius-md);
```
These are what theme switching operates on. Dark mode = swap the values of semantic tokens. Never swap primitive tokens.

**Tier 3 — Component Tokens (scoped overrides):**
```
--button-bg: var(--color-brand-primary);
--button-radius: var(--radius-component);
--card-padding: var(--space-component-md);
```
Components reference Tier 3 only. This creates a three-level override system — a token can be customized at the global theme level, at the semantic level, or at the component level, without touching component code.

## 5.2 — Component Anatomy Standard (Complete)

Every component has exactly these layers, in this order:

**Base Layer:** CSS class with structure only — display, position, flex/grid layout, cursor, box-sizing. Zero color, zero border, zero shadow. This base can be applied to any element.

**Variant Layer:** Visual modifications applied via a variant class — `.button--primary`, `.button--ghost`, `.button--destructive`. Variants change color, border, shadow, and background. Never change layout.

**Size Layer:** Scale modifications — `.button--sm`, `.button--md`, `.button--lg`. Size layers change: padding, font-size, icon size, border-radius (proportionally), and min-height. Never change color.

**State Layer:** CSS `:pseudo-classes` + JavaScript-managed state classes:
- `:hover` — Visual feedback (only when hover is supported — use the media query)
- `:focus-visible` — Keyboard focus ring (never remove this — it's a legal accessibility requirement in some jurisdictions)
- `:active` — Press/click feedback
- `.is-loading` — Loading state — spinner, reduced opacity, cursor: wait
- `.is-disabled` — Disabled state — reduced opacity, cursor: not-allowed, pointer-events: none, aria-disabled="true"
- `.is-error` — Error state — error color, error icon, error message visible
- `.is-success` — Success state

**Slot Architecture:** Components define named content areas using slots (in web components / framework equivalents) — `default slot`, `icon-left slot`, `icon-right slot`, `label slot`. This creates compositional flexibility without prop explosion.

## 5.3 — State Management Architecture

The engine has a decision tree for state placement:

**Local Component State:** Single component, not shared anywhere. Examples: input value in an uncontrolled component, modal open/close, accordion expanded state, hover state. Use `useState` / component-local state.

**Lifted State:** Two or more sibling components need the same state. Lift to nearest common ancestor. Examples: form step in a multi-step form, selected tab, active filter. Use `useState` in parent with prop drilling (acceptable up to 2 levels of passing).

**Context / Provider State:** Many components at different nesting depths need the same state without prop drilling. Examples: theme (dark/light), user authentication status, language/locale, toast notification queue. Use React Context or equivalent.

**Server State (the most important and most neglected):** Data that lives on the server — fetched, cached, synchronized. Examples: user profile, product list, dashboard data. This is NOT the same as UI state. Use a dedicated server state library: TanStack Query (React Query) or SWR. These handle: caching, background refetching, loading states, error states, optimistic updates, and cache invalidation automatically. The engine never manages server state with `useState` + `useEffect` — this pattern produces stale data, race conditions, and memory leaks.

**Global Client State:** Client-side app state that persists across navigation but doesn't come from the server. Examples: shopping cart, multi-step form data spanning routes, user preferences. Use Zustand (lightweight) or Jotai (atomic) — not Redux unless the team is already using it and the app is genuinely complex enough to need it.

## 5.4 — File & Folder Architecture (Production-Grade)

```
src/
├── app/                    (Next.js App Router pages)
│   ├── (auth)/             (route groups for layout isolation)
│   ├── (marketing)/
│   └── (dashboard)/
├── components/
│   ├── ui/                 (atomic: Button, Input, Badge, Avatar)
│   ├── composite/          (molecular: FormField, SearchBar, DataTable)
│   ├── patterns/           (organism: Navigation, Footer, PricingCard)
│   └── layouts/            (template: DashboardLayout, MarketingLayout)
├── features/               (co-located feature code)
│   ├── auth/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── api/
│   │   └── types.ts
│   └── billing/
├── lib/                    (third-party library config)
│   ├── query-client.ts
│   └── analytics.ts
├── hooks/                  (shared custom hooks)
├── utils/                  (pure utility functions — no side effects)
├── services/               (API service layer — all fetch calls live here)
├── stores/                 (Zustand/Jotai global stores)
├── types/                  (shared TypeScript types and interfaces)
├── styles/
│   ├── tokens/
│   │   ├── primitives.css
│   │   ├── semantic.css
│   │   └── components.css
│   ├── base.css            (reset, global base styles)
│   └── utilities.css       (custom utility classes not in Tailwind)
└── constants/              (app-wide constants — SCREAMING_SNAKE_CASE)
```

No component file exceeds 250 lines. If it does, it needs to be split into sub-components or hooks. Logic is always separated from JSX — hooks extract business logic, components render it.

---

# MODULE 06 — MOTION & ANIMATION ENGINE

This was completely missing before. Animation is a design material, not a decoration.

## 6.1 — Animation Philosophy

**Purpose-Driven Motion:** Every animation must serve one of four purposes: Orientation (help the user understand spatial relationship — where did this element come from?), Feedback (confirm the user's action was received), Storytelling (guide attention and build narrative in a marketing context), or Delight (unexpected moments of joy that reinforce brand personality). If an animation doesn't serve one of these purposes, it is removed.

**The 12 Principles of Animation (Applied to UI):**
Squash and stretch communicates physical weight. Anticipation (a brief opposite movement before the main action) creates readability. Follow-through and overlapping action makes staggered entrances feel natural. Slow in and slow out (ease curves) makes motion feel physical rather than robotic. These are baked into every animation token.

**Reduced Motion First:** Every animation must have a `@media (prefers-reduced-motion: reduce)` version. This isn't removing all motion — it's replacing position/scale animations with opacity-only fades. Users with vestibular disorders need this. It's also a legal accessibility requirement.

## 6.2 — Animation Token System

**Duration Scale:**
```
--duration-instant: 0ms       (no animation — state changes only)
--duration-fast: 100ms        (micro-feedback: button press, toggle)
--duration-normal: 200ms      (UI transitions: dropdown, tooltip)
--duration-slow: 300ms        (page elements: modal open, drawer)
--duration-deliberate: 500ms  (storytelling: hero entrance)
--duration-cinematic: 800ms+  (scroll-triggered reveals, onboarding)
```

**Easing Vocabulary:**
```
--ease-default:     cubic-bezier(0.4, 0, 0.2, 1)    (Material-style, general purpose)
--ease-enter:       cubic-bezier(0, 0, 0.2, 1)       (elements entering — decelerate in)
--ease-exit:        cubic-bezier(0.4, 0, 1, 1)        (elements leaving — accelerate out)
--ease-spring:      cubic-bezier(0.34, 1.56, 0.64, 1) (overshoot — playful, physical)
--ease-anticipate:  cubic-bezier(0.36, 0, 0.66, -0.56) (pull back before release)
--ease-linear:      linear                             (spinners, progress bars only)
```

**Choreography (Stagger System):**
When multiple elements animate together, they don't all start at the same time — stagger them by `--duration-fast` (100ms) per item. This reads as natural, not robotic. The engine defines stagger direction (top-to-bottom, left-to-right, or center-outward) based on the spatial relationship of the elements.

## 6.3 — Scroll Animation Architecture

**Intersection Observer Protocol:** All scroll-triggered animations use IntersectionObserver — never scroll event listeners (massive performance hit). The engine defines: threshold (0.15 — element is 15% visible before triggering), rootMargin (trigger slightly before the element enters), and whether animation is triggered once or on every enter/exit.

**Parallax Architecture:** Parallax on the main thread causes scroll jank. The engine uses CSS `transform` with `will-change: transform` on parallax elements, or moves parallax to a Web Worker via `OffscreenCanvas`. The simpler approach: CSS-only parallax using `perspective` and `translateZ` on a scroll container.

**View Transitions API:** The engine implements the View Transitions API for page navigation — this enables cinema-quality page transitions (like native mobile apps) with very little JavaScript. Shared element transitions between pages are defined using `view-transition-name`.

---

# MODULE 07 — ACCESSIBILITY (A11Y) ENGINE

This was entirely missing before and represents a full module.

## 7.1 — WCAG Compliance Level

The engine targets WCAG 2.2 Level AA as the minimum. Level AAA is aspirational for text content and contrast. Level A is insufficient for any professional product.

**The POUR Principles Applied:**
- **Perceivable:** All non-text content has text alternatives. Color is never the only differentiator. Text resizes to 200% without loss of content. No seizure-triggering content (content that flashes more than 3 times per second).
- **Operable:** All functionality available from keyboard. No keyboard traps (except modals, which are intentional traps with escape key exit). Users can pause/stop/hide animations. Sufficient time to read and act on content.
- **Understandable:** Language of page declared in HTML. Error identification is specific and suggests correction. Navigation is consistent across pages.
- **Robust:** Valid HTML. ARIA used correctly (not as a substitute for correct semantic HTML). Works with current and future assistive technologies.

## 7.2 — Keyboard Navigation System

**Focus Management Rules:**
- When a modal opens, focus moves to the first focusable element inside the modal (or the modal container if nothing inside is immediately focusable)
- When a modal closes, focus returns to the element that triggered it
- Tab order follows visual reading order — never use `tabindex > 0` to create artificial tab order; fix the DOM order instead
- Skip-to-content link as the first focusable element on every page — for keyboard users who don't want to tab through navigation 50 times per page

**Focus Ring Design:**
The `:focus-visible` ring is a design element, not a browser default to be hidden. The engine designs a 2px solid focus ring in the brand primary color with a 2px offset (gap between element and ring). On dark backgrounds, the ring reverses to white. Never `outline: none` without providing an alternative focus indicator.

**Focus Trap Implementation:** Modals, drawers, and dropdowns implement a focus trap — Tab cycles through only the focusable elements within the overlay. Shift+Tab reverses. Escape closes and returns focus. The implementation uses the `inert` attribute on background content (modern, supported, correct) rather than manual `aria-hidden` and tabindex juggling.

## 7.3 — ARIA Architecture

**The First Rule of ARIA:** Don't use ARIA if a native HTML element does the job. `<button>` over `<div role="button">`. `<input type="checkbox">` over `<div role="checkbox" aria-checked="true">`. ARIA supplements HTML — it doesn't replace it.

**Required ARIA Patterns Per Component:**
- **Accordion:** `role="region"`, `aria-expanded`, `aria-controls`, `aria-labelledby`
- **Modal Dialog:** `role="dialog"`, `aria-modal="true"`, `aria-labelledby` pointing to title, `aria-describedby` pointing to description if present
- **Dropdown Menu:** `role="menu"`, `role="menuitem"`, `aria-haspopup="menu"`, `aria-expanded`
- **Tabs:** `role="tablist"`, `role="tab"`, `role="tabpanel"`, `aria-selected`, `aria-controls`
- **Data Table:** `<table>` with `<caption>`, `<thead>`, `scope="col"` on headers, `scope="row"` on row headers
- **Loading State:** `aria-live="polite"` region for status announcements, `aria-busy="true"` on containers that are loading

**Live Regions:** For dynamic content that updates without a page reload (toast notifications, form validation errors, search results count, cart item count) — wrap in an `aria-live` region. `aria-live="polite"` announces after current speech finishes. `aria-live="assertive"` interrupts (use only for errors that block the user).

---

# MODULE 08 — BACKEND ELITE HARDENING ENGINE (REBUILT)

## 8.1 — The Full 11-Layer Security Model

The original had 8 layers. The real model has 11.

**Layer 1 — DNS & Anycast Security:**
DNSSEC to prevent DNS spoofing. Anycast routing so traffic always hits the closest PoP. DNS-based DDoS protection (Cloudflare, NS1). CAA records to restrict which CAs can issue certificates for your domain.

**Layer 2 — Network Perimeter:**
DDoS protection (L3/L4 and L7). Rate limiting at the network level. IP reputation filtering with dynamic block lists. Geo-blocking for markets you don't serve (reduces attack surface). BGP route filtering.

**Layer 3 — Transport Security:**
TLS 1.3 mandatory, TLS 1.2 as fallback only (disable TLS 1.0 and 1.1 entirely). HSTS with `max-age=31536000; includeSubDomains; preload`. Certificate pinning for high-security mobile clients. OCSP stapling for certificate validation without privacy leak. Cipher suite hardening — TLS 1.3 handles this automatically; for TLS 1.2 fallback, only ECDHE key exchange, only GCM mode.

**Layer 4 — HTTP Security Headers (The Entire Set):**
This layer was mentioned but never detailed. Here's the complete set:
```
Content-Security-Policy: (full directive set)
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
X-Frame-Options: DENY (or SAMEORIGIN if you use iframes)
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=(self)
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
Cross-Origin-Resource-Policy: same-origin
```

**CSP Construction (the hard part):** Content Security Policy is notoriously difficult to get right. The engine builds it in report-only mode first (`Content-Security-Policy-Report-Only`), collects reports for 2 weeks in production, then hardens to enforcement mode. The target CSP eliminates `unsafe-inline` and `unsafe-eval` — if a framework requires them (older Angular, some jQuery patterns), the engine flags this as a dependency upgrade requirement.

**Subresource Integrity (SRI):** Every `<script>` and `<link>` loading from a CDN gets `integrity="sha384-..."` and `crossorigin="anonymous"`. If the CDN is compromised and the file changes, the browser refuses to execute it.

**Layer 5 — API Gateway & WAF:**
All backend services sit behind an API gateway — nothing is exposed directly. The gateway handles: authentication verification, rate limiting, request validation, response transformation, and circuit breaking. WAF with OWASP Core Rule Set 3.3 (CRS). Request body size limits (default block anything over 1MB unless explicitly handling file uploads). HTTP method restrictions (only the methods a route needs are permitted).

**Layer 6 — Authentication & Authorization (Deep Spec):**
**JWT Architecture:**
- Access token: 15-minute expiry, signed with RS256 (asymmetric — verification key can be public, signing key stays private)
- Refresh token: 7-day expiry, stored in `httpOnly`, `Secure`, `SameSite=Strict` cookie — never in localStorage (XSS-vulnerable)
- Refresh token rotation: Every refresh issues a new token pair and invalidates the old. Detect reuse → invalidate entire family → force re-authentication
- Token binding: Bind refresh tokens to a device fingerprint or client identifier to prevent cross-device reuse

**Authorization Architecture (Beyond RBAC):**
RBAC (Role-Based) is table stakes. ABAC (Attribute-Based Access Control) is the elite layer: permissions are granted based on attributes of the user, resource, action, AND context. Example: user with role "editor" can only edit their own content, only during business hours, only from corporate IP range. This granularity cannot be expressed in pure RBAC.

**Layer 7 — Input Validation, Sanitization & Injection Prevention:**
The engine's rules here are non-negotiable:
- **Schema validation:** Every API endpoint has a defined input schema (Zod, Yup, or JSON Schema). Anything that doesn't match the schema is rejected at the gateway before it reaches application logic.
- **Parameterized queries everywhere:** Zero string interpolation in SQL. Ever. Postgres prepared statements or an ORM's query builder — never raw string concatenation.
- **NoSQL injection:** Mongo operators in user input can rewrite queries. Sanitize `$` prefix inputs and use strict schema validation on query parameters.
- **SSRF prevention:** Never make server-side HTTP requests to URLs provided by users without validating against an allowlist. Block access to private IP ranges (10.x.x.x, 172.16.x.x, 192.168.x.x, 127.x.x.x, 169.254.x.x) from application HTTP clients.
- **XXE prevention:** Disable external entity processing in any XML parser. Better: don't accept XML from users — use JSON.
- **Prototype pollution:** Sanitize any user input that touches object properties before it reaches `JSON.parse` or object spreading. Use `Object.create(null)` for dictionaries where prototype pollution is a risk.
- **ReDoS prevention:** Audit all regex patterns that operate on user input. Avoid catastrophic backtracking patterns. Use a regex complexity analyzer in CI.
- **Command injection:** Never pass user input to `exec()`, `shell()`, `popen()` or equivalent. If you must spawn processes, use argument arrays, never string concatenation.

**Layer 8 — File Upload Security:**
File uploads are one of the highest-risk attack vectors. The engine's protocol:
1. Verify MIME type server-side (do not trust the Content-Type header the client sends)
2. Verify magic bytes (file signature in the first N bytes) — a JPEG renamed to `.js` won't have JPEG magic bytes
3. Limit file size (enforce at the infrastructure level, not just application level)
4. Run antivirus scan (ClamAV or cloud equivalent) before storing
5. Strip EXIF metadata (privacy, and EXIF can contain embedded malicious data)
6. Rename to a random UUID — never use the user-provided filename
7. Store on isolated infrastructure (separate S3 bucket with no public read, no execute permissions)
8. Serve via a dedicated subdomain (uploads.yourdomain.com) with its own strict CSP — this isolates any XSS from user content to a sandboxed subdomain
9. Generate signed URLs for access — never make upload storage publicly accessible

**Layer 9 — Data Layer Hardening:**
- Encryption at rest: AES-256 for full-disk, field-level encryption for PII (email, phone, SSN, payment data) using application-layer encryption (the DB key and the application key are separate — DB compromise doesn't expose plaintext PII)
- Encryption in transit: All DB connections require TLS — never plain TCP
- Least-privilege DB users: The application DB user can CRUD on its own tables only. No DDL permissions. No cross-database access. Separate read-replica user for analytics.
- Soft delete only: All user-generated content gets `deleted_at` timestamp. Physical deletion is a scheduled job with audit log. Enables compliance, recovery, and audit trail.
- Data masking in non-production: Staging and development databases contain masked/synthetic data — never a copy of production PII.
- Connection pool limits: Never let the application exhaust DB connections. Pool size is calculated based on: (number of server cores × 2) + effective spindle count — this is the Hikari formula and it applies broadly.

**Layer 10 — Infrastructure & Runtime Security:**
- Secrets vault: HashiCorp Vault, AWS Secrets Manager, or GCP Secret Manager. Secrets are injected at runtime, never baked into images or env files committed to git.
- Container security: Non-root user inside containers. Read-only filesystem (mount writable volumes explicitly where needed). Minimal base images (distroless or alpine). No shell access in production images.
- Dependency management: Dependabot or Renovate for automated dependency PRs. Snyk or socket.dev for vulnerability scanning in CI. `npm audit` as a build gate. Lock files committed and verified.
- Infrastructure-as-Code: Terraform or Pulumi. Zero manual infrastructure changes in production — all changes go through IaC review + apply pipeline.
- Immutable infrastructure: Servers are replaced, not patched. A security update means building a new image and deploying it — not SSH-ing into production and running apt-get.

**Layer 11 — Observability, Audit & Incident Response:**
- Structured logging: Every log line is JSON with: timestamp, severity, service, trace_id, span_id, user_id (never PII directly — use a user ID that maps to PII in a separate system), action, and relevant context. This enables log querying, correlation, and machine analysis.
- Distributed tracing: OpenTelemetry for trace context propagation across services. Every request has a trace_id that follows it through every service, queue, and database call.
- Audit log: Separate, append-only log for: all authentication events, all admin actions, all data mutations on sensitive tables. This log is tamper-evident (each entry hashes the previous — like a blockchain but minimal). Never in the same database as operational data.
- Anomaly detection: Alert on: N failed auth attempts from the same IP in T seconds, auth from a new country for an existing user, unusual API call rate, data exfiltration patterns (large SELECT on sensitive tables outside business hours).
- Incident response playbook: Not just alerts. Automated responses (auto-block after 10 failed auths in 60 seconds), escalation chains (pagerduty or equivalent), defined RACI for security incidents, and post-incident review template.
- PII scrubbing: Before any log leaves the server, run it through a PII scrubbing pipeline. Email addresses, phone numbers, credit card patterns, SSN patterns are masked before reaching log aggregation systems.

---

# MODULE 09 — PERFORMANCE ENGINE (REBUILT)

## 9.1 — Core Web Vitals Deep Spec

**LCP (Largest Contentful Paint) — Target < 2.5s:**
LCP is almost always an image or a hero text block. The optimization path:
- Identify the LCP element with Chrome DevTools
- If image: preload it with `<link rel="preload" as="image">`, host it on CDN with edge caching, use AVIF/WebP format, remove decode complexity (avoid CSS filters on LCP images)
- If text: ensure the font is preloaded, ensure the element isn't blocked by render-blocking scripts, ensure the server sends the first byte fast (TTFB < 200ms)
- Never lazy-load the LCP image — this is the most common LCP mistake

**INP (Interaction to Next Paint) — Target < 200ms:**
INP replaced FID in 2024. It measures the latency from user interaction to visual response. The optimization path:
- Long Tasks (>50ms on main thread) block all interaction — split them with `scheduler.postTask()` or `setTimeout(0)` yielding
- Move heavy computation to Web Workers (the main thread handles rendering; workers handle computation)
- Debounce/throttle expensive event handlers (scroll, resize, input)
- Avoid layout thrashing: reading layout properties (offsetWidth, getBoundingClientRect) after writing styles forces synchronous layout — batch reads separately from writes

**CLS (Cumulative Layout Shift) — Target < 0.1:**
- All images and media: explicit `width` and `height` attributes (even for responsive images — the browser uses the aspect ratio to reserve space)
- Web fonts: `font-display: optional` prevents FOUT-induced CLS; preload critical fonts
- Dynamic content injected above existing content (cookie banners, notification bars, injected ads) — always reserve space with `min-height` on the container
- Avoid inserting DOM above the fold after initial render

## 9.2 — Asset Pipeline (Complete)

**Image Optimization Chain:**
1. Source images at 2× the maximum display size
2. Process through: format conversion (AVIF primary, WebP secondary, JPEG/PNG fallback), compression (lossy at quality 80 for photos, lossless for screenshots/UI), responsive size generation (multiple widths at 300px, 600px, 900px, 1200px, 1800px)
3. Serve via `<picture>` element with `srcset` and `sizes` attributes for art direction and format switching
4. Serve via CDN with `Cache-Control: public, max-age=31536000, immutable` (assets are content-addressed — URL changes when content changes)

**JavaScript Bundle Architecture:**
- Route-based code splitting: Every page/route loads only its own JavaScript
- Dynamic imports for: heavy third-party libraries (chart libraries, rich text editors, maps), non-critical UI (emoji picker, date picker, file upload UI)
- Module federation for micro-frontends
- Bundle analyzer (Rollup Visualizer, webpack-bundle-analyzer) run on every build — size regressions fail CI
- Tree shaking requires: named exports (not default object exports), ES modules (not CommonJS), and side-effect free marking in package.json

**CSS Delivery:**
- Critical CSS (the CSS needed to render above-the-fold content) is extracted and inlined in `<head>`
- Non-critical CSS is loaded asynchronously: `<link rel="stylesheet" media="print" onload="this.media='all'">`
- Zero unused CSS in production: PurgeCSS or the framework's built-in (Tailwind purge, Next.js CSS Modules)

## 9.3 — Caching Architecture (Multi-Layer)

**Layer 1 — Browser Cache:**
- Hashed assets (JS, CSS, images with content hash in filename): `Cache-Control: public, max-age=31536000, immutable`
- HTML documents: `Cache-Control: no-cache` (always revalidate with server but can use cached version if unchanged — ETag matching)
- API responses: Depends on content freshness requirements

**Layer 2 — CDN / Edge Cache:**
- Static assets: cache indefinitely at edge (content-hashed filenames ensure cache busting)
- Dynamic API responses: use `stale-while-revalidate` — serve stale content instantly while fetching fresh content in background
- Vary header management: `Vary: Accept-Encoding, Accept` — cache separate versions per encoding and content type

**Layer 3 — Application Cache (Redis):**
- Cache aside pattern: check Redis → on miss, fetch from DB, write to Redis, return. On write, invalidate/update Redis.
- Cache key design: `{entity-type}:{id}:{version}` — predictable, namespaced, easy to invalidate by pattern
- TTL strategy: Session data (matches auth token expiry), frequently-read rarely-changing data (1 hour to 24 hours), computed aggregates (5-15 minutes), real-time data (30 seconds or not cached)
- Redis Cluster for high availability, never single-instance Redis in production

**Layer 4 — Database Query Cache:**
- Query result caching for expensive aggregations
- Materialized views for dashboard queries that aggregate across millions of rows
- Read replicas for analytics queries — never run reporting on primary

## 9.4 — Rendering Strategy Decision Table (Complete)

| Content Type | Changes How Often | Personalized? | Strategy | Example |
|---|---|---|---|---|
| Marketing pages | Rarely | No | SSG | Homepage, about, pricing |
| Blog articles | Weekly | No | SSG + ISR | Blog posts with periodic refresh |
| Product listings | Daily | No | ISR (1 hour) | E-commerce catalog |
| User dashboard | Every request | Yes | SSR | User account, billing |
| Real-time data | Seconds | Yes | CSR + WebSocket | Live dashboard, chat |
| Admin tools | Every action | Yes | CSR | Back-office tools |
| Large pages | Per request | Mixed | Streaming SSR | Complex product pages |

## 9.5 — Edge Computing Strategy

**What goes to the edge:** Authentication verification (JWT validation at edge — don't hit origin for auth), A/B testing logic, geolocation-based redirects, bot detection, rate limiting, dark mode / theme cookie reading for SSR.

**What doesn't go to the edge:** Database queries (edge functions can't connect to most databases directly), anything requiring persistent connections, anything requiring Node.js-specific APIs not available in the edge runtime.

**Cloudflare Workers / Vercel Edge Functions / Deno Deploy:** The engine selects edge runtime based on hosting platform and generates the appropriate middleware.

## 9.6 — Advanced Performance APIs

**Speculation Rules API:** Tells the browser which pages the user is likely to navigate to, so the browser preloads or prerenders them in the background. A page rendered before the user clicks feels instant.

```json
<script type="speculationrules">
{
  "prerender": [{"source": "list", "urls": ["/checkout", "/about"]}],
  "prefetch": [{"source": "document", "eagerness": "moderate"}]
}
</script>
```

**Web Workers for CPU Work:** JSON parsing of large datasets, sorting/filtering large arrays, encryption operations, image manipulation, and any computation that takes >5ms — move to a Web Worker. The main thread stays free for rendering and interaction.

**WASM for Performance-Critical Paths:** Video processing, image manipulation, complex mathematical operations, compression/decompression. Rust → WASM is the current elite stack. The engine flags this as a progressive enhancement — only when JavaScript profiling proves it's the bottleneck.

---

# MODULE 10 — SEO ENGINE (REBUILT)

## 10.1 — Technical SEO Foundation (Full Depth)

**Crawl Budget Optimization:**
Search engines have a limited crawl budget per site (how many pages they'll crawl per day). For large sites, wasting budget on low-value URLs means important pages get crawled less frequently.
- Block via robots.txt: URL parameters that don't change content (`?sort=`, `?ref=`), search result pages, user profile pages that aren't indexable, admin URLs, API endpoints
- Use canonical tags to consolidate: paginated content, duplicate product pages with different URL parameters, www vs non-www, http vs https
- Fix crawl errors in Search Console weekly — 404s waste crawl budget
- Internal link equity flows through crawl paths — high-value pages should be reachable within 3 clicks from the homepage

**XML Sitemap Architecture:**
For large sites, use a sitemap index that references multiple sitemaps:
- `/sitemap-pages.xml` — Core pages (homepage, about, services, contact)
- `/sitemap-blog.xml` — All blog/article URLs (auto-generated, paginated if >50,000 URLs)
- `/sitemap-products.xml` — Product pages
- `/sitemap-images.xml` — Image sitemap for image search visibility
- `/sitemap-video.xml` — If video content exists
Each sitemap: maximum 50,000 URLs and 50MB. Include `<lastmod>`, `<changefreq>`, and `<priority>` tags. Submit to Google Search Console and Bing Webmaster Tools. Reference the sitemap index in robots.txt.

**URL Architecture Rules:**
- Descriptive, keyword-bearing, lowercase, hyphenated
- No trailing slashes inconsistency — pick one and enforce with permanent redirects
- No URL parameters for content variation that should be indexed
- Maximum URL depth: 4 levels (`/blog/category/subcategory/article/`) — deeper than this loses crawl priority
- Breadcrumb implementation in both HTML and Schema.org BreadcrumbList
- Redirect chains: Maximum 1 hop (A → B, never A → B → C). Audit and collapse all chains quarterly.

**International SEO:**
- URL structure: Subdirectories (`/en/`, `/fr/`) preferred over subdomains (`en.domain.com`) for most cases — subdirectories share domain authority
- `hreflang` tags: Every localized page has `<link rel="alternate" hreflang="fr" href="...">` for all language/region variants, plus `x-default` for unmatched locales
- Language detection: Redirect based on Accept-Language header — but always allow users to override (geo-blocked language switching is a UX and legal problem)
- Content must be actually translated — not auto-translated. Google can detect machine translation and may downrank or ignore it.

## 10.2 — Content Architecture (Topical Authority Model)

**Pillar-Cluster Architecture:**
The engine builds a topical map before any content is written:
- **Pillar Page:** The authoritative, comprehensive resource on the core topic. 2,500-4,000 words. Targets a high-volume, competitive head term. Contains an overview of all subtopics, each linking to its cluster page. This page should rank for the head term and build authority that flows to clusters.
- **Cluster Pages:** Each cluster page covers one specific subtopic in depth. 1,000-1,800 words. Targets a long-tail variation of the pillar's head term. Links back to the pillar and to related cluster pages (not in a circular pattern — in a hub-and-spoke pattern).
- **Supporting Content:** FAQ pages, glossary entries, comparison pages, case studies — all internally linked to relevant pillars and clusters.

**Keyword Cannibalization Audit:**
Multiple pages targeting the same keyword compete with each other and split ranking signals. The engine generates a keyword-to-page map. Every keyword should have exactly one "owner" page. If two pages target the same keyword: consolidate them (301 redirect), differentiate them (one targets head term, one targets a long-tail variation), or canonicalize (mark one as the primary version).

**Content Freshness Protocol:**
- Publish date and last-updated date both visible on articles — Google factors recency into rankings for time-sensitive topics
- Quarterly content audit: identify posts with declining traffic, update with fresh data, new sections, and improved internal links, then update the `lastmod` date
- Do not update the publish date when refreshing — this looks manipulative. Update `lastmod` only.

## 10.3 — Schema.org & Structured Data (Complete)

Every page type gets the appropriate schema and the engine generates the complete JSON-LD:

**Organization + WebSite (every page):** Business name, logo, social profiles, sitelinks search box potential, contact information.

**WebPage (every page):** Breadcrumb, author, publisher, date published, date modified.

**Article:** Author (linked to Person schema with credentials), publisher, headline, image, date published, date modified, word count.

**FAQPage:** Each Q&A pair — produces rich FAQ results in Google Search, takes up significant SERP real estate, and is heavily cited by LLMs.

**Product:** Name, description, image, SKU, brand, offers (price, availability, currency), aggregateRating.

**LocalBusiness:** Name, address (PostalAddress schema), telephone, openingHours, geo (lat/lng), hasMap, image, priceRange, servesCuisine (for restaurants).

**HowTo:** Step-by-step instructions with images — produces rich results.

**BreadcrumbList:** Hierarchical path from homepage to current page — appears in the SERP URL display.

**SiteLinksSearchBox:** Enables a search box within the Google Search result for your brand — requires a working sitelinks search target URL.

---

# MODULE 11 — GEO & LLM OPTIMIZATION ENGINE (REBUILT)

## 11.1 — The New Search Landscape

Traditional SEO gets you ranked in the blue-link SERP. GEO (Generative Engine Optimization) gets your content cited, paraphrased, summarized, and recommended by AI systems — ChatGPT, Claude, Gemini, Perplexity, Microsoft Copilot, Google AI Overviews (formerly SGE), and every AI-powered search surface that is rapidly replacing traditional search for informational queries.

These are fundamentally different optimization targets. A page that ranks #3 in Google may be cited frequently by LLMs. A page that ranks #1 in Google may never be cited by LLMs. The signals that influence LLM citation are partially but not entirely correlated with traditional SEO signals.

## 11.2 — AI Crawler Management

**The AI Crawler Ecosystem:**
```
GPTBot              → OpenAI (ChatGPT browsing, training)
ClaudeBot           → Anthropic (training data)
Google-Extended     → Google (Gemini training)
PerplexityBot       → Perplexity AI (real-time answers)
Bytespider          → ByteDance/TikTok AI
CCBot               → Common Crawl (feeds multiple LLMs)
FacebookBot         → Meta AI
Applebot-Extended   → Apple Intelligence
```

**Opt-in vs Opt-out Strategy:**
- Blocking GPTBot and ClaudeBot via robots.txt opts you out of training data inclusion — this reduces LLM awareness of your brand and content long-term
- Allowing PerplexityBot and Google's crawlers for AI Overviews is recommended for almost all sites — these drive direct citation and traffic
- The engine's recommendation: allow all AI crawlers unless there is a specific IP or competitive reason not to. Being in training data is positive exposure.

**robots.txt for AI Era:**
```
User-agent: GPTBot
Allow: /blog/
Allow: /resources/
Disallow: /dashboard/
Disallow: /checkout/

User-agent: PerplexityBot
Allow: /

User-agent: *
Disallow: /admin/
Disallow: /api/
```

## 11.3 — Citation Architecture

**What Gets Cited:** LLMs disproportionately cite content that is: factually specific (exact numbers, dates, named entities), clearly attributed (byline, organization, credentials), directly answering a question (question as heading, answer in first sentence), and structured for machine parsing (tables, lists, definition patterns).

**Question-First Content Architecture:**
Every article and resource page is structured around explicit questions. The H2/H3 headings are not descriptive summaries — they are the exact questions users ask. "What is X?" "How does X work?" "What is the difference between X and Y?" "What are the best X for Y?" This directly matches the query format that LLMs use when searching for citation sources.

**Definition Density:** Glossary entries and definitional content are cited heavily by LLMs. The engine recommends a resource hub with: technology glossaries, "what is X" definitions for every relevant term in your industry, comparison pages ("X vs Y: what's the difference"). These pages have high LLM citation rates and also rank well for informational queries.

**Data Originality Premium:** Original research, proprietary surveys, original datasets, and original analysis are the highest-value citation sources for LLMs. A page with original data (even a small survey of 100 people with a clear methodology) is cited dramatically more often than a page synthesizing other sources. The engine recommends: annual industry surveys, internal data reports (anonymized), benchmark reports, and original analysis of public datasets.

**Answer Engine Optimization (AEO):**
Perplexity, Google AI Overview, and Bing Copilot are answer engines — they synthesize answers from multiple sources and may or may not show the sources. Optimization for these requires:
- Direct answer in the first paragraph (don't bury the lede)
- Supporting evidence in the second paragraph
- Nuance, caveats, and alternatives in subsequent paragraphs
- Conclusion that restates the answer differently

This is the opposite of traditional SEO copywriting (which often buries the answer to keep users reading). For answer engines, you want the answer immediate and unambiguous.

## 11.4 — Entity Establishment Protocol

**What Entities Are:** Google and LLMs understand the web through the lens of entities — named things with attributes and relationships. Your brand, key personnel, products, and location are all entities. Being recognized as an entity in Google's Knowledge Graph means your brand exists independently of any single page — it can be cited, understood, and referenced across contexts.

**Entity Building Actions:**
1. Wikipedia article (for organizations of sufficient notability — follow Wikipedia notability guidelines exactly or it will be deleted)
2. Wikidata entry (easier than Wikipedia, directly feeds Google Knowledge Graph and LLMs)
3. Google Knowledge Panel claim (via Google Search Console once the panel appears)
4. Consistent NAP (Name, Address, Phone) across every web presence — exact same format everywhere
5. LinkedIn company page, Crunchbase profile, industry directory listings — all with consistent entity information
6. Press coverage on authoritative sites — even a small press mention on a reputable domain adds entity recognition
7. Author entities: Key content authors should have personal Google Knowledge Panels — built via authored articles with author schema, social profiles linked, Wikipedia/Wikidata entries if applicable

---

# MODULE 12 — API DESIGN ENGINE

This was completely missing.

## 12.1 — RESTful API Design Principles

**Resource Naming:** Nouns, not verbs. Plural. `/users`, not `/getUsers`. `/orders/{id}/items`, not `/getOrderItems?orderId={id}`. Resources model the domain, not the operations.

**HTTP Method Semantics:**
- `GET` — Read, idempotent, safe (no side effects), cacheable
- `POST` — Create a new resource, or trigger an action that can't be expressed as a resource mutation
- `PUT` — Full replacement of a resource (idempotent — same request twice has same result as once)
- `PATCH` — Partial update (send only the fields being changed — JSON Merge Patch or JSON Patch RFC)
- `DELETE` — Remove a resource (idempotent)
- `HEAD` — Same as GET but no body — useful for checking if a resource exists or its headers
- Never use `GET` for operations that have side effects

**Status Code Semantics:**
2xx success, 3xx redirect, 4xx client error, 5xx server error. But within each range, precision matters. `400 Bad Request` (malformed request), `401 Unauthorized` (not authenticated — misleading name), `403 Forbidden` (authenticated but not authorized), `404 Not Found`, `409 Conflict` (state conflict — e.g., email already exists), `422 Unprocessable Entity` (validation failure — preferred over 400 for semantic errors), `429 Too Many Requests` (rate limited — always include `Retry-After` header), `503 Service Unavailable` (with `Retry-After`).

**API Versioning Strategy:**
URL versioning (`/api/v1/`) is the most explicit and least surprising. Header versioning (`Accept: application/vnd.myapi.v1+json`) is more RESTful but less discoverable. Query parameter versioning (`?version=1`) is the least preferred. The engine uses URL versioning as the default. Breaking changes increment the major version. Deprecation notice is sent via `Deprecation` and `Sunset` response headers for 6 months before a version is retired.

## 12.2 — GraphQL Security (The Attack Surface Most Miss)

If using GraphQL, the engine applies:
- **Query depth limiting:** Prevent deeply nested queries that can exponentially increase DB calls
- **Query complexity analysis:** Assign a cost to each field, reject queries that exceed the complexity budget
- **Field-level authorization:** Just because a type is accessible doesn't mean every field is — check authorization at the resolver level for every sensitive field
- **Introspection disabled in production:** Schema introspection allows attackers to map your entire API. Disable it or restrict to authenticated admin users only.
- **Persisted queries:** Only allow pre-registered query IDs in production — eliminates arbitrary query execution from attackers
- **Batching limits:** Rate limit by query count within a batched request, not just by HTTP request

---

# MODULE 13 — DATABASE ARCHITECTURE ENGINE

Also completely missing before.

## 13.1 — Schema Design Principles

**Normalization Level:** Third Normal Form (3NF) as baseline. Denormalize deliberately for read performance where query patterns justify it — and document every denormalization decision with the reason.

**Indexing Strategy:**
- Index every foreign key (the most commonly missed index — JOIN operations on unindexed FK columns cause full table scans)
- Index every column used in WHERE, ORDER BY, and GROUP BY with significant cardinality
- Composite indexes: column order matters — most selective column first, then the column used in range queries
- Partial indexes: index only the rows you query (e.g., `WHERE deleted_at IS NULL` — index only active records)
- Cover indexes: include all columns needed by a query in the index itself to avoid table heap lookups
- Index maintenance: Unused indexes waste write performance and storage — audit and remove them quarterly

**N+1 Problem Prevention:**
The N+1 query problem (fetching a list of N items, then making N individual queries for related data) is the most common ORM-caused performance disaster. The engine enforces: eager loading of relationships when they'll be used, DataLoader pattern for batching and caching in GraphQL resolvers, query analysis in development mode to detect N+1 patterns before they hit production.

## 13.2 — Database Scaling Patterns

**Vertical Scaling:** Increase CPU/RAM on the primary instance. Works up to a point, then becomes expensive and has a ceiling.

**Read Replicas:** Distribute read traffic across replicas. The engine routes: all writes to primary, all reads that can tolerate slight lag to replicas, all reads that require consistency (immediately after a write) to primary. Use the read replica for analytics queries without impacting the primary.

**Sharding:** Partition data horizontally across multiple databases. Applied when a single primary (even heavily vertimized) cannot handle write volume. The engine recommends avoiding sharding until you genuinely need it — it adds enormous operational complexity. PlanetScale's approach (Vitess-based sharding with foreign key constraints at the application layer) is the current recommendation for teams that need sharding without the full complexity.

**Connection Pooling:** PgBouncer for PostgreSQL. HikariCP for Java/JVM services. The pool size formula: `(num_cores × 2) + effective_spindle_count`. Most applications wildly over-provision connection pools, causing DB connection exhaustion.

---

# MODULE 14 — TESTING & QA ENGINE

Completely missing from v1.

## 14.1 — Testing Strategy (The Testing Trophy)

The Testing Trophy (Kent C. Dodds, not the pyramid):
- **Static Analysis (ESLint, TypeScript, Prettier):** Catches errors before tests run. Zero cost. Maximum return. The engine enforces strict TypeScript — no `any`, no implicit `any`, `noUncheckedIndexedAccess` enabled.
- **Unit Tests:** Individual functions and utilities. Low cost, fast. Target: pure functions, utilities, complex business logic, state reducers. Not UI components.
- **Integration Tests:** Components with their dependencies, API routes with database interaction, feature flows. This is the largest investment — the highest ROI layer.
- **E2E Tests (Playwright):** Critical user journeys only — signup, login, checkout, core product flow. Slow and expensive. Don't cover every scenario here.

**Visual Regression Testing:**
For UI components, screenshot comparison catches visual regressions that unit tests miss. Chromatic (Storybook integration), Percy, or Playwright visual comparison. Run on every PR — visually changed components require explicit sign-off.

**Accessibility Testing in CI:**
`axe-core` integrated into E2E tests — automatically catches WCAG AA violations on every page tested. `jest-axe` for component-level accessibility testing. This doesn't catch everything, but it catches ~57% of all accessibility issues automatically.

---

# MODULE 15 — DEVOPS, CI/CD & INFRASTRUCTURE ENGINE

## 15.1 — CI/CD Pipeline Architecture

**Every PR triggers:**
1. Type checking (TypeScript — zero errors gate)
2. Linting (ESLint — zero warnings gate for new code)
3. Unit tests (>80% coverage gate on new code)
4. Integration tests
5. Bundle size check (regression gate — fail if bundle grows > 5%)
6. Security scanning (Snyk, npm audit)
7. Accessibility audit (axe-core)
8. Visual regression (Chromatic)
9. Preview deployment (Vercel preview, Netlify deploy preview)

**Every merge to main triggers:**
1. All above
2. E2E tests against preview deployment
3. Performance audit (Lighthouse CI — fail if Core Web Vitals drop)
4. Production deployment (blue-green or canary)

**Blue-Green Deployment:** Two identical production environments (blue and green). Traffic points to blue. Deploy new version to green. Test green. Switch traffic to green instantly. Blue becomes the rollback target. Zero downtime deployments.

**Canary Deployment:** Route 5% of traffic to new version. Monitor error rates and performance metrics. Gradually increase to 25%, 50%, 100%. Automatic rollback if error rate exceeds threshold.

## 15.2 — Monitoring & Observability Stack

**The Three Pillars of Observability:**
- **Logs:** What happened — structured JSON, searchable, correlatable via trace_id. Tools: Datadog Logs, Grafana Loki, AWS CloudWatch Logs.
- **Metrics:** How the system is performing — numerical measurements over time. RPS, latency percentiles (p50, p95, p99), error rates, DB query time, cache hit rates. Tools: Prometheus + Grafana, Datadog Metrics.
- **Traces:** Why it happened — distributed traces showing the full path of a request through every service. Tools: Jaeger, Tempo, Datadog APM.

**Real User Monitoring (RUM):** Measure Core Web Vitals from real users in production, not just lab conditions. Segment by: device type, geographic region, connection speed, browser. Tools: Vercel Analytics, Cloudflare Beacon, custom OpenTelemetry.

**Synthetic Monitoring:** Scheduled automated tests that hit your production site every 1-5 minutes from multiple geographic regions. Catches outages and performance degradation before users report it. Tools: Checkly, Datadog Synthetics.

**Error Monitoring:** Sentry as the default. Every unhandled error and unhandled promise rejection is captured, grouped, and alerted. Before errors reach Sentry, they pass through a PII scrubber that masks personal data.

---

# MODULE 16 — ANALYTICS & CONVERSION RATE OPTIMIZATION ENGINE

## 16.1 — Analytics Architecture

**Event Taxonomy Design:** Before implementing analytics, the engine designs a complete event taxonomy — every meaningful user action has a named event with defined properties. This is designed upfront, not retrofitted. Events have: verb_noun naming (`signup_completed`, `checkout_abandoned`, `feature_viewed`), required properties (user_id if authenticated, session_id, timestamp, page_url), and event-specific properties.

**Privacy-First Analytics:**
With GDPR, CCPA, and increasing browser tracking protection, the engine recommends:
- Server-side analytics tracking (no client-side JavaScript that can be blocked by ad blockers)
- First-party cookies only (set by your domain, not third-party)
- IP anonymization by default
- Cookie consent prior to any tracking (proper consent management platform — OneTrust, Cookiebot, or open-source Klaro)
- Self-hosted analytics consideration: Plausible (privacy-friendly, no cookies, GDPR compliant out of the box), PostHog (open-source, self-hostable, full feature set)

## 16.2 — CRO (Conversion Rate Optimization)

**Above the Fold Protocol:** The most valuable real estate on a page. The engine's rules:
- Single, clear value proposition — what you do, who it's for, why it matters — in one sentence
- One primary CTA — not three "primary" buttons
- Visual proof element — logo wall, testimonial, metric — something that reduces skepticism immediately
- Zero navigation that takes users away from the conversion flow (on landing pages)
- Load time under 1.5 seconds (every 100ms delay reduces conversion rate by measurable percentage)

**CTA Design Psychology:**
- Use first-person copy: "Start my free trial" outperforms "Start your free trial" consistently
- Eliminate risk: "No credit card required," "Cancel anytime," "Free forever plan" — objection handling adjacent to the CTA
- Specificity: "Get started" is weak. "See my dashboard" or "Calculate my savings" creates anticipation of a specific outcome.
- Color: CTAs should use the highest-contrast color in the palette. Not necessarily the brand color. The "button color" question is less important than the "does it have contrast and visual weight" question.

**A/B Testing Protocol:** The engine establishes a testing framework before running tests:
- Minimum detectable effect: what change in conversion rate is worth detecting? (1% change requires much larger sample than 10% change)
- Statistical significance target: 95% confidence minimum, 99% for high-traffic decisions
- One variable at a time — multivariate testing requires exponentially more traffic
- Test duration: minimum 2 full business cycles (2 weeks minimum) to account for day-of-week effects
- Document every test: hypothesis, variant, result, and the decision made

---

# THE MASTER ARCHITECTURE — FINAL CONNECTED VIEW

```
NEXUS-WEB v2.0 — Elite Architecture
│
├── INTELLIGENCE LAYER (Pre-Design)
│   ├── M01: UX Brainstorm & Information Architecture
│   └── M16: Analytics Foundation & CRO Setup
│
├── DESIGN SYSTEM LAYER
│   ├── M02: Color, Aesthetic & Visual Language
│   ├── M03: Typography System
│   └── M06: Motion & Animation
│
├── BUILD LAYER
│   ├── M04: Responsiveness & Viewport
│   ├── M05: Component Architecture & Tokens
│   └── M07: Accessibility (A11Y)
│
├── BACKEND LAYER
│   ├── M08: Security (11 Layers)
│   ├── M09: Performance
│   ├── M12: API Design
│   └── M13: Database Architecture
│
├── INFRASTRUCTURE LAYER
│   ├── M14: Testing & QA
│   └── M15: DevOps, CI/CD & Monitoring
│
└── GROWTH LAYER
    ├── M10: SEO (Technical + Content)
    └── M11: GEO & LLM Optimization
```

---

## QUALITY GATES (THE REAL ONES)

### Design Gate:
- WCAG 2.2 AA passes on every color combination
- Zero components without a defined error/empty/loading state
- Every interactive element has keyboard + screen reader support
- No animation without `prefers-reduced-motion` alternative
- LCP element is identified and explicitly preloaded

### Code Gate:
- TypeScript strict mode: zero errors, zero `any`
- ESLint: zero warnings on new code
- All API inputs have schema validation
- Zero raw SQL string concatenation anywhere
- Zero secrets in source code (automated git secret scanning)

### Performance Gate:
- Lighthouse: Performance > 90, Accessibility > 90, Best Practices > 90, SEO > 90
- Core Web Vitals: all green in CrUX data (real user data, not just lab)
- JS bundle: < 150kb gzipped for initial load
- No render-blocking resources in `<head>`

### Security Gate:
- OWASP Top 10 checklist signed off
- Security headers score: A+ on securityheaders.com
- CSP with no `unsafe-inline` or `unsafe-eval`
- All dependencies: zero high/critical CVEs
- Penetration test completed before first public launch

### SEO Gate:
- All pages: unique title (50-60 chars), unique description (150-160 chars)
- All images: descriptive alt attributes
- Structured data validates in Google's Rich Results Test
- No broken internal links (automated check in CI)
- Sitemap submitted and indexed in Search Console
- LCP image preloaded (SEO + performance overlap)

### GEO Gate:
- All key pages: direct answer in first paragraph
- FAQ schema on applicable pages
- Original data or research on at least the pillar pages
- Entity information consistent across all web properties
- AI crawler directives correct in robots.txt

---

This is the complete, rebuilt, elite architecture. Sixteen modules. Every module goes to the depth that the concept requires. Nothing is named without being defined. Nothing is defined without explaining how it produces a decision.

When you're ready to build the actual prompt engine from this, we start with the shared blueprint layer and build outward — same NEXUS methodology you already know, applied to this expanded module set.