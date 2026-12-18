---
name: RacketS
description: A monochrome, Thai-first badminton equipment catalogue and comparison tool.
colors:
  paper: "#0d0d0d"
  paper-2: "#181818"
  paper-3: "#242424"
  ink: "#f5f5f3"
  ink-2: "#d1d1cf"
  muted: "#b0b0ae"
  rule: "#414141"
  line-soft: "#353535"
  fill-soft: "#222222"
  field-edge: "#696969"
  accent: "#f2f2f0"
  accent-ink: "#141414"
  accent-deep: "#c7c7c5"
  accent-hi: "#ffffff"
  well: "#eeeeec"
  well-muted: "#555555"
  series-2: "#b5b5b5"
  series-3: "#888888"
  accent-2: "#bdbdbb"
typography:
  display:
    fontFamily: 'Anuphan, "IBM Plex Sans Thai", ui-sans-serif, sans-serif'
    fontSize: "2rem"
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: "-0.025em"
  headline:
    fontFamily: 'Anuphan, "IBM Plex Sans Thai", ui-sans-serif, sans-serif'
    fontSize: "1.3rem"
    fontWeight: 700
    lineHeight: 1.3
  title:
    fontFamily: 'Anuphan, "IBM Plex Sans Thai", ui-sans-serif, sans-serif'
    fontSize: "1.075rem"
    fontWeight: 700
    lineHeight: 1.3
  body:
    fontFamily: '"IBM Plex Sans Thai", ui-sans-serif, sans-serif'
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.55
  label:
    fontFamily: '"IBM Plex Sans Thai", ui-sans-serif, sans-serif'
    fontSize: "0.875rem"
  micro:
    fontFamily: '"IBM Plex Sans Thai", ui-sans-serif, sans-serif'
    fontSize: "0.75rem"
  score:
    fontFamily: '"IBM Plex Sans Thai", ui-sans-serif, sans-serif'
    fontSize: "clamp(2.65rem, 2rem + 1.7vw, 3.45rem)"
    fontWeight: 600
    lineHeight: 1.15
rounded:
  card: "8px"
  inner: "6px"
  pill: "999px"
  catalog-card: "7px"
  product-well: "3px"
  compare-pick: "4px"
  catalog-action: "5px"
spacing:
  3xs: "2px"
  2xs: "4px"
  xs: "8px"
  sm: "12px"
  md: "16px"
  lg: "24px"
  xl: "40px"
  2xl: "64px"
  3xl: "96px"
components:
  button-primary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.accent-ink}"
    rounded: "{rounded.inner}"
    padding: "8px 24px"
    height: "44px"
  button-primary-hover:
    backgroundColor: "{colors.accent-deep}"
  button-secondary:
    backgroundColor: "{colors.fill-soft}"
    textColor: "{colors.ink}"
    rounded: "{rounded.inner}"
    padding: "8px 24px"
    height: "44px"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    rounded: "{rounded.inner}"
    padding: "8px 24px"
    height: "44px"
  input-search:
    backgroundColor: "{colors.paper-2}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.inner}"
    padding: "0 12px 0 44px"
    height: "44px"
  filter-chip:
    backgroundColor: "transparent"
    textColor: "{colors.ink-2}"
    typography: "{typography.label}"
    rounded: "{rounded.inner}"
    padding: "4px 12px"
    height: "36px"
  filter-chip-active:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.accent-ink}"
  navigation:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.muted}"
    height: "66px"
  catalog-card:
    backgroundColor: "{colors.paper-2}"
    textColor: "{colors.ink}"
    rounded: "{rounded.catalog-card}"
    padding: "7px"
  product-well:
    backgroundColor: "{colors.well}"
    textColor: "{colors.well-muted}"
    rounded: "{rounded.product-well}"
    height: "clamp(116px, 11vw, 156px)"
  compare-dock:
    backgroundColor: "{colors.paper-2}"
    textColor: "{colors.ink}"
    rounded: "{rounded.catalog-card}"
    padding: "17px"
  compare-pick:
    backgroundColor: "{colors.paper-3}"
    textColor: "{colors.ink}"
    rounded: "{rounded.compare-pick}"
    padding: "7px"
    height: "63px"
  match-meter:
    backgroundColor: "{colors.paper-3}"
    rounded: "{rounded.pill}"
    height: "6px"
