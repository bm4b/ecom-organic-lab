---
name: interface-review
description: >-
  Review and refine UI as one unified system across Accessibility, Layout, Writing,
  Typography, and UI Polish (surfaces, animations, icons, performance). Use when
  auditing, optimizing, or reviewing any web interface or component.
---

# Review the interface as one system

Position and spacing carry hierarchy before a word is read, the words themselves do the explaining, type makes them legible, and polish makes the result feel deliberate rather than assembled.

## Review Order
1. **Accessibility** — Native `<button>` / `<a href>` first; visible `:focus-visible` rings; full keyboard support (Escape, roving tabindex + arrow keys on composite widgets); trap & restore focus on modals (`overscroll-behavior: contain`); comfortable hit areas; `<label for>` + `autocomplete` + `type`/`inputmode` on every control; `aria-label` on icon-only controls (`aria-hidden="true"` on decorative icons); `prefers-reduced-motion` opt-in motion.
2. **Layout** — Group with negative space before lines; distinct interactive controls; align to shared edges (`padding-inline-*` / `margin-inline-*`); order by importance; breathing room between targets; break where content stops fitting; plan for text growth without clipping.
3. **Writing** — One consistent voice; plain, brief words; verb-first buttons; self-describing links; one capitalization policy (prefer sentence case); helpful inline errors next to failing fields (don't disable submit before validation); forward-pointing empty states.
4. **Typography** — Restraint in fonts, weights, and sizes; descending heading levels; unitless line-height (`~1.1` headings, `1.5–1.6` body); cap measure (`60–75ch`); `text-wrap: balance` on headings and `text-wrap: pretty` on descriptions; `tabular-nums` on changing counters; minimum `16px` input font-size on mobile (`< 640px`).
5. **UI Polish** — Concentric border radii (`outerRadius = innerRadius + padding`); optical alignment (play triangle `+2px` horizontal offset, slightly tighter icon-side button padding); shadows for elevation and borders for structure; `1px` neutral image outlines (`oklch(0 0 0 / 0.1)` light, `oklch(1 0 0 / 0.1)` dark); interruptible CSS transitions (`ease-out`); never use `transition: all` or `will-change: all`; subtle `scale(0.96)` press feedback; match icon stroke weight to adjacent text; single `currentColor` SVGs.

## Output & Execution Rules
- Match the project's existing styling system and design tokens; never introduce a second styling framework.
- Resolve scope and mode (`quick` max 5 findings, `full` max 15 findings).
- Cite exact `path:line` evidence for every finding and verify live rendered/HTTP behavior after edits.
- Keep reviews read-only unless edits are explicitly requested; consolidate findings into one prioritized verdict (`Approve`, `Needs changes`, or `Block`).
