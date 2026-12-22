---
name: Mochamad Ryan Hanafi
description: A GitHub profile README printed as an ukiyo-e travel series, フルスタック道中 (the Fullstack journey).
colors:
  ai-prussian: "#1F3A6B"
  ai-wave: "#2C5486"
  ai-foam: "#A9BDD6"
  beni: "#C8442F"
  kiwara-straw: "#C9A44A"
  matsu-pine: "#4F6B45"
  matsu-shadow: "#2F4A2E"
  kayu-wood: "#8A6A3B"
  far-mountain: "#9DB0C6"
  sumi-keyblock: "#2E2A26"
  washi-margin: "#EEE5CF"
  kertas-print: "#F4ECD9"
typography:
  display:
    fontFamily: "Shippori Mincho, serif"
    fontSize: "56px"
    fontWeight: 800
    letterSpacing: "-0.3px"
  headline:
    fontFamily: "Shippori Mincho, serif"
    fontSize: "34px"
    fontWeight: 800
  title:
    fontFamily: "Shippori Mincho, serif"
    fontSize: "28px"
    fontWeight: 800
  body:
    fontFamily: "Zen Kaku Gothic New, sans-serif"
    fontSize: "26px"
    fontWeight: 500
    letterSpacing: "0.5px"
  label:
    fontFamily: "Zen Kaku Gothic New, sans-serif"
    fontSize: "24px"
    fontWeight: 500
    letterSpacing: "0.5px"
rounded:
  sheet: "4px"
  print: "0px"
spacing:
  sheet-inset: "24px"
  print-gutter: "28px"
  frame-inset: "9px"
components:
  washi-sheet:
    backgroundColor: "{colors.washi-margin}"
    rounded: "{rounded.sheet}"
  print-frame:
    backgroundColor: "{colors.kertas-print}"
    rounded: "{rounded.print}"
  name-cartouche:
    backgroundColor: "{colors.kertas-print}"
    textColor: "{colors.sumi-keyblock}"
    typography: "{typography.display}"
    rounded: "{rounded.print}"
    width: "770px"
    height: "172px"
  title-tanzaku:
    backgroundColor: "{colors.beni}"
    textColor: "{colors.kertas-print}"
    typography: "{typography.title}"
    rounded: "{rounded.print}"
    width: "64px"
  station-tanzaku:
    backgroundColor: "{colors.beni}"
    textColor: "{colors.kertas-print}"
    rounded: "{rounded.print}"
    width: "40px"
  station-label:
    textColor: "{colors.sumi-keyblock}"
    typography: "{typography.headline}"
---

# Design System: Mochamad Ryan Hanafi

## Overview

**Creative North Star: "The Fullstack Road Series"**

The profile is a set of woodblock prints from one travel series. The banner is the title print: a landscape with the name carved into a paper cartouche, a beni tanzaku that reads フルスタック道中 vertically, and travellers crossing an arched wooden bridge in the rain. The stack image is the next sheet in the series. It holds three station prints, Frontend, Backend and Testing, each with its own vertical station name and a carved label beneath. Every fact sits inside the picture as a printed object, not in a list beside it.

The method is the woodblock's. Flat colour fields sit inside sumi keylines, and the only gradients are bokashi wipes (sky, water haze), which fade one ink into the paper. Prussian blue carries most of the surface, beni is spent on the tanzaku and one umbrella, and everything is printed on a warm washi sheet with a faint horizontal fibre grain. Two typefaces do all the lettering: a heavy Mincho as the carved voice and a quiet Gothic for small print.

This world replaces the earlier meishi & hanko card, and it also rejects the neon developer banner that came before that. It is not a copy of any existing print, and it has no rising-sun rays.

**Key Characteristics:**
- Every image is a washi sheet carrying one or more framed prints.
- Flat fills inside sumi keylines; gradients only as bokashi.
- One seigaiha unit builds all water and the stack sheet's base band.
- Vertical katakana on beni tanzaku names each print.
- Rain is the only motion, and it stops under reduced motion.

## Colors

A woodblock palette: Prussian blue dominant, one red, earth and pine tones, and two papers.

