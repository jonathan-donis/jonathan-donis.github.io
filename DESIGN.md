---
name: Jonathan Donis
description: An interactive résumé drawn as an analyst's coverage matrix, with skills as heat cells keyed to the class projects that used them.
colors:
  ground: "#ffffff"
  strip: "#eceff1"
  cell: "#f5f6f7"
  ink: "#14181c"
  soft: "#525c64"
  rule: "#d5dade"
  rule-strong: "#aeb6bc"
  heat-pale: "#f7d5d1"
  heat-pale-ink: "#5e1519"
  heat-deep: "#b3262e"
  heat-deep-ink: "#ffffff"
  selection-teal: "#0b7a7e"
  selection-wash: "#e3f3f3"
typography:
  display:
    fontFamily: "Schibsted Grotesk, system-ui, sans-serif"
    fontSize: "clamp(44px, 6.4vw, 92px)"
    fontWeight: 800
    lineHeight: 0.92
    letterSpacing: "-0.035em"
  headline:
    fontFamily: "Schibsted Grotesk, system-ui, sans-serif"
    fontSize: "clamp(30px, 3.6vw, 46px)"
    fontWeight: 800
    lineHeight: 1
    letterSpacing: "-0.02em"
  title:
    fontFamily: "Schibsted Grotesk, system-ui, sans-serif"
    fontSize: "clamp(20px, 1.8vw, 24px)"
    fontWeight: 800
    lineHeight: 1.15
    letterSpacing: "-0.015em"
  title-tactic:
    fontFamily: "Schibsted Grotesk, system-ui, sans-serif"
    fontSize: "18px"
    fontWeight: 800
    letterSpacing: "-0.01em"
  body:
    fontFamily: "Schibsted Grotesk, system-ui, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.55
  body-cell:
    fontFamily: "Schibsted Grotesk, system-ui, sans-serif"
    fontSize: "15px"
    fontWeight: 500
    lineHeight: 1.3
  label:
    fontFamily: "Schibsted Grotesk, system-ui, sans-serif"
    fontSize: "15px"
    fontWeight: 600
    lineHeight: 1
  meta:
    fontFamily: "Schibsted Grotesk, system-ui, sans-serif"
    fontSize: "14px"
    fontWeight: 400
  mono-id:
    fontFamily: "JetBrains Mono, ui-monospace, monospace"
    fontSize: "12px"
    fontWeight: 600
    lineHeight: 1
    fontFeature: "tnum"
rounded:
  none: "0px"
  xs: "2px"
  sm: "3px"
spacing:
  hair: "1px"
  xs: "4px"
  sm: "8px"
  md: "14px"
  lg: "24px"
  gutter: "max(16px, 4vw)"
  section: "clamp(48px, 7vw, 96px)"
components:
  button-primary:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.ground}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: "0 14px"
    height: "40px"
  button-primary-hover:
    backgroundColor: "{colors.heat-deep}"
    textColor: "{colors.heat-deep-ink}"
  button-primary-lg:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.ground}"
    rounded: "{rounded.sm}"
    padding: "0 20px"
    height: "48px"
  button-secondary:
    backgroundColor: "{colors.ground}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: "0 14px"
    height: "40px"
  toolbar:
    backgroundColor: "{colors.strip}"
    textColor: "{colors.soft}"
    height: "52px"
  toolbar-tab-home:
    backgroundColor: "{colors.ground}"
    textColor: "{colors.ink}"
    padding: "0 18px"
  matrix-tactic-header:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.ground}"
    typography: "{typography.title-tactic}"
    rounded: "{rounded.none}"
    padding: "12px 14px 11px"
  matrix-cell:
    backgroundColor: "{colors.cell}"
    textColor: "{colors.ink}"
    typography: "{typography.body-cell}"
    rounded: "{rounded.none}"
    height: "44px"
  matrix-cell-heat-pale:
    backgroundColor: "{colors.heat-pale}"
    textColor: "{colors.heat-pale-ink}"
  matrix-cell-heat-deep:
    backgroundColor: "{colors.heat-deep}"
    textColor: "{colors.heat-deep-ink}"
  matrix-strip:
    backgroundColor: "{colors.strip}"
    textColor: "{colors.ink}"
    padding: "10px 14px"
  readout-chip:
    backgroundColor: "{colors.ground}"
    textColor: "{colors.selection-teal}"
    rounded: "{rounded.sm}"
    padding: "0 10px"
    height: "34px"
  readout-chip-hover:
    backgroundColor: "{colors.selection-wash}"
  tool-tag:
    backgroundColor: "{colors.cell}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "3px 9px"
  ledger-row-hit:
    backgroundColor: "{colors.selection-wash}"
  contact-band:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.ground}"
    padding: "clamp(48px, 6vw, 80px) 0"
