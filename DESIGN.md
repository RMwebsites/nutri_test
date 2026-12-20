---
version: alpha
name: Airbnb-design-analysis (adapted for nutri_test)
source: https://getdesign.md/airbnb/design-md
colors:
  primary: "#4E7352"        # Sage green (replaces Airbnb Rausch) — the single accent: CTAs, key highlights
  primary-active: "#3F5F43"
  primary-disabled: "#C9D9CA"
  ink: "#222222"
  body: "#3f3f3f"
  muted: "#6a6a6a"
  muted-soft: "#929292"
  hairline: "#dddddd"
  hairline-soft: "#ebebeb"
  canvas: "#ffffff"
  surface-soft: "#f7f7f7"
  surface-strong: "#f2f2f2"
  on-primary: "#ffffff"
typography:
  family: "Inter (substitute for Airbnb Cereal VF / Circular), system-ui, sans-serif"
  display: 28px / 700 (product UI); marketing hero may scale up (see notes)
  title-md: 16px / 600
  body-md: 16px / 400 / 1.5
  body-sm: 14px / 400 / 1.43
  caption: 14px / 500
  badge: 11px / 600
  button-md: 16px / 500
rounded: { xs: 4px, sm: 8px, md: 14px, lg: 20px, xl: 32px, full: 9999px }
spacing: { xs: 4px, sm: 8px, md: 12px, base: 16px, lg: 24px, xl: 32px, xxl: 48px, section: 64px }
shadow: "rgba(0,0,0,0.02) 0 0 0 1px, rgba(0,0,0,0.04) 0 2px 6px, rgba(0,0,0,0.1) 0 4px 8px"  # the only elevation tier
---

## Principles (from the Airbnb analysis)
- White canvas, near-black ink (#222), **one** accent (sage green #4E7352, replacing Airbnb Rausch — green suits nutrition) used scarcely — 90% white + ink.
- Modest type weights; photography carries visual weight.
- Soft shapes everywhere: buttons 8px, cards 14px, pills/badges/search fully rounded. No hard corners.
- One shadow tier only (above), used on hover-floated cards, the sticky booking card and floating badges.
- Ratings/stars in ink, never yellow.
- 64px section rhythm, 16–24px card gutters, max content width ~1280px.
- Footer is white like the page, 3 link columns + muted legal band.

## Components used in this site
- `button-primary` sage-green fill, white 16/500 label, 8px radius, 48px tall. Active → #3F5F43.
- `button-secondary` white, ink text, 1px ink border, 8px radius.
- `pill` nav CTA, fully rounded, sage green.
- `property-card` → service cards: photo 1:1-ish clipped at 14px, floating white badge top-left, meta lines beneath.
- `host-card` → about block: white card, 14px radius, 24px padding, avatar + name + facts.
- `reservation-card` → sticky booking card in the visit section: hairline border + shadow tier, 24px padding.

## Adaptation notes
- Font substitute chosen: **Inter** (as the analysis recommends). Use it everywhere.
- Marketing hero scales display type up to ~56px / 600 with -0.03em tracking — DESIGN.md allows changing sizes, not colours/type family.
- Layout of the hero follows a split "text left, large rounded photo right" structure (Dribbble reference: "Dr. Rowan — Nutritionist Website Template", Mehmet Kırlangıç) — structure only, no copied assets.
- Motion: calm and short. Fade + 16px rise on scroll, 600ms, ease-out cubic-bezier(.2,.7,.2,1), 80ms stagger. Hover = the one shadow tier + 2px lift. Everything off under `prefers-reduced-motion`.


## v3 (dez 2026) — current
- **Palette:** Aubergine #2A0E24 · raspberry #D1205E · white. No beige, cream or pastel backgrounds.
- **Typography:** Italiana (display) + Manrope.
- **Slogan policy:** only the client's own words from Instagram. None on Instagram → factual headline "Saúde da mulher & nutrição desportiva" (from her bio).
- Section titles are plain labels (Áreas, Como funciona, Horário & morada) — no invented taglines.
- Motion unchanged: calm GSAP reveals, no bounce/spin, off under reduced motion (`?motion` to preview).

## v4 (20 dez 2026) — Instagram colours, current
- **Palette (from @samlanutri):** olive #404F24 / deep olive #2E3A18 (her post typography and border) · tulip raspberry #D1205E / #FF5C93 (the 🌷 in her bio) · white. Replaces aubergine.
- Typography, layout and slogan policy unchanged from v3.
- **SEO (googleopt):** canonical, Open Graph complete, JSON-LD (only confirmed facts), `sitemap.xml`, `robots.txt`, width/height on every image. `noindex` is ON while the client hasn't approved the prototype — remove it at launch.
- **60fps:** no backdrop blur on sticky/fixed bars; the inline IntersectionObserver reveals already animate transform/opacity only.
