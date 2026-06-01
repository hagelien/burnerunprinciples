# THE BURNER UNPRINCIPLES — Design System

> *A Practical Guide to Honoring Burner Culture Whenever Convenient*
> Issued by **THE BUREAU OF RADICAL COMPLIANCE** — Est. Whenever Convenient*
>
> *\*Terms apply.*

---

## 1 · What this is

**The Burner Unprinciples** is a satirical website that parodies the famous *10 Principles of Burning Man* by re-writing them as the **"Unprinciples"** — the same noble ideals, but with every loophole, caveat, and quiet hypocrisy spelled out in deadpan legalese. It exists to demonstrate the folly of compromising on the established principles of burner culture.

The whole joke rests on **tone**: the content is absurd and self-undermining, but it is presented with the dead-serious gravity of a **constitution, a civic ordinance, or a sacred decree**. The design must be utterly earnest. The funnier the layout *refuses* to wink, the harder the satire lands. This is **serious, playful, and ironic at the same time** — the seriousness *is* the playfulness.

The conceit: the document is published by a fictional institution, **The Bureau of Radical Compliance**, which reveres the principles so deeply that it has helpfully annotated each one with all the conditions under which it may be set aside.

### The product
There is **one core product**: the **manifesto website** — a single, scroll-driven proclamation that presents all eleven Unprinciples. There is no app, no dashboard, no login. The website *is* the artifact: a digital broadside.

---

## 2 · Sources & provenance

This system was built from one source repository. **Do not assume the reader has access** — these are recorded so anyone who *does* can dig deeper.

| Source | URL | What's in it |
|---|---|---|
| GitHub — `hagelien/burnerunprinciples` | https://github.com/hagelien/burnerunprinciples | A single file, `unprinciples.md`, containing the full satirical text of all 11 Unprinciples. No code, no styling, no prior design. |

The repository is **content-only**. Everything visual in this design system — the typography, the palette, the seal, the "Bureau of Radical Compliance" framing — was **created from scratch** to serve the tone of that text. Read the source markdown to better understand the voice before designing anything new with this brand.

> **The 11 Unprinciples** (paraphrased): 1. Radical Inclusion · 2. Gifting · 3. Decommodification · 4. Radical Self-Reliance · 5. Radical Self-Expression · 6. Communal Effort · 7. Civic Responsibility · 8. Leaving No Trace · 9. Participation · 10. Immediacy · 11. Consent. Each pairs a noble opening clause with an escalating cascade of exceptions.

---

## 3 · CONTENT FUNDAMENTALS

The voice is the product. Get this wrong and nothing else matters.

### The core sentence structure
Every Unprinciple follows the same rhythm — and you should too when writing new copy:

> **[A noble, sincere ideal stated plainly]** — *unless / except / provided that / after first checking* **[an escalating, increasingly petty list of exceptions that quietly dismantles the ideal].**

Example, verbatim from the source:
> *"A gift is unconditional, **unless** it comes with a small expectation of attention, gratitude, visibility, reimbursement, reciprocal favors, or a tasteful mention in the event group."*

The humor is **cumulative and deadpan**. The opening is delivered with total sincerity; the exceptions arrive in a calm, reasonable-sounding list that keeps going one clause too long. Never signal the joke. Never wink.

### Tone
- **Institutional, reverent, bureaucratic.** This reads like a founding document that has been to too many committee meetings.
- **Dry, formal, ironic.** The comedy comes from the gap between formal register and petty content — never from jokey phrasing.
- **Self-aware but never breaking character.** The Bureau genuinely believes it is upholding the principles.

### Voice & person
- **"We"** — the community / the Bureau speaks collectively. ("We value creative cooperation…") Occasionally **"each individual"** for the rules imposed on members.
- **Avoid "you."** This is decree, not marketing. It addresses a congregation, not a customer.

### Casing
- **Principle names:** Title Case — *Radical Self-Reliance*, *Leaving No Trace*.
- **The institution & official stamps:** ALL CAPS, stencil — *BUREAU OF RADICAL COMPLIANCE*, *APPROVED — CONDITIONALLY*.
- **Eyebrows & metadata labels:** ALL CAPS mono, letter-spaced — *ARTICLE IV · AS AMENDED*.
- **Fine print / footnotes:** lowercase mono — *"terms apply. see subsection (c)."*

