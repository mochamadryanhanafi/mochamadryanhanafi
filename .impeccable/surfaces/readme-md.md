---
version: 1
slug: "readme-md"
primary_target: "README.md"
related_targets: ["assets/banner.svg","assets/stack.svg"]
---

# Surface: GitHub profile README

Scope: `README.md` with `assets/banner.svg`, `assets/stack.svg` (dividers removed: GitHub H2s already draw a rule). Mode: **Persuade**. Recruiters/HR scan it to decide whether to contact Mochamad Ryan Hanafi, a fullstack developer. Action: reach the contact section and GitHub handle. Proof: only the facts the owner has supplied (name, role, stack). Constraints: GitHub `<img>` sanitizing (no JS, no external fonts; fonts are embedded as subset data-URI WOFF2), works on GitHub light + dark themes and on phones.

## Direction contract

THESIS: The profile is a meishi handed to the recruiter with both hands: name, role and reach on one sealed card. It refuses the dev-profile default of a dark neon banner over badge rows.

OWN-WORLD: Bright card stock (#FBFBF9) with faint fibre and a real edge and shadow, so it holds on white and dark pages. Sumi ink (#1A1A1A) for print, diluted usuzumi for secondary lines, vermilion (#D23B2A) only as seal ink. Mincho for the name, a sentence-case Zen Kaku Gothic role line beneath it. Seals are carved: stroke katakana and knocked-out labels, with ink speckle.

STORY: The recruiter sees a business card, reads the name and "Fullstack Developer", sees the stack sealed on a paper strip below, and scrolls to the contact section.

FIRST VIEWPORT: One horizontal meishi centred at ~680px. A large Latin name with the role directly beneath it ("Fullstack Developer · フルスタック開発者"), and the ハナフィ hanko stamped to the right of the name block at -4°. (Revised after finish review: the tracked-caps role above the name was the banned eyebrow, and a full-name katakana reading would invent a transliteration the owner never approved.) GitHub handle and stack summary sit in the small print at bottom-left. The hanko stamps in once on load from an already-visible state; the stack seals are static; under reduced motion nothing moves. Below 480px rendered width the card enlarges role and handle and hides the stack small print.

FORM: meishi & hanko, position 1 of my ordered list (IMPECCABLE’S PICK), seed:878cb6d425147fa1.

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance

## Open decisions

- Contact details, intro sentence and current-work list are still owner-supplied placeholders.
- 3D contribution calendar removed from README: no generating workflow exists. GitHub's native contribution graph already shows below the README.