---

# Design System: Jonathan Donis

## Overview

**Creative North Star: "The Coverage Layer"**

The site is an analyst's worksheet, not a portfolio poster. Skills are laid out the way a threat-coverage matrix lays out techniques: four tactic columns under ink headers, one cell per technique, each cell filled with crimson heat in proportion to how many class projects actually used it, and keyed by mono project IDs (P1 to P6) to a numbered ledger below. Reading the page is reading coverage: what is filled, what is pale, which project proves it.

The material is white paper ruled with grey hairlines. Structure comes from 1px borders and from a 1px gap that lets the rule colour show between cells, never from shadow or card lift. Colour carries data only. Crimson is evidence (heat, project IDs, list markers); a single teal is the analyst's selection (outline, readout chips, focus ring, the row the visitor jumped to). Everything else is ink, soft grey, and three near-white surfaces. Density is a working tool's density: compact cells, tight toolbar, generous only between sections.

Type is one grotesk family doing all the talking, set heavy and tight at the top of the hierarchy, with a monospace face reserved for machine-readable things: IDs and counts. Motion is a single event: on load the heat layer washes into the cells column by column, then the page holds still. The world refuses the hero-plus-card-grid portfolio and the dark neon hacker terminal; light and dark modes are the same analyst grid, not a "hacker" reskin.

**Key Characteristics:**
- Matrix first: the coverage grid is the dominant element below the header, full container width.
- Flat hairline structure, 0 to 3px corners, no drop shadows.
- Crimson encodes evidence; teal encodes the current selection; nothing else is coloured.
- Schibsted Grotesk at weight 800 for headings, JetBrains Mono only for IDs and counts.
- Flat rectangular toolbar controls; a square photo in a hairline frame.
- One load animation (the heat wash), short state transitions, everything off under reduced motion.

## Colors

A white analyst ground, ink and grey neutrals, a two-step crimson heat scale for evidence, and one teal for selection. Every colour is declared with CSS `light-dark()` on `:root`; the frontmatter records the light value and the sidecar records the full light/dark pair.

### Primary
- **Evidence Crimson, deep** (heat-deep): the "used in 2 projects" heat fill, link-hover underline colour, the primary button's hover fill, and text selection. Dark mode lifts it to #d2444c. Crimson used as text (ledger project IDs, list markers, the role emphasis) uses **heat-text**, #b3262e light / #f0767b dark, so it clears AA on the dark ground.
- **Evidence Crimson, pale** (heat-pale, with heat-pale-ink text): the "used in 1 project" heat fill. Pale fills always carry the deep-wine ink, never body ink, so the cell still reads as one family.

### Secondary
- **Analyst Teal** (selection-teal): the selection colour and nothing else. The 3px inset outline on a pressed tactic header, the 2px inset outline on selected cells, readout chip borders and text, the global 2px focus ring, the text caret. Dark mode lifts it to #3cc3c8.
- **Teal Wash** (selection-wash): the background of a hovered readout chip and of the ledger row the visitor just jumped to (held 1.8s, then released).

### Neutral
- **Paper White** (ground): page background, secondary buttons, readout bar, photo mat. Dark: #0f1417.
- **Toolbar Grey** (strip): the sticky toolbar and the matrix title strip; also the `theme-color`. Dark: #161d22.
- **Empty Cell** (cell): unlit matrix cells, tool tags. Dark: #1a2227.
- **Ink** (ink): body text, headings, primary button fill, tactic header fill, contact band fill, the 2px rule under section headings. Dark: #e8ecee (the ink-filled blocks invert with it).
- **Soft Graphite** (soft): metadata, dates, inactive toolbar tabs, washed-out cells during a selection. Dark: #a3b0b8.
- **Hairline** (rule): every 1px border and the 1px gaps between cells. Dark: #2a353c.
- **Hairline, strong** (rule-strong): secondary button borders and the photo frame. Dark: #3c4a52.

### Named Rules
**The Heat Means Evidence Rule.** Crimson fills a matrix cell only in proportion to the number of listed projects that used that technique (pale = 1, deep = 2). No cell is heated for emphasis, and no new heat step is added without a project count to back it.

**The One Teal Rule.** Teal means "currently selected or focused". It never decorates, never fills a large area, and never appears at rest except as the focus ring.

## Typography

