# Design System: Threshold — The Informed Ledger
**Project ID:** 2487341873075887444
**Approved Screen:** City Selection Landing (screen ID: c022d108e29341c4b63f111be1851560)

---

## 1. Visual Theme & Atmosphere

Threshold reads like a bespoke supplement to a high-end European publication — think *Monocle* meets *The Financial Times*. The aesthetic philosophy is "The Financial Archivist": data is curated, not merely displayed. The experience is calm, authoritative, and warm — never frantic, never clinical.

The landing page establishes the tone with full-bleed atmospheric photography (European city rooftops at golden hour) behind a dark overlay, creating a cinematic backdrop. Inner calculator screens shift to a warm cream paper ground, where the photography gives way to editorial precision. The system relies on **typographic contrast** and **tonal layering** rather than colour or shadow to create hierarchy. Borders are felt rather than seen.

**Mode:** Light (cream ground) for calculator screens. Dark photo overlay for the landing page only.
**Density:** Generous and airy. Every section gets more padding than feels strictly necessary. Negative space is a design element, not dead space.

---

## 2. Color Palette & Roles

### Application Ground
- **Warm Cream Paper (`#fbf9f5`)** — The page canvas. Mimics heavy uncoated paper stock. Used for all calculator screen backgrounds.
- **Crisp White (`#ffffff`)** — Primary content containers and cards. Creates an "ink on paper" feel against the cream ground.

### Text
- **Deep Charcoal Warm (`#31332e`)** — All body text and headings on light backgrounds. Never pure black.
- **Warm Stone (`#5d605a`)** — Secondary text, labels, captions, metadata. Slightly recedes from primary text.

### Structure & Interaction
- **Stony Charcoal (`#625d5b`)** — Primary interactive elements, active states, structural accents.
- **Muted Slate (`#546073`)** — Trust and data indicators. Used sparingly for positive financial signals, trends, or tertiary actions.
- **Warm Mid-Grey (`#797c75`)** — Visible outlines when two identical surfaces meet.
- **Ghost Border Warm (`#b1b3ab`)** — Borders at 20% opacity. Should be felt, not seen.

### Surface Tiers (Tonal Layering)
- **Level 0 — Page Ground:** Warm Cream (`#fbf9f5`)
- **Level 1 — Secondary Sections:** Warm Vellum (`#f5f4ef`) — hover states, section backgrounds
- **Level 2 — Primary Cards:** Crisp White (`#ffffff`) — main content containers
- **Level 3 — Subtle Containers:** Warm Linen (`#eeeee8`) — input backgrounds, table rows
- **Level 4 — High-contrast Containers:** Cool Stone (`#e8e9e1`) — selected states, active rows

### Semantic
- **Error / Overspend (`#9e422c`)** — Warm terracotta red for negative affordability signals. Typography remains calm (`body-sm`) even when using error colour.

### Landing Page (Photo Overlay Only)
- **Photo Overlay:** `bg-stone-900/60 mix-blend-multiply` + gradient `from-transparent to-stone-950/90`
- **Frosted Glass Cards:** `bg-white/25 backdrop-blur-[24px] border border-white/40`
- **Text on Photo:** Stone-50 (`#fafaf9`) for primary, Stone-300 (`#d6d3d1`) for secondary, Stone-400 (`#a8a29e`) for tertiary/labels

---

## 3. Typography Rules

**Two font families. No others.**

### Newsreader (Serif) — Headlines & Display
- Used for: hero headlines, section titles, wordmark, financial totals presented as editorial statements
- The signature move: **mix regular and italic within the same headline.** "The real cost of *moving out*" — first line regular, second line italic. Conveys a journalistic, authored quality.
- Weights in use: 400 (regular) and 500 (medium). Italic variants of both.
- Letter-spacing: `tracking-tight` for large display. `tracking-wide` for the wordmark.
- Never use Newsreader for body text, labels, or numbers.

### Inter (Sans-Serif) — Body, Labels & Numbers
- Used for: all body text, form labels, metadata, financial figures
- **Critical for numbers:** Use Inter with tabular lining figures so financial columns align perfectly.
- Labels: semi-bold (600–700), uppercase, wide letter-spacing (`tracking-wider` or `tracking-widest`)
- Body: regular (400), relaxed line-height (`leading-relaxed`)
- Never use Inter for section headlines or editorial statements.

### Scale Reference
- Hero display: `text-5xl md:text-7xl` (Newsreader)
- Section headline: `text-3xl` (Newsreader)
- Financial total (hero number): `text-4xl` (Newsreader or Inter tabular)
- City card name: `text-2xl md:text-3xl` (Newsreader)
- Body / explanation: `text-base md:text-lg` (Inter)
- Label / metadata: `text-sm` uppercase (Inter)
- Caption / footnote: `text-[10px]` uppercase wide-tracking (Inter)

---

## 4. Component Stylings

### Wordmark / Logo
- "Threshold" in Newsreader italic, 2xl, white on photo / deep charcoal on light
- No icon. Text only. Left-aligned always.

### Navigation
- Wordmark only on the landing page — no nav links
- On calculator screens: wordmark left + city name and "Change city" right, one line, minimal

