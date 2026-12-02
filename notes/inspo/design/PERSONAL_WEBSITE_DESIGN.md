---
name: Philipp Huynh
description: A living log of attempts, failures, and wins — one builder's unedited record.
colors:
  electric-periwinkle: "#4D66FF"
  white-canvas: "oklch(1 0 0)"
  dark-ink: "oklch(0.25 0.04 240)"
  anthracite-night: "oklch(0.22 0.01 250)"
  slate-haze: "oklch(0.5 0.03 240)"
  ghost-border: "oklch(0.922 0 0)"
  surface-muted: "oklch(0.97 0.005 240)"
  card-dark: "oklch(0.26 0.01 250)"
typography:
  display:
    fontFamily: "DM Sans, sans-serif"
    fontSize: "1.6rem"
    fontWeight: 400
    lineHeight: 1.7
    letterSpacing: "normal"
  body:
    fontFamily: "DM Sans, sans-serif"
    fontSize: "1.4rem"
    fontWeight: 400
    lineHeight: 1.7
    letterSpacing: "normal"
  body-sm:
    fontFamily: "DM Sans, sans-serif"
    fontSize: "1.2rem"
    fontWeight: 400
    lineHeight: 1.8
  label:
    fontFamily: "DM Sans, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.5
  caption:
    fontFamily: "DM Sans, sans-serif"
    fontSize: "0.9rem"
    fontWeight: 400
    lineHeight: 1.6
rounded:
  pill: "9999px"
  card: "1.5rem"
  item: "1rem"
  base: "0.625rem"
  icon: "0.375rem"
spacing:
  section: "2.5rem"
  card-pad: "2rem"
  gap: "1.5rem"
components:
  link-blue:
    textColor: "{colors.electric-periwinkle}"
    backgroundColor: "transparent"
  collapse-button:
    backgroundColor: "oklch(1 0 0)"
    textColor: "oklch(0.25 0.04 240)"
    rounded: "{rounded.pill}"
    padding: "0.5rem 1.25rem"
  collapse-button-hover:
    backgroundColor: "#e8edff"
    textColor: "{colors.electric-periwinkle}"
  card-default:
    backgroundColor: "{colors.white-canvas}"
    rounded: "{rounded.card}"
    padding: "{spacing.card-pad}"
  contact-card:
    backgroundColor: "{colors.white-canvas}"
    rounded: "{rounded.item}"
    padding: "1.25rem 1.5rem"
  contact-card-hover:
    textColor: "{colors.electric-periwinkle}"
---

# Design System: Philipp Huynh

## 1. Overview

**Creative North Star: "The Honest Log"**

This system is built around a single premise: record what happened. The site reads like a captain's log — chronological, unedited, with no performance layer between content and reader. Failures sit in the same font weight as wins. The interface does not make anything look bigger than it is. Decoration that obscures that posture is prohibited.

