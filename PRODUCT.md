# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Primary: **recruiters and HR** opening the GitHub profile page of Mochamad Ryan Hanafi while screening a candidate, usually from a job application, LinkedIn, or a CV link, often in a quick scan between other candidates. Their job: decide within seconds who this is, what he builds, and whether to reach out.

## Product Purpose

A GitHub profile README (repo `mochamadryanhanafi/mochamadryanhanafi`) that introduces Mochamad Ryan Hanafi as a **fullstack developer**. Success: a recruiter leaves knowing the name, the role, the working stack, and how to make contact.

## Positioning

A personal profile: the differentiator is the person's own work and identity, not a product mechanism. Nothing on the page may claim experience, employers, or results that the owner has not supplied.

## Operating Context

- Rendered by GitHub's README renderer on github.com, in both GitHub light and dark themes, at a content column of roughly 830–1010 px on desktop and scaled down on mobile (GitHub app and mobile web).
- Images are embedded with `<img>`; SVGs are sanitized: no JavaScript, no external fonts or remote images, links inside images do not work. SMIL/CSS animation inside the SVG does run.
- External fonts cannot load inside an `<img>` SVG, so the SVGs embed **subset WOFF2 fonts as base64 data URIs** (Shippori Mincho, Zen Kaku Gothic New; SIL OFL). Keep them embedded; removing them drops the text to the viewer's system fonts and can turn Japanese characters into empty boxes.

## Capabilities and Constraints

- Files: `README.md`, `assets/banner.svg`, `assets/stack.svg`. No 3D contribution calendar is referenced; GitHub's native contribution graph already shows below the README.
- Stack shown: Astro, Svelte (frontend), Go (backend), Playwright, Vitest (testing). Confirmed indirectly via role answer "Fullstack developer"; open to correction.
- Undecided: contact details (email, LinkedIn, website), current focus/projects list, intro sentence. These stay as placeholders until supplied; never invent them.

## Brand Commitments

- Name as displayed: **Mochamad Ryan Hanafi**.
- Role: **Fullstack developer**.
- Visual theme pinned by the owner: **Japanese** ("tema jepang"). Militaristic imagery (e.g. Rising Sun flag rays) is excluded.

## Evidence on Hand

- No projects, employers, testimonials, metrics, or links supplied yet. Do not fabricate any.
- Stack list as above.

## Product Principles

1. A recruiter understands name, role, and stack in the first glance.
2. Honest over impressive: only facts the owner supplied appear.
3. Reads cleanly in both GitHub themes and on a phone.
4. Lightweight: assets stay small and load fast inside GitHub.

## Accessibility & Inclusion

Every image carries meaningful `alt` text and an SVG `<title>`; text in images keeps readable contrast against both GitHub light and dark page backgrounds.
