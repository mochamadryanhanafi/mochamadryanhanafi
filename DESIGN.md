---
name: Mochamad Ryan Hanafi
description: A GitHub profile README handed over as a sealed meishi (business card).
colors:
  vermilion-seal: "#D23B2A"
  sumi: "#1A1A1A"
  usuzumi: "rgba(26, 26, 26, 0.62)"
  ink-rule: "rgba(26, 26, 26, 0.3)"
  card-edge: "rgba(26, 26, 26, 0.1)"
  card-stock: "#FBFBF9"
typography:
  display:
    fontFamily: "Shippori Mincho, serif"
    fontSize: "74px"
    fontWeight: 600
    letterSpacing: "-0.5px"
  title:
    fontFamily: "Zen Kaku Gothic New, sans-serif"
    fontSize: "32px"
    fontWeight: 500
    letterSpacing: "0.5px"
  headline-vertical:
    fontFamily: "Zen Kaku Gothic New, sans-serif"
    fontSize: "34px"
    fontWeight: 500
  body:
    fontFamily: "Zen Kaku Gothic New, sans-serif"
    fontSize: "25px"
    fontWeight: 500
    letterSpacing: "0.5px"
  label:
    fontFamily: "Zen Kaku Gothic New, sans-serif"
    fontSize: "22px"
    fontWeight: 500
    letterSpacing: "2px"
  label-legend:
    fontFamily: "Zen Kaku Gothic New, sans-serif"
    fontSize: "21px"
    fontWeight: 500
    letterSpacing: "3px"
  stamp:
    fontFamily: "Zen Kaku Gothic New, sans-serif"
    fontSize: "34px"
    fontWeight: 700
    letterSpacing: "0.5px"
rounded:
  stamp: "6px"
  hanko: "9px"
  strip: "10px"
  card: "12px"
  full: "9999px"
spacing:
  bleed: "20px"
  card-margin: "80px"
components:
  meishi-card:
    backgroundColor: "{colors.card-stock}"
    textColor: "{colors.sumi}"
    rounded: "{rounded.card}"
    width: "1200px"
    height: "730px"
  paper-strip:
    backgroundColor: "{colors.card-stock}"
    textColor: "{colors.sumi}"
    rounded: "{rounded.strip}"
    width: "1200px"
    height: "262px"
  hanko-seal:
    textColor: "{colors.vermilion-seal}"
    rounded: "{rounded.hanko}"
    size: "138px"
  seal-stamp-frontend:
    backgroundColor: "{colors.vermilion-seal}"
    textColor: "{colors.card-stock}"
    typography: "{typography.stamp}"
    rounded: "{rounded.stamp}"
    width: "190px"
    height: "84px"
  seal-stamp-backend:
    backgroundColor: "{colors.vermilion-seal}"
    textColor: "{colors.card-stock}"
    typography: "{typography.stamp}"
    rounded: "{rounded.full}"
    size: "112px"
  seal-stamp-testing:
    backgroundColor: "{colors.vermilion-seal}"
    textColor: "{colors.card-stock}"
    typography: "{typography.stamp}"
    rounded: "{rounded.full}"
    height: "92px"
---

# Design System: Mochamad Ryan Hanafi

## Overview

**Creative North Star: "The Sealed Meishi"**

The profile is a Japanese business card handed over with both hands. It is printed on bright card stock, uses sumi ink for everything the reader reads, and reserves vermilion for the ink of a carved seal. Each surface is a physical sheet with its own background, a hairline edge and a soft two-layer shadow. That lets the same asset look right on GitHub's light and dark pages without knowing which one it sits on.

Density is low and print-like: one serif name, one sentence-case role line, small print in the lower left and one seal. The second surface, the stack strip, is the same paper cut narrower. The technologies are stamped onto it as knocked-out seals, and each seal's shape carries meaning. Texture is quiet and real. The paper has a faint long-fibre noise and the seal ink has displacement and speckle. There are no gradients and no glows.

This world replaces a dark neon-synthwave banner. The owner pinned a Japanese theme and excluded militaristic imagery such as Rising Sun rays.

**Key Characteristics:**
- Bright card stock sheets with a hairline edge and a soft shadow, never a transparent background.
- Two inks for print: sumi and usuzumi (sumi diluted to 62%). Vermilion is seal ink only.
- Mincho for the name alone; Zen Kaku Gothic New for everything else.
- Carved seals with ink speckle and a slight tilt; shape encodes meaning.
- The whole system has one motion: the hanko settles once on load.