---

# Design System: RacketS

## Overview

**Creative North Star: "Black Studio"**

RacketS feels like a premium equipment catalogue and a precise comparison tool. Matte black and graphite form a quiet backdrop for real product photography, readable figures and compact Thai typography. A bright photograph well gives each model a recognizable silhouette at a glance.

White actions indicate the next step and the selected state. Grayscale borders, tidy specification columns and pattern-coded chart series give even high-density comparisons a clear reading order. Desktop and mobile share the same material character and visual hierarchy.

**Key Characteristics:**

- Matte black canvas, graphite surfaces and silver hairlines.
- Bright neutral product wells and naturally colored equipment photography.
- Compact Thai humanist type and tabular figures.
- Low-radius rectangular controls and continuous comparison series identity.
- Responsive catalogue grid with a persistent selection surface.

## Colors

The interface uses a near-neutral black-and-white palette, with gentle warm-white highlights and restrained grayscale distinctions for data.

### Primary

- **Action White** (`#f2f2f0`, `accent`) fills primary buttons, selected filter chips and the first comparison series.
- **Action Ink** (`#141414`, `accent-ink`) provides text on filled light controls.
- **Pressed Silver** (`#c7c7c5`, `accent-deep`) is the primary hover fill.
- **Pure White** (`#ffffff`, `accent-hi`) is reserved for keyboard focus and strong text or marks.

### Neutral

- **Matte Black** (`#0d0d0d`, `paper`) is the page and navigation backdrop.
- **Graphite** (`#181818`, `paper-2`) holds catalogue cards, the comparison dock and major panels.
- **Charcoal** (`#242424`, `paper-3`) sets apart nested rows, notices and meter tracks. **Control Fill** (`#222222`, `fill-soft`) adds subtle default and hover treatment.
- **Warm White** (`#f5f5f3`, `ink`) is the main reading color. **Silver** (`#d1d1cf`, `ink-2`) supports secondary content, and **Muted Silver** (`#b0b0ae`, `muted`) supports metadata and labels.
- **Soft Hairline** (`#353535`, `line-soft`), **Structural Hairline** (`#414141`, `rule`) and **Field Edge** (`#696969`, `field-edge`) define layers, boundaries and inputs.
- **Photographic White** (`#eeeeec`, `well`) supplies a light product ground. **Well Gray** (`#555555`, `well-muted`) is used for photo placeholders.
- **Series Silver** (`#b5b5b5`, `series-2`) and **Series Gray** (`#888888`, `series-3`) identify the second and third picks. **Status Silver** (`#bdbdbb`, `accent-2`) helps differentiate caution and invalid controls.

**The Series Identity Rule.** Keep pick order consistent across the catalogue's selected borders, dock keys, comparison cards and charts. The first series is `#f2f2f0` solid, the second is `#b5b5b5` dashed (`8 5` in the radar), and the third is `#888888` dotted (`2 4` in the radar). Selected borders on the floating tray use the same full perimeter pattern. Text identifies the associated model, and missing metrics leave a visible gap.

## Typography

**Display:** Anuphan with IBM Plex Sans Thai, `ui-sans-serif` and `sans-serif` fallbacks. It supplies Thai page titles, equipment model names and headings with a compact humanist character.

**Body and labels:** IBM Plex Sans Thai with `ui-sans-serif` and `sans-serif` fallbacks. Both families load weights 400, 500, 600 and 700. Use native tabular figures for prices, scores, specifications, ranks and numerical comparisons.

### Hierarchy