### Punctuation & marks
- **Em dashes** to introduce the turn from ideal to exception.
- **Footnote daggers and asterisks** ( * † ‡ § ¶ ★ ∗ ) used liberally and pedantically, as a real legal document would.
- Lists inside a sentence, comma-separated, allowed to run long — the length *is* the joke.

### Emoji
- **None. Ever.** A constitution does not use emoji. Use typographic marks (★ ∗ † § ¶) instead — they read as official, archival, and dry.

### Specific vocabulary that fits the world
*the playa · the vibe · radical · the event group · the same five people as last year · a spreadsheet · whenever convenient · as amended · provided that · subsection · in good faith · pending review · the Bureau · ratified · notwithstanding.*

### The margin-scrawl voice (Exposé only)
The canonical Exposé direction adds a *second* voice that breaks character: a cynic
scrawling in the margins. Where the body text is reverent and formal, the scrawl is
**lowercase, clipped, exasperated, and plain-spoken** — the quiet part said out loud.
It "translates" each principle into what it actually means, in ≤6 words:
- *Gifting* → **"it's a gift!! say it back though"**
- *Decommodification* → **"no ads. (cute ads exempt.)"**
- *Participation* → **"participation = watching, confirmed"**
- *Consent* → **"ask first\* \*if convenient"**
Rules: never a full sentence, never formal, occasional doubled exclamation, set in
the handwriting font. It is the *only* place the brand winks — everything else stays
deadpan, which is what makes the scrawl land.

### Sample microcopy (write new copy like this)
- Button: **READ THE FULL DECREE** / **VIEW EXCEPTIONS** / **RATIFY (CONDITIONALLY)**
- Empty state: *"No exceptions on file. This is itself an exception."*
- Footer: *"Leave no trace.† †Tiny traces excepted."*
- Stamp: **VIBES PENDING** · **APPROVED — CONDITIONALLY** · **VOID WHERE INCONVENIENT**

---

## 4 · VISUAL FOUNDATIONS

The aesthetic is **"The Sacred Bureaucracy, Defaced"** — an official proclamation printed on dust-aged paper, then **marked up by a cynic**. Think letterpress broadside meets leaked, highlighted, hand-annotated internal memo, all weathered by the Black Rock Desert.

> **Canonical direction = "Marked-Up Exposé."** The brand has two registers, switchable in the website's Tweaks panel: a restrained **Deadpan Decree** (the clean document) and the louder **Marked-Up Exposé** (the document defaced with annotations). **Exposé is the default and canonical look.** The deadpan document is its *substrate* — build the clean proclamation first, then deface it. Everything below describes the substrate; the **Annotation layer** subsection describes the defacement that sits on top.

### Color
A **Black Rock playa** palette — warm, sun-bleached, dusty. Full tokens in `colors_and_type.css`.
- **Light (default):** bone paper `#EDE4D0`, deeper sand panels `#E3D8BF`, alkali dust dividers `#CDBE9F`. Text in warm charcoal "ink" `#1C1813`.
- **Accent:** a single **burnt-orange ember** `#C2511E`. Used sparingly — links, the one key word, footnote markers, a single rule. It is the only saturated color; everything else is earth.
- **Stamp red:** oxidized rubber-stamp red `#9B2D20` — reserved for the seal and stamps, *not* general accent.
- **Dark (desert night):** near-black `#14110C` with warm ash text `#C9BFA8`, for inverted sections and footers. Imagine the same document read by firelight.
- **Imagery vibe:** if photos are added, they should be **warm, dusty, high-noon or golden-hour, slightly faded** — playa dust, not saturated festival color. Black-and-white archival photos also fit ("documentation of the proceedings").

### Typography
Three voices, each doing narrative work (full scale in `colors_and_type.css`):
- **Libre Caslon** (display + text) — the typeface lineage of constitutions and declarations. Carries all the *sacred* content: hero, principle titles, the noble opening clauses. Italic Caslon for emphasis and the "Un" in the wordmark.
- **JetBrains Mono** — the **fine print** voice. Every caveat, footnote, metadata label, and stamp-adjacent annotation. Mono reads as "contractual addendum typed up after the fact."
- **Saira Stencil One** — **rubber-stamp seals only.** The Bureau's name, official stamps. Used very sparingly; it is loud on purpose.

The fundamental type tension: **sacred serif vs. bureaucratic mono.** The principle is scripture; the caveats are the terms of service stapled to the back.