**Display Font:** Schibsted Grotesk (self-hosted variable woff2, weights 400 to 900, with system-ui fallback)
**Label/Mono Font:** JetBrains Mono (self-hosted variable woff2, with ui-monospace fallback)

**Character:** A sturdy newsroom grotesk used heavy and tightly tracked for headings and plainly at 17px for reading, paired with a coding mono that appears only where the page speaks in identifiers. The pairing reads as a well-made internal tool rather than a creative portfolio.

### Hierarchy
- **Display** (800, clamp 44px to 92px, line-height 0.92, -0.035em): the name in the header only; 40px fixed under 560px wide. The contact band's "Let's talk" is the one other display-scale line (clamp 40px to 68px, 0.95, -0.03em).
- **Headline** (800, clamp 30px to 46px, line-height 1, -0.02em): section headings, always sitting on a 2px ink rule with a soft one-line note to the right.
- **Title** (800, clamp 20px to 24px, line-height 1.15): project titles in the ledger. Tactic headers use 800 at 18px; job titles and education titles 19 to 20px.
- **Body** (400, 17px, line-height 1.55): lead paragraph (max 62ch), bullets, descriptions.
- **Cell** (500, 15px, line-height 1.3): technique names in matrix cells.
- **Label** (600, 15px): buttons and toolbar tabs; the home tab goes to 800.
- **Meta** (400, 14px, soft): dates, roles, notes, legend. Dates use the sans with tabular numerals, not the mono.
- **Mono ID** (JetBrains Mono, 600 to 700, 12 to 15px, tabular): P-numbers in cells, readout chips and the ledger; the tactic sub-line ("9 skills · P1 P5") at 500 / 12.5px.

### Named Rules
**The Mono-for-Machines Rule.** JetBrains Mono is for identifiers and counts only (project IDs, skill counts, readout numbers). Prose, labels, dates and headings stay in Schibsted Grotesk.

**The Heavy-Top Rule.** Every heading level is weight 800 with negative tracking; hierarchy comes from size, not from switching weights or families.

## Layout

One centred container (max 1320px) with a fluid side gutter of max(16px, 4vw) that also respects safe-area insets. The first viewport is: sticky 52px toolbar, a three-column header (square photo, name and role, lead and actions aligned to the bottom edge), then the matrix at full container width with its title strip and readout bar stacked directly on top of the grid.

The matrix is a four-column CSS grid of equal columns; each column is a tactic header over a stack of cells separated by 1px gaps, with an empty filler so all columns end on the same line. Below it, sections open with clamp(48px, 7vw, 96px) of top space. The project ledger is a three-column row (72px ID gutter, title block, body) with 24px vertical padding and a hairline below each row. Experience and skills share a two-column split; education is a three-cell hairline grid; contact is a full-bleed ink band.

Responsive steps (1060px, 820px, 560px): at 1060px the header lead drops below the name and the ledger collapses to ID plus content; at 820px the two-column splits stack, secondary toolbar tabs hide, and the matrix becomes a horizontal scroll-snap strip of columns at min(78vw, 320px) each; at 560px the photo shrinks to 76px beside the name, cells tighten to 40px, and only the home tab and the primary button remain in the toolbar.

Spacing rhythm is small and repeated: 4px between tags and chips, 8px between buttons, 14px panel padding, 24px row padding, section-scale clamps between major blocks.

## Elevation & Depth

The system is flat. There are no drop shadows anywhere; depth is conveyed by tone (paper white, toolbar grey, empty-cell grey, ink-filled blocks) and by 1px hairlines. The only `box-shadow` in the build is an inset outline used as a selection state, which is a border, not elevation.

### Shadow Vocabulary
- **Selection outline, tactic** (`box-shadow: inset 0 0 0 3px` teal): pressed tactic header.
- **Selection outline, cell** (`box-shadow: inset 0 0 0 2px` teal): selected technique cells.

### Named Rules
**The Hairline Grid Rule.** Panels and cells are separated by 1px rule-colour borders or a 1px gap over a rule-colour background. A surface never floats; if something needs to stand out, it gets ink fill, heat, or a teal inset outline.

## Shapes

Rectangular throughout. Matrix cells, panels, tool tags, skill pills, the photo frame, the education grid and the contact band have square corners (0). Interactive controls get the barest softening: buttons and readout chips 3px, cell ID links 2px. The photo is a 1:1 square inside a 1px strong-hairline frame with a 4px paper mat. Section headings sit on a 2px ink rule; everything else is 1px.

## Components

