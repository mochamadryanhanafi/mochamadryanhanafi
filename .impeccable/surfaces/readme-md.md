---
version: 1
slug: "readme-md"
primary_target: "README.md"
related_targets: ["assets/banner.svg","assets/stack.svg"]
---

# Surface: GitHub profile README

Scope: `README.md` with `assets/banner.svg` and `assets/stack.svg`. Mode: **Persuade**. Recruiters/HR scan it to decide whether to contact Mochamad Ryan Hanafi, a fullstack developer. Action: reach the contact section and GitHub handle. Proof: only the facts the owner has supplied (name, role, stack). Constraints: GitHub `<img>` sanitizing (no JS, no external fonts; fonts are embedded as subset data-URI WOFF2). Must work on GitHub light and dark themes and on phones. The owner asked for "design brutalisme jepang". The ukiyo-e world (backed up in the scratchpad) and the meishi world are anti-references.

## Direction contract

THESIS: The profile is a Japanese teletext (文字放送) broadcast. Page P100 is the index carrying the name, and page P202 lists the stack, both raw grid pages with no ornament beyond the medium. This is screen brutalism: it refuses the soft, illustrated profile and the neo-brutalist card-and-offset-shadow default.

OWN-WORLD: The fixed broadcast eight on flat black: white #FFFFFF for body; yellow #FFFF00 for headlines; cyan #00FFFF for live figures and role; green #00FF00 for the page counter; and red, green, yellow and cyan as fastext key bars. Blue #0000FF is used only as the headline band, magenta #FF00FF only as the testing bar. One bitmap face (DotGothic16) sits on a rigid 40-column grid of 30×50 cells. Double-height and double-size rows carry hierarchy, and block-mosaic sixels draw every graphic. No glow, gradient or shadow.

STORY: The recruiter sees a broadcast page. The name fills the full 40 columns in double size, and the role is in English and katakana. The index rows map to the README sections, page P202 shows the stack by layer, and the fastext bar points to the contact section.

FIRST VIEWPORT: P100 at 40×12 cells (1200×600). Row 0 is the header: P100, a rolling green page counter that lands on 100, then 文字放送 FULLSTACK in yellow. Row 1 is a mosaic colour band. Rows 2–3 are "MOCHAMAD RYAN HANAFI" in double size, yellow on blue. Rows 5–6 are the double-height role in cyan "FULLSTACK DEVELOPER" and white "フルスタック開発者". Rows 8–10 hold the index (201 自己紹介, 202 技術, 300 連絡先) and the GitHub handle. Row 11 is the fastext bar. The page counter rolling in once is the only motion; under reduced motion it is static on 100.

FORM: teletext broadcast page, a dealt challenger (broadcast-programming-teletext-service) fused with Japanese 文字放送, chosen by the owner over the assigned exposed-concrete direction. seed:a6464781839b0194.

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance

## Open decisions

- Contact details, intro sentence and current-work list are still owner-supplied, and are hidden in README comments until filled.
- The decision round was delivered through the structured question tool after the decision-page wait was interrupted by the user.
