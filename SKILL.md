---
name: unprinciples-design
description: Use this skill to generate well-branded interfaces and assets for The Burner Unprinciples (the satirical "Sacred Bureaucracy" brand by the Bureau of Radical Compliance), either for production or throwaway prototypes/mocks/etc. Contains essential design guidelines, colors, type, fonts, assets, and UI kit components for prototyping.
user-invocable: true
---

Read the `README.md` file within this skill, and explore the other available files.

This is **"The Sacred Bureaucracy, Defaced"** — present absurd, self-undermining content with
the dead-serious gravity of an official proclamation, then **mark it up like a leaked, annotated
memo**. The seriousness of the substrate is what makes the scrawled defacement land. The
**canonical direction is "Marked-Up Exposé"** (the default); a clean **"Deadpan Decree"** is the
alternate substrate, switchable in the website's Tweaks panel.
Key foundations: Libre Caslon for the sacred clause text, JetBrains Mono for the
fine-print caveats, Saira Stencil for rubber-stamp seals, **Caveat for the cynic's margin
scrawls**; a Black Rock playa palette (bone paper, charcoal ink, one ember accent, oxidized
stamp red, desert night); letterpress flatness (hard ink-offset shadows, never blur); square
corners; daggers, asterisks, double rules, editorial rubber stamps; and the **annotation layer**
— highlighter swipes, wavy review-underlines, circled phrases, and handwritten margin translations.

Files of note:
- `colors_and_type.css` — the single source of truth for color, type, spacing, radii, elevation tokens. Import it.
- `assets/seal.svg`, `assets/wordmark.svg` — the brand marks.
- `preview/` — small specimen cards documenting the system.
- `ui_kits/website/` — a hi-fi, click-through recreation of the manifesto website, with reusable JSX components (Article, Stamp, Seal, Wordmark, TopBar, Footer, Hero, Button).

If creating visual artifacts (slides, mocks, throwaway prototypes, etc), copy assets
out and create static HTML files for the user to view. If working on production code,
copy assets and read the rules here to become an expert in designing with this brand.

If the user invokes this skill without any other guidance, ask them what they want to
build or design, ask some questions, and act as an expert designer who outputs HTML
artifacts *or* production code, depending on the need. Always keep the tone deadpan and
institutional; never wink; never use emoji.
