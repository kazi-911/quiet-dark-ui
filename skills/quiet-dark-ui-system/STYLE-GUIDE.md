# Quiet Dark Website Style Guide

## Visual direction

A calm, polished dark interface built from a near-black canvas, layered charcoal surfaces, subtle borders, crisp type, rounded geometry, and purposeful teal accents. Treat the reference image as a visual direction, not a component layout to copy literally. Preserve any stronger existing brand or explicit user request.

## Core foundations

| Role | Default |
|---|---:|
| Canvas | `#09090B` |
| Surface | `#18181B` |
| Raised surface | `#202024` |
| Border | `#323238` |
| Strong border | `#45454D` |
| Primary text | `#F4F4F5` |
| Secondary text | `#A1A1AA` |
| Muted metadata | `#71717A` |
| Teal accent | `#00C995` |
| Information | `#14B8E6` |
| Warning | `#F5B400` |
| Error | `#F87171` |

Use teal for progress, selection, and a main action. Use semantic colors only for meaningful states and pair them with text or an icon. Keep muted text away from essential instructions.

## Type, space, and shape

Use the project's established font where one exists. Otherwise use Inter for Latin UI and a readable script font for other languages, with system fallbacks. Keep type to two families maximum. Suggested roles: page title 36–48px, section heading 24–30px, card title 18–22px, body 15–17px, control label 14–15px, metadata 12–13px. Keep body line-height near 1.55.

Use a 4px spacing scale: `4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80px`. Use 12–14px control radii, 20–24px card radii, and 24–28px dialog radii. Prefer whitespace and quiet borders to heavy shadows.

## Components and composition

- Cards group meaningful content; they are not decoration.
- Give each section a clear heading and one obvious primary action.
- Buttons have visible hover, focus, active, disabled, and loading states where relevant.
- Form labels stay visible; errors explain a correction and are connected to the field.
- Progress includes a count or percentage. Status uses both semantic color and a readable label.
- Menus and dialogs work by keyboard and touch, support dismissal, and return focus.
- Keep content around 1120–1200px wide on desktop when appropriate; do not constrain every product to the same grid.

## Responsive behavior

Design mobile-first and add layout changes where the content needs them, not for named devices. Use fluid sizing, wrapping, `minmax(0, 1fr)`, bounded `clamp()` values, and intrinsic heights. Reflow to one column when needed. Preserve content order and functionality. Keep controls touch-friendly, do not depend on hover, and prevent page-level horizontal overflow at 320 CSS pixels. Respect browser zoom, text resizing, safe areas, orientation, and reduced-motion preferences. See [responsive-ui.md](references/responsive-ui.md) for the full guidance and inspection matrix.

## Accessibility and interaction

Aim for WCAG 2.2 AA contrast; retain visible keyboard focus, semantic HTML, logical tab order, labels, accessible names, and alternatives to color-only status. Keep motion short and purposeful and respect `prefers-reduced-motion`. Test the actual rendered page when preview tools are available; report only the browser and viewport coverage actually checked.

## Interface language

Use concise, direct labels that start with verbs. Explain what failed and how to recover. Keep dates, units, currency, capitalization, and punctuation consistent. Set text direction deliberately and isolate URLs, code, and mixed-direction values where needed.
