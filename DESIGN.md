# DESIGN.md — kellyangyang.com

Reference-first design system (skill: design-md-sites, kellyOS).
Chosen concept 2026-12-26: **Editorial grid with iro colour blocks**.
Rejected for now: (B) dark 3D-scroll hero, (C) paper/ticket collage —
kept documented here for reversal.

## Tokens
- Ink: #141310 / Paper: #FAF7F0 (light), #101010 / #F2EFE6 (dark)
- Iro accents (traditional Japanese colours, from IRO app):
  紅 #D7003A, 山吹 #E6B422, 緑 #007B43, 藍 #1E50A2, 紫 #7058A3
- Type: system sans; display tight (-0.03em), mono for labels
  (10-11px, 0.16em tracking, uppercase)
- Space scale: 4/8/12/20/32/56/88. Radius: 2px (blocks), 14px (cards)
- Motion: transform/opacity only, 160-240ms, cubic-bezier(.22,1,.36,1);
  prefers-reduced-motion disables all.

## Banned
Generic purple/blue gradients, emoji icons, left accent bars on cards,
centred stock hero, drop-shadow-heavy cards, external scripts/fonts
(site is self-contained; apps keep their existing auth scripts).

## Private tools
Never name, link, or hint at password-gated tools in public pages.