### Spacing & layout
- **Generous, document-like.** 4px base unit; sections breathe with 96–128px vertical rhythm. The page should feel like a single tall page of an important book.
- **Centered measure for proclamation text**, but the *caveats* break to a constrained mono column or a right-aligned margin note — like annotations in a legal text.
- **Hairline & double rules** ( `border-top: 3px double` ) divide articles, exactly as printed statutes use rules. Rules are structural and frequent.
- **Fixed elements:** a slim top bar with the wordmark + a running "ARTICLE n / XI" counter; otherwise the page scrolls as one continuous decree.
- **Grid-breaking:** big principle numerals (I–XI) set in the margin, oversized, ember-colored, occasionally bleeding off the edge.

### Backgrounds & texture
- **No gradients as decoration.** Backgrounds are flat paper tones. Atmosphere comes from a subtle **paper-grain / dust noise overlay** at very low opacity, never a blur or mesh.
- Optional faint **registration marks, rule borders, and a thin framing keyline** around the whole page, like a printed certificate.
- Full-bleed photography is allowed for section breaks (playa, dust, fire) — desaturated and warm — but the brand survives entirely without imagery. Use the `<image-slot>` placeholder where the user should supply real playa photos.

### Borders, cards & elevation
- **Letterpress, not Material.** There are **no soft drop shadows and no blur.** "Elevation" is a **hard ink-offset block** ( `box-shadow: 3px 3px 0 0 var(--ink)` ) — the look of two ink impressions slightly out of register.
- **Cards** = bordered paper panels with a 1px ink or dust keyline, square corners, and optionally the hard offset shadow. They look stamped onto the page, not floating above it.
- **Corner radius:** **0 by default.** Documents have corners. The *only* curved thing in the system is a circular **seal** (`50%`). Chips/stamps may use 2px, barely.

### Stamps & seals (the signature motif)
- The **circular Bureau seal** (`assets/seal.svg`) and **rubber stamps** are the brand's most recognizable device. Stamps are stencil text in stamp-red, set in a ruled box or rotated 3–8°, often overlapping content as if applied by hand.
- Stamps editorialize: **APPROVED — CONDITIONALLY**, **VIBES PENDING**, **VOID WHERE INCONVENIENT**, **AS AMENDED**, **TERMS APPLY**.

### Annotation layer (canonical — "Marked-Up Exposé")
This is the defacement that sits on top of the clean document, and the **default brand look**.
It reads like a leaked official memo someone went at with a highlighter and a red pen.
- **Handwriting** (`--hand`, *Caveat*): the cynic's voice. Used for **margin scrawls** — a short, lowercase, hand-written "translation" pinned beside each principle (`.u-scrawl`, rotated ~−3°, ember, led by a ↳ arrow). e.g. beside *Gifting*: *"it's a gift!! say it back though."* This is the one place the brand drops its formal register — and only here.
- **Highlighter** (`.u-mark`): a marker swipe (ember at ~34% alpha, clipped to the text box) dragged across the **damning part** — typically the entire cascade of exceptions. The eye is led straight to the hypocrisy.
- **Annotated underline** (`.u-wavy`): a wavy ember underline scribbled under the official **ideal**, as if flagged for review.
- **Leaked-document chrome:** a **"LEAKED INTERNAL DRAFT"** banner (ink bar, ember rules), and stamps gone feral over the masthead — **DO NOT DISTRIBUTE**, **UNOFFICIAL** — larger and more steeply rotated than the deadpan stamps. Stamps in exposé scale up (~1.5×) and overlap titles.
- **Circled phrase:** the key phrase (*"Whenever convenient"*) gets a hand-drawn ellipse (lopsided `border-radius`, ~−2° rotation) with a Caveat callout pointing at it.
- **Slight skew:** article blocks rotate ±0.3–0.4° — pages taped down slightly crooked. Subtle; never more.
- **Restraint still applies.** The substrate stays elegant; the annotations are the *only* loud layer. Don't let highlighter touch the titles or the chrome. The contrast between clean Caslon and scrawled marker is the whole effect. (All of this is `display:none` in Deadpan mode — gated behind a `mode-expose` class on `<body>`.)