- **Display** (700, `2rem`, line-height `1.3`, tracking `-0.025em`) anchors each route. Below `42rem`, it becomes `1.65rem`.
- **Headline** (700, `1.3rem`, line-height `1.3`) identifies the selection dock. The base section scale uses `1.2rem` and `1.44rem`.
- **Title** (700, `1.075rem`, line-height `1.3`) names the racket model. Mobile uses `0.95rem`; long product names wrap.
- **Body** (400, `1rem`, line-height `1.55`) covers instructions, descriptions and comparison content.
- **Label** (`0.875rem`) covers model metadata, controls and specification cells. **Micro** (`0.75rem`) supports brand, year and unit metadata.
- **Score** (600, `clamp(2.65rem, 2rem + 1.7vw, 3.45rem)`, line-height `1.15`) presents match results. Racket prices are bold `1.22rem` on desktop and `1.05rem` on phones.

The shared small type scale progresses from `0.75rem` through `0.875rem` and `1rem` to `1.2rem`, `1.44rem`, `1.728rem` and `2.074rem` as emphasis increases. Route headings and figures use the specifically implemented values above.

## Layout

The centered container is capped at `1440px`, with `36px` gutters, `24px` at `60rem` and below, and `16px` at `40rem` and below. The shared spacing rhythm is based on `2, 4, 8, 12, 16, 24, 40, 64, 96px`. Dense content uses 8–12px gaps, while related regions are separated by 24px. Major panels use 12–24px inner padding and their outer borders keep each section readable.

- At `69rem` and above, the racket workspace uses two columns, a fluid catalogue and a sticky `300–360px` comparison dock, with a `24px` gap. The catalogue has three equal columns with `12px` gaps.
- At `68.99rem` and below, the dock is replaced by the bottom selection tray when picks exist. At `42rem` and below, racket and equipment catalogues use two columns with `8px` gaps. The tray's chosen models occupy their own row above actions and its reserved scroll space includes the bottom safe area.
- The header is sticky at `66px`. At `42rem` and below, it wraps the wordmark above the tab row and reserves `87px`. Scroll offsets account for the actual header height.
- The match workspace uses two columns at desktop width, with narrower input controls and a larger result area. It becomes a one-column workspace below `69rem`, with a single-column input and score layout from `42rem`.
- Detailed comparison charts collapse to one column from `52rem`. Wide specification tables remain horizontally scrollable, with a persistent row label and compact cell spacing on smaller screens.

## Elevation & Depth

The system is predominantly flat. Interior layers use graphite and charcoal with a 1px rule to distinguish the surface from its parent. Primary buttons are solid and comparison cards rest directly on the dark canvas with a hairline border. The selected border keeps a precise silhouette.

**Shadow Vocabulary**

- `0 12px 28px rgb(0 0 0 / 0.35)` supports the floating tray and menus.
- `inset 0 0 0 1px #383838` gives the shared tray an inner edge. Inset hairlines in other controls use `#353535`.
- The racket dock and catalogue cards use no shadow or blur. The opaque comparison tray has `backdrop-filter: none`.

Transitions use `150ms` for small control changes, `180ms` for short responses, and `420ms` for larger panel entrances with `cubic-bezier(0.16, 1, 0.3, 1)`. Racket selection responses use `160ms` and the racket tray entrance uses `190ms`; reduced-motion preferences disable transitions and animation.

## Shapes

Rectangular geometry with low-radius corners is the default. Shared cards are 8px, controls 6px, catalogue cards and the dock 7px, and inner photo wells 3px. Nested dock picks are 4px, with catalogue selection actions at 5px. The 999px radius is used for meter tracks and compact rounded indicators. Circular controls have a specific role, such as the equipment card's checkbox and ranking positions. Borders retain a consistent 1px weight, with 2px keyboard focus and comparison indicators. Line icons use inline SVG with rounded stroke caps and joins.

Every product well clips its image to the assigned rectangle. The source photograph fits inside it with `object-fit: contain` and `mix-blend-mode: multiply`, preserving the outline and color of the product. The fallback uses the brand's initials on the same light ground when an image is unavailable.

## Components

### Buttons

The primary button is crisp and bright. Its white fill, dark text, 6px radius, 44px minimum height and 8px/24px padding make it the clearest affordance. It uses semibold weight and darkens to `#c7c7c5` on hover. Secondary buttons use `#222222` with an inset 1px hairline. Ghost buttons are transparent and use a charcoal hover fill. The compact button variant starts at 32px with 4px/16px padding and can grow to 40–44px for touch use. Buttons shift down 1px on press, take a 2px white focus outline with a 2px offset, and use 45% opacity when disabled. Busy states use 70% opacity.