## Colors

A two-ink print palette on card stock, with a single vermilion seal ink.

All values are drawn inside SVGs embedded via `<img>`. The card supplies its own background, so contrast is measured against card stock, never against GitHub's page colour.

### Primary
- **Vermilion Seal Ink** (`vermilion-seal`): used for the hanko strokes on the card and the solid fills of every stack stamp. Card-stock text knocked out of it reads at about 4.6:1, so stamp labels use weight 700 at stamp size.

### Neutral
- **Sumi** (`sumi`): every printed line, including the name, the role, the small-print values and the vertical heading. It also tints the paper fibre noise and both shadow layers.
- **Usuzumi** (`usuzumi`): sumi at 62% opacity, used for secondary print. That covers the small-print keys (GitHub, Stack), the Japanese half of the role line and the layer legend. It reads at about 4.8:1 on card stock. It is an opacity of sumi, not a separate grey.
- **Ink Rule** (`ink-rule`): the hairline rules under each stamp group that bracket a layer.
- **Card Edge** (`card-edge`): the 1px inner stroke that gives every sheet a cut edge.
- **Card Stock** (`card-stock`): the background of every sheet, and the knocked-out label colour inside stamps.

### Named Rules
**The Seal Ink Rule.** Vermilion appears only as seal ink, on the hanko and the stack stamps. It is never used for text on card, for rules, for links or for decoration.

**The Two-Ink Rule.** Print uses sumi and usuzumi only. Secondary text is sumi at reduced opacity, never a new grey or a tinted colour.

## Typography

**Display Font:** Shippori Mincho 600 (with serif)
**Body Font:** Zen Kaku Gothic New 500 / 700 (with sans-serif)

**Character:** A calligraphic Mincho carries the name the way a printed card would. A clean Japanese gothic sets all the other text, in both Latin and Japanese.

Sizes are in SVG user units on a 1240-wide viewBox. The banner renders at 680px, about 0.55x, so the name comes out near 41px. The stack strip renders at the width of the README column.

Both families are embedded as subset base64 WOFF2 data URIs (SIL OFL 1.1). The subset holds Latin plus only the Japanese characters in use. Any new Japanese character needs a re-subset of the font, or it renders as an empty box.

### Hierarchy
- **Display** (600, 74, tight -0.5 tracking): the name, used once, on the card.
- **Title** (500, 32, 0.5 tracking, sentence case): the role line directly under the name ("Fullstack Developer · フルスタック開発者"). The Japanese half is usuzumi with 2 tracking. It is not set in caps and it does not sit above the name.
- **Headline Vertical** (500, 34): the vertical 技術 heading at the left of the stack strip, separated from the stamps by a sumi rule at 20% opacity.
- **Body** (500, 25, 0.5 tracking): small-print values (the handle and the stack summary).
- **Label** (500, 22, 2 tracking, usuzumi): small-print keys in a fixed left column.
- **Label Legend** (500, 21, 3 tracking, lowercase, usuzumi): layer names under the stamps.
- **Stamp** (700, 34, 0.5 tracking, card stock): technology names knocked out of the seals.

### Named Rules
**The One Mincho Rule.** Shippori Mincho is used for the name and nothing else. All other text is Zen Kaku Gothic New.

**The Embedded Face Rule.** Fonts ship inside the SVG as subset data URIs. Never reference an external font, and never let display text fall back to system fonts.

## Layout

Each surface is a single sheet inside a 20-unit bleed that leaves room for the shadow. Text on the card hangs from an 80-unit left margin: the name starts at x 96, the role and small print at x 100. The hanko sits to the right of the name block, centred on it vertically. The small print is a two-column key/value block anchored at the bottom left.

The stack strip runs its stamps left to right in layer order: frontend, backend, testing. Under each group sit an ink rule and a centred legend that bracket the layer.

The README itself adds no dividers, because GitHub's H2 headings already draw a rule.

**Responsive.** Each SVG has its own `@media (max-width: 480px)` block, which responds to the image's rendered width.
- **On the card:** the role and the handle both grow to 42, and the handle shifts left into the key column. The key labels and the stack summary are hidden, since the stack strip already shows the stack.
- **On the strip:** the legend grows to 40 with 1 tracking.

## Elevation & Depth

