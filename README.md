# zainul.md — single-file black edition

`zainul.md` is the complete "Working Notes" folio as **one self-contained file**, in a black theme.
Despite the `.md` extension it is a full HTML document (~790 KB):

- inline CSS (design tokens, layout, reveal/motion, responsive rules)
- 7 self-hosted woff2 fonts (base64) + 4:5 B/W portrait (base64 JPEG) + data-URI favicon
- inline vanilla JS (IST clock, reading progress, reveal-on-scroll, TOC spy)
- zero external requests — works offline straight from `file://`

`zainul.html` is a byte-identical twin for previewers and hosts that choose MIME type by
extension. For Netlify, copy it as `index.html` and deploy the folder (`netlify deploy --prod --dir .`).

## What changed from the cream folio (`../zainul-folio`)

- Paper `#f2ede2` → near-black `#0e0d0c`; ink `#16130f` → warm ivory `#f2ede2`;
  accent `#d63a18` → `#ff5a36` (`#c2340f` on light surfaces).
- § 06 Contact is inverted the other way now: a light paper section with dark text and a
  dark colophon wordmark with deep vermilion italic, closing the black page.
- Ticker becomes a light "paper ribbon" at the top; buttons, brand mark, status pill and
  ledger-row hover flip to their light-on-dark equivalents.
- Figures: pipeline (2.1) and gauge (2.2) recoloured for the dark panels; the EvalMatrics
  sheet (2.3) deliberately stays a light paper report sitting on the dark desk.
- Content, copy, links, layout and JS are otherwise identical to `zainul-folio` (black theme only).