### Motion
- **Dignified and minimal — letterpress is still.** Default to stillness.
- Page load: a slow, **staggered fade-up** of articles (200–400ms, ease-out), as if pages are being turned.
- The one allowed flourish: a stamp **"thunk"** — a stamp scales from ~1.15 down to 1 with a quick settle and a tiny rotation, as if pressed onto the page. Use once or twice, never everywhere.
- **Hover:** links shift to ember and gain an underline; buttons invert ink↔paper or shift the offset shadow. No glows.
- **Press:** the ink-offset shadow collapses to `0 0` and the element nudges 2px down/right — the physical feeling of a stamp being pressed. No scale-down bounce.
- **Easing:** `cubic-bezier(.2,.7,.2,1)` for entrances; instant/linear for ink presses. No springy overshoot beyond the single stamp thunk.

### Transparency & blur
- **Avoid blur and glassmorphism entirely** — wrong material. Paper is opaque. The only transparency is the low-opacity grain/dust overlay and faint dust-colored rule tints.

---

## 5 · ICONOGRAPHY

The brand is **typographic and archival**, not icon-driven. It behaves like a printed legal document, which uses *marks*, not pictograms.

- **Primary "icons" are typographic marks:** ★ ∗ † ‡ § ¶ № — footnote daggers, section marks, asterisks. These carry almost all the "iconographic" load and reinforce the legal-document world. Use these before reaching for any drawn icon.
- **Annotation marks (canonical Exposé layer):** the highlighter swipe, the wavy review-underline, the hand-drawn circle, and the ↳ / ↖ arrows that point from a margin scrawl to the text are themselves a kind of iconography — the visual language of a marked-up document. They are made with CSS (gradients, borders, text), never imagery. See Visual Foundations · Annotation layer.
- **The seal** (`assets/seal.svg`) is the hero mark — a circular rubber stamp. The **wordmark** (`assets/wordmark.svg`) is the lockup. Both are built from type, not illustration.
- **No emoji**, ever (see Content Fundamentals).
- **When a true UI icon is unavoidable** (e.g. a menu toggle, a chevron, an external-link mark in the website chrome), use **Lucide** (https://lucide.dev) via CDN — its thin, even, slightly mechanical stroke reads as "technical drawing / official form" and sits comfortably beside mono type. Keep strokes at 1.5–1.75px, color `currentColor` in ink or ember. **This is a substitution** — the source repo ships no icons — and is flagged as such. Prefer typographic marks wherever possible; use Lucide only for functional chrome.
- **Do not** introduce rounded, friendly, multicolor, or filled icon sets — they break the dry institutional register.

### Assets on file (`/assets`)
- `seal.svg` — the Bureau of Radical Compliance circular seal (rubber-stamp red).
- `wordmark.svg` — "THE *Un*principles" lockup with tagline.
- *(Photography is intentionally not bundled — supply warm, dusty, faded playa imagery via image slots if needed.)*

---

## 6 · CONTENTS / INDEX

Root manifest of this design system:

| Path | What it is |
|---|---|
| `README.md` | This file — context, content & visual foundations, iconography, index. |
| `colors_and_type.css` | The single source of truth for color tokens, type families, the semantic type scale, spacing, radii, and the letterpress elevation system. Import this everywhere. |
| `SKILL.md` | Agent-Skill wrapper so this system can be used as a downloadable skill. |
| `assets/` | Brand marks — `seal.svg`, `wordmark.svg`. |
| `preview/` | Small specimen cards that populate the **Design System** tab (type, color, spacing, stamps, components). Not for production — these are documentation. |
| `ui_kits/website/` | The core product: a hi-fi, click-through recreation of the **manifesto website**. See its own `README.md`. Start at `ui_kits/website/index.html`. |

### Fonts
All three families load from **Google Fonts** via `@import` in `colors_and_type.css` (Libre Caslon Display, Libre Caslon Text, JetBrains Mono, Saira Stencil One). **No TTFs are bundled** — if you need an offline build, download these four families into `/fonts` and swap the `@import` for `@font-face`. ⚠️ *Flagging:* the source repo shipped no fonts, so these are **deliberate brand choices**, not recovered originals.

---

## 7 · Caveats & how to help

- The source was **content-only** — the entire visual identity is an original interpretation of the text's tone. If you (the user) have a different mental picture, that's the most valuable thing to tell me.
- Fonts and the Lucide icon fallback are **substitutions**, flagged above.
- No real photography is included; the system is designed to stand without it.

*This document is binding, except where it is inconvenient, aspirational, under review, or being read by someone who disagrees.*