### City Selection Cards (Landing Page)
- Frosted glass: `bg-white/25 backdrop-blur-[24px]`
- Border: `border border-white/40` — 1px white at 40% opacity
- Shape: **Sharp, squared-off edges — 0px border-radius. Absolute non-negotiable.**
- Width: `md:w-[280px]`, full-width on mobile
- Padding: `p-6 md:p-8`
- Hover: border brightens to `hover:border-stone-200/40`, arrow transitions from stone-400 to stone-50
- Transition: `transition-all duration-300` — 300ms, no easing spring or bounce

### Content Cards (Calculator Screens)
- Background: Crisp White (`#ffffff`)
- No drop shadow. Use tonal background shift to imply elevation.
- Ghost border only when two white surfaces meet: `border border-outline-variant/20`
- Shape: 0px border-radius. Sharp edges always.
- Padding: generous — minimum `p-6`, prefer `p-8`

### Buttons
- **Primary:** `0px` radius, Stony Charcoal (`#625d5b`) background, `on-primary` (#fef6f2) text. Rectangular.
- **Secondary:** `0px` radius, ghost border outline (`outline-variant`), deep charcoal text.
- **Tertiary / Text:** No background, no border. Underline appears on hover only. Label-style sizing.
- No icons in buttons unless navigational (arrow only).

### Input Fields
- Style: Underline-only or ghost box using `surface-container-high` (`#e8e9e1`) as background
- Focus state: bottom border transitions from `outline-variant` to `primary`. No glow, no ring.
- Label: Inter uppercase, small, wide-tracking, `on-surface-variant` colour
- Number inputs: Inter tabular lining, right-aligned, currency prefix/suffix in secondary text colour
- Shape: 0px radius. No rounded inputs.

### Section Dividers
- **No horizontal line dividers in lists.** Use `16px–24px` vertical whitespace only.
- Section separation: shift from `background` to `surface-container-low` — let tonal change do the work.
- The ghost border (`outline-variant` at 20% opacity) is used only when two identical surface colours meet.

### Financial Totals
- Upfront total + monthly total are hero numbers — use `display-sm` or larger (Newsreader or Inter tabular)
- Surround with generous whitespace. The number should land, not compete.
- Positive surplus: Muted Slate (`#546073`)
- Negative / warning: Warm Terracotta (`#9e422c`) — but keep surrounding typography calm

### Data Labels
- All cost category labels: Inter, uppercase, `text-sm`, `tracking-wider`, `on-surface-variant` colour
- Never bold a label that has a number next to it — let the number carry the visual weight

---

## 5. Layout Principles

### The Breathing Rule
If you think there's enough padding, add 8px more. Generous whitespace is the primary signal of quality in this system. Cramped layouts undermine the editorial authority the design is trying to establish.

### Tonal Sectioning (Not Borders)
Define page sections by shifting the surface tier, not by drawing a line. `background` → `surface-container-low` → `surface-container-lowest` is the depth grammar.

### Grid
- Max width: `max-w-7xl` (1280px) centered with `mx-auto`
- Horizontal padding: `px-6` mobile, `px-8` desktop
- Calculator split layout: left 55% map, right 45% scrollable config panel

### Vertical Rhythm
- Between major sections: `py-24 md:py-32`
- Between headline and subheading: `space-y-6`
- Between subheading and city cards: `md:mb-24 md:mb-36` — substantial breathing room
- Between list items: `16px–24px` gap, never dividers

### Transitions & Motion
- All transitions: `transition-all duration-300` — 300ms simple fade or colour shift
- No spring, no bounce, no pulse, no scale transforms
- Hover on arrows: translate-x 4px max, smooth
- Modal/panel appearance: vertical slide + fade, 200ms

### Sharp Edges — The Absolute Rule
**Every `border-radius` value in the system is `0px`.** This is the single most important implementation detail. Rounded corners convey approachability and softness; sharp edges convey precision and authority. This tool deals with financial reality — it should feel like a document, not an app.

---

## 6. Stitch Generation Notes

When prompting Stitch for new screens in this project, always include:

```
DESIGN SYSTEM (REQUIRED):
- Platform: Web, Desktop-first
- Theme: Light, warm, editorial — "The Financial Archivist"
- Background: Warm Cream Paper (#fbf9f5)
- Surface/Cards: Crisp White (#ffffff)
- Primary Text: Deep Charcoal Warm (#31332e)
- Secondary Text: Warm Stone (#5d605a)
- Accent/Interactive: Stony Charcoal (#625d5b)
- Data/Trust Accent: Muted Slate (#546073)
- Error/Overspend: Warm Terracotta (#9e422c)
- Typography Display: Newsreader serif — mix regular + italic in same headline
- Typography Body/Labels/Numbers: Inter sans-serif — tabular lining for all numbers
- Border Radius: 0px everywhere — sharp squared edges, no exceptions
- Borders: Ghost borders only (outline-variant #b1b3ab at 20% opacity)
- Shadows: None on standard components. Ambient only on floating modals (40px blur, 4% opacity)
- Spacing: Generous — always add 8px more than feels necessary
- Transitions: 300ms simple fade. No spring, bounce, or scale.
- Dividers: Never use horizontal lines. Use vertical whitespace and tonal surface shifts.
```

**Stitch Project ID:** `2487341873075887444`
**Reference Screen:** `projects/2487341873075887444/screens/c022d108e29341c4b63f111be1851560`
