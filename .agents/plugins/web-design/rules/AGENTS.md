# Web Design & Interface Polish Rules

## 1. Unified Interface Philosophy
- Treat layout, typography, surface color, and motion as one connected system.
- Spacing and positioning carry hierarchy before a word is read; typography ensures clarity; polish delivers deliberate intent.

## 2. Mobile-First (390px Baseline)
- Design and audit for small viewports first (`375px` to `430px`, baseline `390px`).
- Minimum touch target for interactive elements: `44px × 44px`.
- Prevent horizontal scrollbars, text clipping, and dead vertical padding.
- Keep primary CTA buttons full-width or prominent on mobile with comfortable thumb reach.

## 3. Typography & Hierarchy
- Respect established project font families and avoid introducing mismatched secondary typefaces.
- Headings must wrap cleanly using `text-wrap: balance;` where supported.
- Body paragraphs should maintain `max-width: 60ch` to `65ch` for reading comfort.

## 4. Surfaces & Motion
- Use deliberate surface elevations (subtle layered shadows, 1px borders) rather than harsh outlines.
- Keep hover, focus-visible, and active states distinct and accessible for keyboard navigation.