### Primary
- **Ai, Prussian Blue** (ai-prussian): the bokashi sky of the title print, the haze at the foot of the water, and the shaded face of the peak. It is the colour of most of the banner.
- **Wave Blue** (ai-wave) and **Foam Line** (ai-foam): the fill and the three ring lines of the seigaiha unit. They appear only inside that pattern.

### Secondary
- **Beni** (beni): the title tanzaku, the three station tanzaku, and one traveller's umbrella. Nothing else is red.

### Tertiary
- **Straw** (kiwara-straw): the travellers' straw hats and rain capes.
- **Pine** (matsu-pine) and **Pine Shadow** (matsu-shadow): hills and pine-needle clusters.
- **Wood** (kayu-wood): the bridge deck, island, checkpoint gate and fence.
- **Far Mountain** (far-mountain): the most distant range, printed without a keyline so it recedes.

### Neutral
- **Sumi Keyblock** (sumi-keyblock): every keyline, every carved letter, the travellers, the rain strokes, the sheet shadow and the fibre grain. Text is never pure black.
- **Washi Margin** (washi-margin): the sheet that surrounds the prints.
- **Print Paper** (kertas-print): the paper inside a print frame, the name cartouche, and the lettering reversed out of beni.

Station skies carry their own bokashi colours, local to one print each: dawn (#D9774F to #E9A87E) for Frontend, night (#16203F to #3A4F84, deep seigaiha #1B2A50 / #5E77A6) for Backend, and rain grey (#4E5A68 to #8E99A0) for Testing. The umbrella traveller's figure carries two more scene colours: an indigo kimono and sleeve (#3E5680) with a print-paper obi, and a pale head (#E8D3B0). The Testing gate's door panels are a darker wood (#5B4428). They are scene colours, not system tokens.

### Named Rules
**The Single Red Rule.** Beni marks names (tanzaku) and one umbrella per scene. Never use it for rules, links, borders or emphasis.

**The Bokashi-Only Gradient Rule.** A gradient is always one ink fading into paper or into itself, top to bottom. No multi-hue or decorative gradients.

## Typography

**Display Font:** Shippori Mincho 800 (with serif)
**Body Font:** Zen Kaku Gothic New 500 (with sans-serif)

**Character:** The Mincho at its heaviest weight reads as letters cut into a block. The Gothic is the printer's small notation set beside it. Both are subset and embedded in each SVG as base64 WOFF2 under their real family names (SIL OFL), because GitHub's image proxy loads no external fonts.

### Hierarchy
- **Display** (800, 56px, -0.3px): the name in the cartouche, used once.
- **Headline** (800, 34px, centred): station names under each station print (Frontend, Backend, Testing).
- **Title** (800, 28px, centred, one glyph per line): vertical katakana on the title tanzaku. Station tanzaku use the same treatment at 23px.
- **Body** (500, 26px, 0.5px, sumi at 72% opacity, centred): the technologies under each station label.
- **Label** (500, 24px, 0.5px): the role line in the cartouche. The Japanese gloss in that line drops to 65% opacity with 2px tracking.

### Named Rules
**The Carved Voice Rule.** Names are set in the Mincho at 800 and nothing else. Facts and notes are set in the Gothic at 500. No third face and no other weights.

**The Vertical Name Rule.** Japanese names on tanzaku run vertically, one glyph per line, centred, with small kana (ッ) nudged up and right as in hand-set vertical type.

## Layout

Each image is 1240px wide and scales to the README column through `width="100%"`. The washi sheet sits 16px in from the image edge, and the print frame sits 24px inside the sheet. The banner is one landscape print (1160×620 inside a 1240×700 image). The stack image is 1240×600 (sheet 1208×576). It holds three 360×300 station prints in a row with 28px gutters, a centred label pair under each (station name baseline 416, technologies 460), and a 72px seigaiha band at the sheet base (from y 516). The scenes are a dawn pine (Frontend), a moonlit row of kura storehouses (Backend), and a sekisho checkpoint gate with a wood palisade and a straw-caped traveller waiting in the rain (Testing).

The title print composes in bands: bokashi sky over the top 300px, mountain ranges, a sumi waterline, seigaiha water below. The cartouche is anchored top-left and the tanzaku top-right; the bridge arcs across the lower half from left edge to the island on the right.

The README text runs in bilingual section headings (Japanese, a middle dot, then Indonesian), with each image centred at full width.

**Phone adaptation.** Below a rendered width of 480px, an in-SVG media query enlarges small print so it survives the scale-down: role line 24px to 46px with the Japanese gloss hidden, station labels 34px to 48px, technology lines 26px to 46px. The station label group lifts 26px (translateY(-26px)) to clear the base band. A two-technology line breaks onto two lines: separate narrow-screen copies are shown and the single-line copy is hidden.

## Elevation & Depth

Depth inside a print is pictorial only: overlapping flat planes, a far range without keylines, and bokashi haze. The one physical shadow is the washi sheet's, as if the print lies on a table.

### Shadow Vocabulary
- **Sheet lift** (two stacked drop shadows in sumi: 0 1px 1px at 20%, then 0 10px 12px at 16%): under the washi sheet only, never on a print, cartouche or tanzaku.

### Named Rules
**The Paper On Table Rule.** Only the sheet casts a shadow. Everything printed on it is flat.

## Shapes

Prints, cartouches and tanzaku are square-cornered rectangles; only the washi sheet softens to a 4px corner. Every printed object is bounded by a sumi keyline (3px on the title print frame and cartouche, 2.5px on station frames and the title tanzaku, 2px on station tanzaku and scene shapes). The cartouche is double-framed: a 1.2px inner rule 9px inside the outer line. The title tanzaku carries a 1px paper-coloured inner rule at 70% opacity. Travellers are gestured silhouettes: legs and staff are tapered filled shapes, not uniform strokes. Natural forms (hills, pine clusters, hats, capes) are drawn as quadratic curves with round joins. The seigaiha unit is a 40×20 tile of overlapping circles with three concentric ring lines.

## Components

### Washi Sheet
The ground of every image: washi margin, 4px corner, the sheet-lift shadow, and a fibre grain (horizontal fractal noise in sumi at about 7% alpha) laid over the sheet and again over each print at 80% opacity.

### Print Frame
A clipped rectangle of print paper with a bokashi sky, scene planes and a seigaiha water band under a 2px sumi waterline, closed by a sumi keyline. No radius.

### Name Cartouche
Print paper, double sumi frame, the name in the display style and the role in the label style beneath. One per profile, in the title print only.

### Beni Tanzaku
A narrow vertical beni strip with a sumi keyline and vertical katakana reversed in print paper. Title size 64px wide; station size 40px wide, with height fitted to the word.

### Station Label
Under each station print: the station name in the headline style, then its technologies in the body style.

### Seigaiha Band
The single seigaiha unit used as water in every print (scaled 1.1 in the banner, 0.8 in stations) and as the 72px base band of the stack sheet. The Backend station recolours it with its night blues.

### Rain
Fine slanted sumi strokes (a 30×60 tile, 1.4px lines, rotated 14 degrees, 30% opacity) falling continuously over the title print: a linear 0.75s loop translating 60px. Under `prefers-reduced-motion: reduce` it stands still. The Testing station uses the same rain statically.

## Do's and Don'ts

### Do:
- **Do** bound every printed shape with a sumi keyline and fill it flat.
- **Do** build all water from the one seigaiha unit, recoloured only for a night scene.
- **Do** give each new print its own beni tanzaku with a vertical katakana name and a centred Mincho label beneath.
- **Do** embed subset fonts in every SVG and keep the 480px media query that enlarges small print.
- **Do** keep text in sumi or print paper, never pure black or white.

### Don't:
- **Don't** use beni anywhere but tanzaku and one umbrella.
- **Don't** add gradients that are not a single-ink bokashi.
- **Don't** add a second animation; rain is the only motion and must stop under reduced motion.
- **Don't** shadow anything but the washi sheet.
- **Don't** use rising-sun rays or reproduce an existing print.
- **Don't** return to the meishi & hanko card or a neon developer banner.
