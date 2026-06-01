# UI Kit — The Unprinciples (manifesto website)

A hi-fi, click-through recreation of the **one core product**: the single-page
satirical proclamation that presents all eleven Unprinciples. There is no app,
no dashboard, no login — the website *is* the artifact: a digital broadside
issued by the Bureau of Radical Compliance.

> This is a *recreation for prototyping*, not production code. Components are
> cosmetic and modular so they can be reassembled into new designs quickly.

## Run it
Open `index.html`. It loads `../../colors_and_type.css` (the design-system tokens),
React + Babel from CDN, then the components below. Fonts come from Google Fonts.

## Two directions (Tweaks panel)
Enable **Tweaks** in the toolbar to switch the whole site between two tonal directions:
- **Marked-Up Exposé** *(default · canonical)* — louder and more overtly satirical: the sacred document has been
  *defaced by a cynic*. A "LEAKED INTERNAL DRAFT" banner, DO-NOT-DISTRIBUTE / UNOFFICIAL
  stamps over the masthead, a highlighter swipe on "Un", the circled "Whenever convenient"
  with a handwritten callout, plus per-article **margin scrawls** (the cynic's translation),
  highlighter on every exception, wavy underlines on each ideal, and oversized angled stamps.
- **Deadpan Decree** *(alternate)* — the restrained "Sacred Bureaucracy": the satire is
  carried entirely by the gap between ceremonial layout and self-undermining content. This
  is the clean *substrate* the Exposé defaces.

Other tweaks: **Accent** (ember / amber / alarm-red / ink), **Margin scrawls** on/off,
**Paper grain** on/off. The mode is driven by a `mode-expose` class on `<body>`; all
exposé annotations are inert (display:none) in Deadpan mode.

## Interactions (all faked, click-through)
- **Live article counter** — the fixed top bar tracks which Article (I–XI) is in view.
- **INDEX menu** — opens a two-column index of all eleven principles; click to jump.
- **"Review the conditions"** — each Article expands an *Addendum · Subsection (c)*
  of additional fine print.
- **Ratify (Conditionally)** — the closing affirmation stamps the page with a
  rubber-stamp **"APPROVED — CONDITIONALLY"** (with a stamp "thunk" animation) and
  a deadpan confirmation.
- **Reveal on scroll** — Articles fade up as you reach them (scroll-listener driven,
  with a safety fallback so content is never left hidden).

## Components
| File | Exports | What it is |
|---|---|---|
| `data.js` | `window.UNPRINCIPLES` | The eleven principles, each decomposed into `ideal` / `turn` / `exceptions` + a stamp. Source of truth for copy. |
| `Brand.jsx` | `Seal`, `Wordmark`, `Stamp` | The brand marks, inlined as SVG so page webfonts apply. `Stamp` is the rotated rubber-stamp primitive. |
| `UI.jsx` | `Button`, `Eyebrow`, `Rule`, `GrainOverlay` | Primitives. `Button` has `primary` / `secondary` / `ghost`; press collapses the ink-offset shadow. `GrainOverlay` is the low-opacity dust texture. |
| `Article.jsx` | `Article` | **The core component.** Margin numeral + Caslon clause with the italicized "turn" + expandable addendum + an angled stamp. |
| `Chrome.jsx` | `TopBar`, `Footer` | Fixed masthead with counter + INDEX menu; desert-night footer. |
| `Hero.jsx` | `Hero` | The proclamation masthead with the Bureau seal. |
| `tweaks-panel.jsx` | `useTweaks`, `TweaksPanel`, `Tweak*` | Tweaks shell + controls (host-protocol wiring) powering the two directions. |
| `App.jsx` | mounts everything | Tweaks state + mode switching, scroll tracking, jump-to-article, and the `RatifySection`. |

## Notes & fidelity
- The source repo (`hagelien/burnerunprinciples`) shipped **only the text** — no
  prior UI — so this layout is an original interpretation built to serve the
  document's deadpan-legal tone. It is faithful to the *content*, not to any
  pre-existing screen.
- Motion is deliberately minimal ("letterpress is still"): a load fade-up, the
  scroll-cue nudge, and a single stamp thunk.