### Buttons
Flat rectangular toolbar controls, the kind found in an analyst tool's header.
- **Shape:** near-square (3px radius), 1px border, 40px tall in the toolbar and 48px (`lg`) in the header actions.
- **Primary:** ink fill with paper-white label; may carry a 16px stroke SVG icon (the download arrow) with an 8px gap. Hover turns the fill to deep crimson with white text.
- **Secondary:** paper-white fill, strong-hairline border, ink label. Hover darkens the border to ink.
- **Focus:** the global 2px teal outline, 2px offset.
- **Transitions:** background and border colour over 0.2s on the shared ease.

### Chips
- **Readout chips:** teal 1px border and teal text on paper, 34px tall, 3px radius, a mono bold P-number followed by the project title. Hover fills with teal wash. They exist only while a selection is active.
- **Tool tags and skill pills:** square, 1px hairline border, 13 to 14px semibold text; tool tags sit on empty-cell grey, skill pills on paper.

### Cards / Containers
There are no cards. Content lives in ruled rows and hairline grids:
- **Ledger row:** square, hairline below, 24px vertical padding, crimson mono ID in a fixed left gutter, crimson list markers. While a selection is active, non-matching rows drop to 35% opacity; a jumped-to row takes the teal wash and teal ID for 1.8s.
- **Education grid:** three square cells with right and bottom hairlines, 20 to 22px padding.
- **Contact band:** full-bleed ink block with inverted text and a stack of ruled link rows (label left, value right); hover slides the row 12px right and tints it toward crimson.

### Navigation
- **Toolbar:** sticky strip in toolbar grey with a bottom hairline, 52px minimum height. Tabs are 15px semibold soft text that darken to ink on hover. The home tab ("Jonathan Donis", 800 weight) is a raised file-tab: paper fill, side hairlines, overlapping the bottom rule by 1px so it reads as the open tab. Actions sit right-aligned. On small screens only the home tab and the primary button remain.

### Coverage Matrix (signature component)
The page's core. A title strip (toolbar grey, 17px heading, legend swatches 18x12px) sits over a readout bar (paper, at least 56px tall, live region) over the grid.
- **Tactic header:** ink block, 18px/800 name over a mono sub-line with the skill count and project IDs at 75% opacity. It is a toggle button; hover mixes 18% crimson into the ink; pressed shows a 3px teal inset outline.
- **Technique cell:** at least 44px tall, 15px/500 name as a toggle button on the left, mono P-number links on the right behind a faint divider, each link at least 32px square. Rest state is empty-cell grey; after load it takes pale or deep heat by project count.
- **Selection:** choosing a tactic or a cell keeps heat on matching cells with a 2px teal inset outline, washes every other cell back to empty grey with soft text, dims non-matching tactic headers toward the strip colour, fills the readout with the selection name and teal project chips plus a "Show all" text button, and dims non-matching ledger rows. Escape, "Show all", or re-clicking clears it.
- **Idle readout:** soft-text stats with ink mono numbers (skill areas, projects, certifications, years of service).
- **Load motion:** the heat fills in once, 0.7s per cell on cubic-bezier(.16,1,.3,1), staggered 140ms per column and 45ms per row, left to right. Under reduced motion it appears immediately.

## Do's and Don'ts

### Do:
- **Do** keep the coverage matrix as the dominant element below the header, at full container width, with its strip and readout attached above it.
- **Do** derive every heat fill from the project data: pale for one project, deep crimson for two (The Heat Means Evidence Rule).
- **Do** reserve teal for selection, focus and the jumped-to row (The One Teal Rule).
- **Do** build structure with 1px hairlines and 1px gaps over the rule colour, and keep corners at 0, with 2 to 3px only on interactive controls.
- **Do** set all headings in Schibsted Grotesk 800 with negative tracking, and use JetBrains Mono only for IDs and counts.
- **Do** declare every new colour as a `light-dark()` pair on `:root` and keep both modes the same analyst grid.
- **Do** keep touch targets at least 44px for cells and 32px for in-cell ID links, and keep the global 2px teal focus ring.
- **Do** turn off all transitions under `prefers-reduced-motion`.

### Don't:
- **Don't** build a hero-plus-card-grid portfolio layout or lift content onto shadowed cards; there are no drop shadows in this system.
- **Don't** reskin the dark mode as a neon hacker terminal: no glows, no green-on-black, no scanlines, no monospace prose.
- **Don't** heat a cell, or colour anything crimson as a fill, for emphasis alone.
- **Don't** introduce a second accent hue or use teal decoratively at rest.
- **Don't** set prose, dates or labels in JetBrains Mono.
- **Don't** round panels, cells, tags or the photo frame.
- **Don't** add motion beyond the single load wash and short state transitions.