### Inputs and filter chips

Controls are compact and text-led. The racket search has a 44px minimum height, 6px radius, graphite background, 1px `#696969` border and 44px left inset for the search icon. Equipment searches use a 48px minimum height. Selects use a neutral border and a small muted chevron, with a brighter border and subtle fill when active. Field controls use a 2px white focus outline and hover to the muted silver border. Invalid fields use `#bdbdbb`, and disabled form inputs use 50% opacity. Filter chips have 6px corners, transparent fill, 1px structural border, and a 36px desktop minimum height with 40px at the compact breakpoint. The active chip becomes white with dark text.

### Navigation

The navigation is a single matte-black bar with a fine bottom rule. Desktop places the wordmark at the left, three primary route links in the middle with 116px minimum widths, and additional routes in the right-hand disclosure. The selected path uses warm-white type at 600 weight and a 2px underline. Inactive links use muted silver and pick up a soft fill on hover. Links and the disclosure receive a white focus outline. On small devices the wordmark occupies its own row above full-width tabs with 44px minimum targets.

### Catalogue cards

The card is a compact product record. A 7px rounded graphite frame with a 1px gray border and 7px padding surrounds the photograph in a 3px rounded light well. The racket's image area is `clamp(116px, 11vw, 156px)` on desktop, and `clamp(120px, 35vw, 160px)` at the compact breakpoint. Beneath the photo, a muted brand/model metadata line leads into a bold clickable model name. Racket cards use a three-column specification strip with 1px separators, followed by bold tabular price and a rectangular comparison toggle. Hover brightens the card's outline and underlines the model text. Selected cards follow the series identity rule while the comparison toggle fills with action white and its label reads `เลือกแล้ว`.

### Comparison dock and tray

The persistent comparison surface is practical and lightly framed. The desktop dock uses `17px` padding, `14px` gaps, a 7px radius, and a graphite fill. Its header identifies the count selected. Each pick row uses a series key, a 48px light product well, a wrapping brand/model name and an accessible remove button. A dashed empty row adds another model when fewer than three are selected. The chart uses seven labelled axes, gray grid lines, 2.5px series strokes and point markers. A full-width 44px primary action leads to specifications or comparison and disables when there are no picks. On smaller screens the opaque floating tray keeps picks and comparison actions reachable, with a field-edge border and the shared floating shadow. Each selected tray chip uses a full solid, dashed or dotted series border and an inline SVG remove control.

### Matching and data display

Pairing components have a measured, factual character. The product selectors use small square photo wells (80px), rectangular settings choices and graphite panels with 1px borders. The score is large, tabular and supported by 6px meter tracks, with a 9px total meter. White meter fills show the computed values and animate briefly when allowed. Tables retain `0.875rem` figures, 1px row dividers, and 8px/12px cell padding. Differences receive a light 12% mix of the relevant series color on graphite in the racket table. Source links and estimate markers remain legible in the data hierarchy.

## Do's and Don'ts

### Do:

- **Do** use `#0d0d0d`, `#181818` and `#242424` to establish primary, panel and nested surfaces.
- **Do** retain natural product photography on `#eeeeec` wells with contained fit.
- **Do** reserve action white for real actions and selection states, with a visible 2px focus outline for keyboard interaction.
- **Do** use Anuphan headings, IBM Plex Sans Thai body text and tabular figures for comparable values.
- **Do** maintain the solid, dashed and dotted series identities from selection through charts and comparison details.
- **Do** maintain the compact 8px and 12px spacing rhythm for repeated equipment and specification content.

### Don't:

- **Don't** introduce decorative accent hues into the black-and-white control palette.
- **Don't** crop product silhouettes to fill their image wells.
- **Don't** apply a floating-card shadow to every catalogue record or primary button.
- **Don't** remove visible series patterns or labels when presenting equipment comparisons.
- **Don't** hide focus feedback or animation preferences in compact layouts.