The visual language is restrained by design, not by lack of ambition. White canvas, one geometric sans-serif (DM Sans), and one committed action color (Electric Periwinkle, #4D66FF) do all the work. Nothing competes with the content. The content IS the brand — a multi-decade record of violin, CS, Korea, fitness, photography, hackathons lost and won.

Dark mode is equal-weight: the dark surface (Anthracite Night, oklch(0.22 0.01 250)) is intentional, not a CSS toggle. The same typographic hierarchy and weight distribution carry through both modes.

**Key Characteristics:**
- Single-family typography (DM Sans) achieving hierarchy through size alone, never weight
- One accent color (Electric Periwinkle) deployed sparingly and consistently
- Cards as structural containers — never decorative, never nested
- Ambient shadows only — surfaces breathe but don't stack
- Italic Electric Periwinkle section titles as the primary visual signature
- Inline icon-in-text as a distinctive, tilted navigation gesture unique to this system

## 2. Colors

The palette is Restrained: one saturated action color against a nearly achromatic neutral field. The neutrals carry a deliberate cool tilt (hue 240–250) in both modes — too subtle to name as "blue," strong enough to distinguish the palette from generic white/gray.

### Primary
- **Electric Periwinkle** (#4D66FF / oklch(~0.49 0.22 271)): The sole action color. Applied to links, hover borders, italic section title text, focus rings, and interactive chevrons. Its rarity is the point — when something is this color, it matters. Never applied to body text or decorative surfaces.

### Neutral
- **White Canvas** (oklch(1 0 0) / #ffffff): Light mode background. Pure white — no warm tint, no cream drift. The "Honest Log" does not soften its pages.
- **Dark Ink** (oklch(0.25 0.04 240) / approx. #2e3251): Primary text in light mode. Slightly cool, not pure black — deliberate without being harsh.
- **Anthracite Night** (oklch(0.22 0.01 250) / approx. #222328): Dark mode page background. Card surfaces step to oklch(0.26 0.01 250) — barely distinguishable, but structured.
- **Slate Haze** (oklch(0.5 0.03 240) / approx. #6b7390): Muted foreground — dates in the story timeline, secondary labels, metadata. The voice of the supporting cast.
- **Ghost Border** (oklch(0.922 0 0) / approx. #ebebeb): Hairline card borders and dividers in light mode. Achromatic.
- **Surface Muted** (oklch(0.97 0.005 240) / approx. #f5f5f9): Hover state backgrounds on interactive list rows. Barely visible blue-tinted off-white.

**The One Voice Rule.** Electric Periwinkle applies to one surface role at a time — links, or italic titles, or hover borders — never all simultaneously. Its scarcity is its meaning. Every additional usage dilutes it.

## 3. Typography

**Body / Display Font:** DM Sans (geometric sans-serif, Google Fonts)
**Note:** A single family carries the entire system. No display/body contrast axis, no paired serif. The italic variant in Electric Periwinkle is the only typographic departure.

**Character:** DM Sans reads as direct, unaffected, and slightly rounded. It suits a site that refuses polish. The italic variant — used exclusively for section titles — signals a chapter opening without requiring a second typeface. This is a deliberate constraint, not a limitation.

### Hierarchy
- **Display** (400, 1.6rem / 1.4rem on sm, line-height 1.7): Homepage narrative text — the opening paragraphs. Used inline with icon elements at larger sizes.
- **Body** (400, 1.4rem / 1.4rem on sm, line-height 1.7): Continuation prose. The primary reading voice across all pages. Maximum ~65ch line length (max-w-[864px] container).
- **Body-SM** (400, 1.2rem, line-height 1.8): Secondary content — subtitles, footer links, contact card hints.
- **List Detail** (400, 1.1rem, line-height 1.5–1.7): Story timeline entries, work experience bullets. Intentionally smaller than body to signal supporting register.
- **Label** (400, 1rem, line-height 1.5): Navigation items, back links, metadata rows.
- **Caption** (400, 0.9rem, line-height 1.6): Timeline dates (in Slate Haze), tech stack icon labels.

**The Italic Signature Rule.** Section titles — "defined by my failures," "because I tried," "cool places i worked at" — are always italic, font-weight 500, Electric Periwinkle (#4D66FF), and always lowercase. They are never uppercase, never tracked, never in any other color. This italic mark is the system's primary brand gesture. Diluting it with tracked all-caps or a different color collapses the visual identity.

**The Weight-is-Size Rule.** Hierarchy is achieved through size, not weight. No bold headings; no 700-weight display text. When more emphasis is needed, go larger or change color — never heavier.

## 4. Elevation

This system is ambient-first. Surfaces breathe; they do not stack.

Shadows exist to lift content gently from the page — not to signal hierarchy between surfaces. A shadowed card and an unshadowed card are not at different z-levels; they are the same surface with and without presence. The shadow's job is air, not architecture.

Dark mode makes shadows more prominent against dark backgrounds, so values are slightly stronger in `.dark` but remain diffuse and sourceless.

### Shadow Vocabulary
- **Card ambient** (`0 8px 24px rgba(0,0,0,0.06)` / dark: `0 8px 24px rgba(0,0,0,0.45)`): Applied to all card-default containers. Diffuse, no visible light source. Adds presence without depth.
- **Icon ambient** (`0 2px 8px rgba(0,0,0,0.08)`): Applied to inline icon images. Barely visible. Separates the icon from inline text flow.
- **Contact hover** (`0 10px 24px rgba(77,102,255,0.18)`): The only colored shadow in the system. Applied to contact cards on hover — periwinkle-tinted glow that echoes the border color shift.
- **Dock shadow** (`0 6px 20px rgba(0,0,0,0.18)`): The navigation dock. Stronger vertical presence, but still non-directional.

**The Flat-By-Default Rule.** Cards rest flat. No hover shadow escalation, no lifted state. The exception is contact cards — their hover shadow is a deliberate interaction signal, not a default elevation pattern.

## 5. Components

### Navigation — Bottom Dock (Signature Component)
The macOS-style pill fixed at the viewport bottom is the system's most distinctive element. It is the only surface with backdrop-blur, and the only navigation pattern.

- **Shape:** rounded-full (pill), fixed bottom-6 centered
- **Background:** white/70 (light) / black/70 (dark), backdrop-blur-xl
- **Border:** 1px solid black/10 (light) / white/10 (dark)
- **Icons:** 16px Lucide icons in 36×36px tap targets (`group relative inline-flex h-9 w-9 items-center justify-center`)
- **Hover:** Icon lifts (-translate-y-0.5) and scales (scale-110), color shifts to Electric Periwinkle (200ms)
- **Tooltip:** Absolute, bottom-full, rounded-md, black on white / white on black; appears on hover and focus-visible

### Cards
Structural containers for content sections. Not clickable by default. Never nested.

- **Shape:** rounded-3xl (24px)
- **Background:** White Canvas (light) / oklch(0.26 0.01 250) (dark)
- **Border:** 1px solid Ghost Border
- **Shadow:** Card ambient
- **Padding:** 2rem (card-pad); reduces to 1.75rem on sm, 1.5rem on 420px

### Inline Icon Links (System Signature)
The most identifiable interaction in the system: app icon images (46px, rounded-md) embedded inline within prose text with a personality tilt that corrects on hover.

- **Icon size:** 46px (40px on sm, 36px on 420px)
- **Corner:** rounded-md (~6px)
- **Shadow:** Icon ambient
- **Default state:** Alternating -rotate-[8deg] (left tilt) or rotate-[6deg] (right tilt)
- **Hover state:** rotate-0 — the tilt straightens (200ms ease)
- **Mobile:** No rotation (max-sm: rotate-0), no transition — respects pointer absence
- **Tooltip:** Absolute, bottom-full, rounded-full, border-border bg-background, 0.8rem, appears on hover and focus-within

**The Tilt Rule.** Every inline icon carries a personality tilt and an accompanying tooltip. No icon without both. The tilt and the tooltip are a unit — they represent the system's willingness to have a small, specific opinion.

### Italic Section Titles
A visual section marker, not a heading tag role. Always italic, always Electric Periwinkle, always lowercase. The paragraph equivalent of a chapter-open pull quote.

- **Element:** `<h2>` with `font-medium italic text-[#4D66FF]`
- **Size:** 1.5rem (1.2rem on 420px)
- **Never:** uppercase, tracked, any other color, any other weight

### Story Timeline Entries
Two-column prose: fixed-width date (Slate Haze) + full-width text (Dark Ink or Electric Periwinkle link). No icons, no bullets, no markers.

- **Date column:** 96px fixed (84px on 420px), 1.1rem caption, Slate Haze, `shrink-0`
- **Text column:** 1.1rem, foreground; linked text uses `text-[#4D66FF] underline underline-offset-2 decoration-1`
- **Row gap:** 0.75rem (gap-3)
- **Section gap:** 3rem (gap-12)

### Collapse Buttons
Pill-shaped disclosure controls. Used on tech stack expand/fold and work experience bullets.

- **Shape:** rounded-full, border-border
- **Default:** bg-card, text-foreground/80
- **Hover:** border-[#4D66FF], bg-[#e8edff] (light) / bg-[#1a1a2b] (dark), text Electric Periwinkle
- **Icon:** 16px Lucide arrow, 200ms transition

### Contact Cards
3-column anchor grid. The only cards with hover elevation behavior.

- **Shape:** rounded-2xl (16px)
- **Hover:** -translate-y-0.5, border-[#4D66FF], Contact hover shadow
- **Icon well:** rounded-full, bg-[#f7f8ff] / bg-[#1f2338] dark, ring inset with Electric Periwinkle-tinted border
- **Icon color:** #8FA6FF (lighter periwinkle, not the full #4D66FF)

## 6. Do's and Don'ts

### Do:
- **Do** use Electric Periwinkle (#4D66FF) exclusively for interactive actions — links, hover borders, italic section titles, focus rings. Its power is its scarcity.
- **Do** achieve hierarchy through size alone. Body at 1.4rem, detail at 1.1rem, caption at 0.9rem — weight stays at 400 throughout.
- **Do** include both the tilt and the tooltip on every inline icon link. They are a unit. One without the other breaks the pattern.
- **Do** write section titles in lowercase italic Electric Periwinkle DM Sans. "cool places i worked at" is the voice — capitalize it and the honesty disappears.
- **Do** use rounded-3xl (24px) for cards and rounded-full for pill buttons. The system's corner language is either very rounded or fully pill — nothing in between.
- **Do** apply ambient card shadows at ≤0.06 opacity in light mode, ≤0.45 in dark mode. Air, not architecture.
- **Do** maintain pure white (oklch(1 0 0)) as the light mode background. No warm tint, no cream, no sand.

### Don't:
- **Don't** add cream, sand, beige, or warm-tinted backgrounds (hue 40–100, L 0.84–0.97). The Honest Log does not soften its pages.
- **Don't** use gradient text (`background-clip: text`). It contradicts the direct, unadorned voice of the system.
- **Don't** add numbered section eyebrows (01 / 02 / 03) or uppercase tracked label text above headings. These are the AI template signatures this system explicitly rejects.
- **Don't** use glassmorphism outside the dock bar. The dock is a deliberate single exception. Glass cards elsewhere are decoration masquerading as design.
- **Don't** make text bold or 700-weight. If something needs to stand out, increase size or use Electric Periwinkle — never add weight.
- **Don't** introduce a second accent color. Electric Periwinkle is the only active color in the system. A second accent dilutes both.
- **Don't** use side-stripe borders (border-left > 1px as colored accent) on cards or list items. Not this system.
- **Don't** nest cards inside cards. Ever.
- **Don't** add a tilt to an icon without a tooltip, or a tooltip without a tilt. They arrive as a pair.
- **Don't** replicate over-polished corporate portfolio energy: navy + gold, MBA-speak, achievements-first framing. This site puts failures first.
