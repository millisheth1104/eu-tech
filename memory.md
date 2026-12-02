# Project memory – EÜ TECH authenticity landing page

## Knowledge base
- Brand: EÜ TECH, Germany, car parts. Tagline "Deutsche Präzision" (box mockup: "Powering German Precision").
- Colors: black #000, white #fff, red #d72a12, amber #f5a300 (logo stripes). Dark, premium, black-and-white photography.
- Logo source: `EU Tech Logo PPT.pdf` (designed by The Pure Studio). Extracted to `assets/` (logo-full.png, logo-mark.png: white on transparent, for dark backgrounds; hero.jpg).
- Language: English.
- Purpose: page opened by scanning QR on product → "Genuine product, authentic & verified".

## Work done
- `index.html`: single-file landing page. Reads `?sn=` / `?id=` from QR URL to show serial.

## Open items
- Real company address/contact (placeholder email info@eutech.example).
- Real verification needs a backend/serial database; page is currently static.
- Hosting + QR generation per unit.

## Build log
- 2026-12-02: Read PDF, extracted logo/hero, built index.html + this file.
- 2026-12-02: v2 redesign – light theme (paper #f3f1ec, black ink), slanted italic wide type (Archivo), certificate card, photo band, steps, promise, report block, black footer. Added assets/logo-dark.png (black logo for light bg). v3: added rotating "Genuine · Verified" seal on certificate, scrolling brand ticker, FAQ accordion, faint slanted-line background, footer links. User feedback: v1 looked AI-generated/dark; wants light + more refined.
