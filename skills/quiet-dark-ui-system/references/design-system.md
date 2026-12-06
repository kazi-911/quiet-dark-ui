# Design System Reference

## Contents

- [Design intent](#design-intent)
- [Color tokens](#color-tokens)
- [Typography](#typography)
- [Spacing and geometry](#spacing-and-geometry)
- [Layout](#layout)
- [Components](#components)
- [Responsive behavior](#responsive-behavior)
- [Motion and feedback](#motion-and-feedback)
- [Accessibility](#accessibility)
- [Interface writing](#interface-writing)
- [Review checklist](#review-checklist)

## Design intent

Build a quiet, capable interface that feels dark without feeling heavy. The reference image uses a near-black page, one charcoal task card, a thin neutral border, white and gray type, rounded controls, and a teal progress indicator. Use this contrast and restraint as the core language; adapt the composition to the actual website rather than copying the card literally.

The system should help users scan, understand status, and act. Decoration must not compete with content.

## Color tokens

| Token | Default | Use |
|---|---|---|
| `--ui-canvas` | `#09090B` | Page background |
| `--ui-surface` | `#18181B` | Standard card or panel |
| `--ui-surface-raised` | `#202024` | Menus, overlays, emphasized controls |
| `--ui-surface-hover` | `#27272A` | Hovered surface |
| `--ui-border` | `#323238` | Quiet dividers and borders |
| `--ui-border-strong` | `#45454D` | Inputs and selected controls |
| `--ui-text` | `#F4F4F5` | Primary text |
| `--ui-text-secondary` | `#A1A1AA` | Secondary labels and body text |
| `--ui-text-muted` | `#71717A` | Tertiary metadata only |
| `--ui-accent` | `#00C995` | Primary action, selected state, progress |
| `--ui-accent-hover` | `#00B889` | Accent hover |
| `--ui-info` | `#14B8E6` | Informational state |
| `--ui-warning` | `#F5B400` | In-progress or attention state |
| `--ui-danger` | `#F87171` | Error or destructive action |
| `--ui-success-soft` | `#12372F` | Soft success background |
| `--ui-info-soft` | `#102E39` | Soft information background |
| `--ui-warning-soft` | `#382B12` | Soft warning background |
| `--ui-danger-soft` | `#3A1D22` | Soft error background |

### Color use

- Keep text contrast strong; muted text is for metadata, never essential instructions.
- Use one dominant accent per view. Do not color every link, button, icon, and border teal.
- Pair each status color with a text label or icon.
- Avoid pure black and broad neon glows. Do not introduce gradients unless the supplied brand or reference calls for them.
- Check contrast for actual text sizes and font weights. Adjust a token if it does not remain readable in context.

## Typography

- Use `Inter` for Latin UI when available and `Vazirmatn` or the project’s established legible Persian font for Persian UI. Fall back to the system sans-serif stack.
- Use no more than two type families in one product.
- Suggested scale: page title 36–48px / 650–750; section heading 24–30px / 600–700; card title 18–22px / 600–650; body 15–17px / 400–450; control label 14–15px / 500–600; metadata 12–13px / 400–500.
- Use a body line-height near 1.5–1.6 and tighter heading line-height near 1.1–1.25.
- On small screens, reduce page titles to roughly 30–36px before reducing body text.
- Avoid very thin weights on dark backgrounds. Avoid uppercase for long labels or paragraphs.
- For right-to-left content, set direction intentionally; isolate URLs, email addresses, code, and mixed-direction values where needed.

## Spacing and geometry

Use a 4px base spacing scale: `4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80px`.

- Card padding: 24–28px on desktop; 18–20px on mobile.
- Section gaps: 48–72px on desktop; 32–48px on mobile.
- Heading-to-description gap: 8–12px.
- Label-to-control gap: 8–12px.
- Keep reading columns near 70–80 characters per line.
- Use 10–12px radii for compact labels, 12–14px for controls, 20–24px for cards, 24–28px for dialogs, and full pills only for compact tags.
- Use 1px borders with low contrast. Reserve stronger borders for focus, selected, or input states.
- Use soft, low-contrast shadows only to establish layering; do not make shadows the primary separator.

## Layout

- Center content in a max-width container near 1120–1200px unless the project already defines a different grid.
- Use a 12-column desktop grid when the content benefits from it; collapse to one column on narrow screens.
- Establish hierarchy with alignment, width, spacing, and typography before adding cards.
- Use a card only when it groups a meaningful unit of content or action.
- Keep the header around 64–76px tall. Keep primary navigation concise and preserve access to the main action on mobile.
- Hero sections should have one clear title, a short supporting description, and at most two actions.
- Keep footer content secondary, readable, and easy to scan.

## Components

### Cards

Use a charcoal surface, 1px quiet border, 20–24px radius, and consistent padding. Organize complex cards into a heading area, main content, and optional metadata or footer. Use a subtle hover surface only when the whole card is interactive. Make clickable cards keyboard-operable and provide a visible focus state.

### Buttons

- Primary: teal background, readable contrasting label, 44–48px minimum height, 12px radius, 600 weight.
- Secondary: raised charcoal or transparent background, visible border, primary text.
- Tertiary: text-only; brighten on hover.
- Destructive: reserve red for consequential actions; provide confirmation when appropriate.
- Keep icon-label spacing near 8px and target size at least 44×44px.
- Include disabled, loading, and focus states. Do not rely on opacity alone to signal disabled status.

### Forms

Use 44–48px controls with a visible label outside the field. Placeholder text is supplementary, not a label. Use a dark raised surface or canvas fill, quiet border, and a clear 2px focus ring. Place concise error text next to the relevant field and connect it programmatically. Keep success, save, and loading feedback near the form that caused it.

### Status tags and priority

Use short labels with soft tinted backgrounds and readable foregrounds. Examples: “In progress,” “Complete,” “Needs review.” Keep status text explicit; do not use color alone.

### Progress and checklist

Use an 8–10px progress track, dark neutral background, and teal fill. Show counts or a percentage as text. Use a check symbol and label for completed items; use an empty circle and readable label for incomplete items. Use a thin connector only when the sequence matters.

### Avatars and people

Use 32–40px circular avatars. Use initials as a fallback for missing or poor-quality images. Show names when they improve identification; give icon-only or image-only controls accessible names.

### Menus and dialogs

Use a raised surface, quiet border, 14–18px menu radius, and restrained shadow. Dialogs need a clear title, a close or escape path, and an obvious primary action. Return keyboard focus to the trigger after dismissal. On mobile, keep dialogs within the viewport and controls reachable by touch.

### Icons

Use a consistent simple line style at 16, 20, or 24px with consistent stroke weight. Do not use an unlabeled icon for an ambiguous action. Add an accessible name and, where useful, a tooltip.

## Responsive behavior

- **Up to 640px:** one-column flow, 16–20px page gutters, full-width cards, compact but readable spacing, touch targets of at least 44px.
- **641–1024px:** one or two columns based on content; reduce large gaps moderately.
- **From 1025px:** use the project’s desktop grid and a bounded content width.
- Reflow controls and navigation for touch; do not merely shrink the desktop layout.
- Prevent horizontal page overflow at 320px width. Handle wide tables inside a local scroll region rather than making the entire page overflow.
- Ensure images, long text, charts, menus, and dialogs remain usable at each width.

For implementation details on fluid sizing, browser viewport behavior, device capabilities, layout patterns, and the inspection matrix, read [responsive-ui.md](responsive-ui.md).

## Motion and feedback

- Use short transitions around 150–220ms for hover, focus, menu opening, and small state changes.
- Use motion to communicate a state change, not as constant decoration.
- Provide a calm loading indicator or skeleton for delayed content.
- Make success messages specific and errors actionable.
- Respect `prefers-reduced-motion` and avoid nonessential looping, bouncing, parallax, or large-scale movement.

## Accessibility

- Target at least 4.5:1 contrast for normal text and 3:1 for large text and meaningful UI boundaries where applicable.
- Keep keyboard focus clearly visible and preserve logical tab order.
- Use semantic buttons, links, headings, lists, and form labels.
- Give icon-only controls accessible names. Hide purely decorative icons from assistive technology.
- Never communicate status using color alone.
- Provide useful alternative text for meaningful images.
- Link validation errors to their fields and announce asynchronous feedback appropriately.
- Respect zoom, text resizing, reduced motion, and right-to-left reading order.

## Interface writing

Use concise, direct language. Start action labels with verbs: “View project,” “Save changes,” “Continue.” Explain what failed and how to recover instead of showing a generic error. Keep dates, units, currency, capitalization, and punctuation consistent. For mixed-direction text, preserve reading order and isolate embedded Latin values where necessary.

## Review checklist

- Does each screen have an obvious heading and primary action?
- Are colors, spacing, type, radii, and borders consistent?
- Is secondary copy readable on the actual dark surface?
- Are hover, focus, active, disabled, loading, empty, success, and error states covered where relevant?
- Does the page reflow at mobile, tablet, and desktop sizes without horizontal page overflow?
- Can all actions be completed with a keyboard and touch?
- Is meaning preserved without color alone?
- Are motion and directionality handled accessibly?
- Does the final result follow the project’s existing structure and preserve its real content?
