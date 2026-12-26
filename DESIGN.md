# DESIGN.md — kellyangyang.com

Reference-first design system (skill: design-md-sites, kellyOS).
Chosen concept 2026-12-26: **Hanabanasai structure, yellow × blue** —
adapted from the user's own earlier event page
(cp.mistore.jp/common/event_calendar/hanabanasai/201902.html):
white base, vivid full-bleed colour bands, large whitespace,
centred bold Japanese headings, alternating white / pale sections,
flat buttons, small radius, no shadow, hamburger nav.
Content and images of the reference are not copied.
Rejected for now: (B) editorial grid / iro blocks (previous version,
in git history), (C) dark 3D-scroll hero — kept for reversal.
Note portfolio merge is a separate proposal (A/B/C) awaiting choice;
not deployed here.

## Tokens (2027 theme: yellow × blue)
- Yellow: #FFD400 (bands, buttons) / Pale yellow: #FFF6D6 (alt sections)
- Blue: #0047AB (headings accents, footer, black-button equivalent)
  / Deep blue: #002E6E
- Ink: #111111 / Paper: #FFFFFF / Grey text: #555555 / Line: #E5E5E5
- Type: system sans (Hiragino / Noto Sans JP); display headings bold,
  centred, letter-spacing .08em; labels mono 11px uppercase
- Space: sections 80–120px vertical; container 1040px
- Radius: 4px. Shadow: none.
- Motion: transform/opacity only, 160–240ms; reduced-motion off.

## Banned
Generic gradients, emoji icons, left accent bars on cards,
drop-shadow cards, external scripts/fonts (self-contained).

## Private tools
Never name, link, or hint at password-gated tools in public pages.
