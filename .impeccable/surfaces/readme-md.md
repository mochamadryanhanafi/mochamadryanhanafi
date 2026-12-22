---
version: 1
slug: "readme-md"
primary_target: "README.md"
related_targets: ["assets/banner.svg","assets/stack.svg","assets/divider.svg"]
---

# Surface: GitHub profile README

Scope: `README.md` with `assets/banner.svg`, `assets/stack.svg`, `assets/divider.svg`. Mode: **Persuade**. Recruiters/HR scan it to decide whether to contact Mochamad Ryan Hanafi, a fullstack developer. Action: reach the contact section and GitHub handle. Proof: only the facts the owner has supplied (name, role, stack). Constraints: GitHub `<img>` sanitizing (no JS, no webfonts, viewer system fonts only), works on GitHub light + dark themes and on phones.

## Direction contract

THESIS: The profile is a meishi handed to the recruiter with both hands: name, role and reach on one sealed card. It refuses the dev-profile default of a dark neon banner over badge rows.

OWN-WORLD: Bright card stock (#FBFBF9) with faint fibre and a real edge and shadow, so it holds on white and dark pages. Sumi ink (#1A1A1A) for print, diluted usuzumi for secondary lines, vermilion (#D23B2A) only as seal ink. Mincho for the name, tracked small caps for the role. Seals are carved: stroke katakana and knocked-out labels, with ink speckle.

STORY: The recruiter sees a business card, reads the name and "Fullstack Developer", sees the stack sealed on a paper strip below, and scrolls to the contact section.

FIRST VIEWPORT: One horizontal meishi centred at ~680px. Role caps top-left, katakana reading above a large Latin name, and the ハナフィ hanko stamped to the right of the name at -4°. GitHub handle and stack summary sit in the small print at bottom-left. The seal stamps in once on load; under reduced motion it is static.

FORM: meishi & hanko, position 1 of my ordered list (IMPECCABLE’S PICK), seed:878cb6d425147fa1.

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance

## Open decisions

- Contact details, intro sentence and current-work list are still owner-supplied placeholders.
- 3D contribution calendar: no generating workflow exists yet. GitHub's native contribution graph already shows below the README.