Depth is physical: paper lying on the page. Each sheet has a hairline card-edge stroke and one composite shadow made of two sumi-tinted layers, a tight contact shadow plus a soft lift. Seals and text are flat ink with no shadow. Texture, not elevation, gives the material its feel. The paper has a long-fibre fractal noise at 5% alpha, and the seal ink has displacement plus speckled voids.

### Shadow Vocabulary
- **Sheet on page:** used on every card-stock sheet and nothing else.
  - Contact layer: `0 1px 1px`, sumi at 0.18.
  - Lift layer: `0 10px 12px`, sumi at 0.14 on the card, and `0 8px 10px` at 0.13 on the shorter strip.

### Named Rules
**The Own Ground Rule.** Every surface is a card-stock sheet with an edge and a shadow. Nothing sits directly on GitHub's page colour, which is how one asset serves both themes.

**The Flat Ink Rule.** Ink never lifts. Seals, rules and text stay flat on the paper; only the sheet casts a shadow.

## Shapes

The print stock is gently rounded: 12 on the card, 10 on the strip, with a hairline cut edge. The seals are carved.
- **Hanko:** a 138-unit square frame (9 radius, 8 stroke), with the katakana drawn in 10-unit mitred strokes.
- **Stamps:** solid vermilion, with the labels knocked out.

Every seal sits slightly off true, between -4° and +2°, as a hand-pressed seal would.

### Named Rules
**The Shape Is Layer Rule.** A stamp's outline encodes its stack layer: rectangle (6 radius) for frontend, circle for backend, oval for testing. A new technology takes the shape of its layer; never pick a shape for looks.

## Components

### Meishi Card
The signature surface: a 1200 x 730 sheet of card stock.
- The name is set in display, with the role in sentence-case title directly beneath it.
- The hanko sits to the right of the name.
- Small print sits at the bottom left.
- An email row is commented out in the source until the owner supplies an address.

### Hanko Seal
The name seal ハナフィ, read right column first, then left, top to bottom. It is drawn in vermilion stroke through the ink filter and rotated -4°.

**Motion:** the seal is already visible on load and stamps in once.
- Scale goes from 1.12 to 0.97 to 1.
- Duration is 0.75s with `cubic-bezier(.16,1,.3,1)`, after a 0.45s delay.
- Under `prefers-reduced-motion: reduce`, it does not move.

### Paper Strip
The same card stock cut to 1200 x 262. It holds the vertical heading, a hairline separator, the stamps and the layer legend.

### Seal Stamps
- **Style:** solid vermilion through the ink filter, which adds displacement plus speckled voids gathered to one side. The label is centred in card stock at weight 700.
- **Shapes:** set by The Shape Is Layer Rule.
  - Frontend rectangles: 190 x 84.
  - Backend circle: radius 56.
  - Testing ovals: 92 tall, with the width fitted to the label.
- **State:** static. Stamps never animate.

### Small Print
Key/value rows. The key is a usuzumi label in a fixed column. The value is sumi body text starting at x 232. Rows are 46 units apart.

## Do's and Don'ts

### Do:
- **Do** put every surface on a card-stock sheet (#FBFBF9) with the card-edge hairline and the two-layer sheet shadow.
- **Do** keep vermilion (#D23B2A) to seal ink: the hanko and the stack stamps.
- **Do** write secondary print as sumi at 62% opacity, not a new grey.
- **Do** set the role as a sentence-case Zen Kaku Gothic line directly beneath the name.
- **Do** tilt each seal slightly (between -4° and +2°) and run it through the ink filter.
- **Do** choose a stamp's shape by its layer: rectangle for frontend, circle for backend, oval for testing.
- **Do** embed fonts as subset WOFF2 data URIs, and re-subset them when adding Japanese characters.
- **Do** give each SVG a `@media (max-width: 480px)` block that enlarges what matters and hides what another surface already says.
- **Do** honour `prefers-reduced-motion`, and keep the hanko settle as the only motion.

### Don't:
- **Don't** use Shippori Mincho for anything but the name.
- **Don't** set text in vermilion on card stock, or use vermilion for rules, links or accents.
- **Don't** put a tracked caption or eyebrow above the name, and don't set the role in tracked caps.
- **Don't** add shadows, glows or gradients to seals, text or rules.
- **Don't** leave an asset on a transparent background that depends on GitHub's theme colour.
- **Don't** use Rising Sun rays or other militaristic imagery.
- **Don't** invent katakana or kanji readings of names the owner has not approved.
- **Don't** add divider images between README sections, because GitHub's H2 rule already separates them.
