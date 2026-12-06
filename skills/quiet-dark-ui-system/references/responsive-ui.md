# Responsive and Adaptive UI

## Contents

- [Goal](#goal)
- [Mobile-first layout rules](#mobile-first-layout-rules)
- [Viewport and device behavior](#viewport-and-device-behavior)
- [Responsive patterns](#responsive-patterns)
- [Input and interaction](#input-and-interaction)
- [Cross-browser and cross-platform behavior](#cross-browser-and-cross-platform-behavior)
- [Inspection matrix](#inspection-matrix)

## Goal

Make one web interface adapt to the available viewport, content, input method, and user preferences. Responsive behavior is about layout and interaction adapting continuously; it is not a set of fixed “phone/tablet/desktop” screenshots. Do not claim universal perfection. Build for robust reflow, preserve content and functionality, and disclose what was actually checked.

## Mobile-first layout rules

- Start with a readable single-column flow at a 320 CSS pixel viewport. Add columns only when the content has room to remain readable.
- Use breakpoints when the content becomes cramped or a component changes structure. The following are starting points, not device targets:
  - `40rem` / 640px: navigation and simple card grids may begin to expand.
  - `48rem` / 768px: tablet/compact window composition.
  - `64rem` / 1024px: multi-column dashboard or sidebar layouts.
  - `80rem` / 1280px: wider desktop content and denser data layouts.
- Use percentages, `min()`, `max()`, `clamp()`, grid and flex. Use `minmax(0, 1fr)` in grids and `min-width: 0` on flexible children to prevent long text from forcing overflow.
- Give reading content a bounded line length. Let long headings wrap; do not shrink type until it is unreadable.
- Use fluid type with a bounded `clamp()` range, for example `font-size: clamp(2rem, 1.2rem + 2.4vw, 3rem)`. Do not use raw viewport units alone for text because they can undermine user zoom and text resizing.
- Prefer intrinsic sizing and content-driven height. Avoid fixed heights for cards, navigation, dialogs, and text sections unless the interaction genuinely requires them.
- Allow buttons to wrap or stack when necessary. Keep action hierarchy clear after the layout changes.
- Use logical CSS properties (`margin-inline`, `padding-inline`, `inset-inline`, `text-align: start`) so layouts can support right-to-left content.

## Viewport and device behavior

- Ensure the app has the standard viewport declaration: `<meta name="viewport" content="width=device-width, initial-scale=1">`. Never set `user-scalable=no` or a restrictive `maximum-scale`.
- Mobile browser chrome changes the visible height. For full-height panels, provide a fallback and then use dynamic viewport units, such as `min-height: 100vh; min-height: 100dvh;`, when supported.
- For edge-to-edge or fixed bottom controls, account for display cutouts and home indicators with `env(safe-area-inset-*)`. Keep primary content and controls inside the safe area.
- Do not assume a device is touch or desktop from its user-agent string. Use responsive CSS and capability queries such as `hover`, `pointer`, and `prefers-reduced-motion` only when behavior should actually differ.
- Keep core actions usable in portrait and landscape. Do not lock orientation for ordinary websites.
- Let users zoom and increase text size. Check that controls and navigation grow or wrap instead of overlapping.
- Responsive images should use the existing project's image pipeline. Preserve aspect ratio, provide sensible crop behavior, and avoid downloading desktop-sized images unnecessarily where responsive sources are available.
- Avoid fixed/sticky UI that covers content when the virtual keyboard opens. Test forms near the bottom of the viewport when possible.

## Responsive patterns

### Navigation

Keep desktop navigation simple. On narrow screens, use a clearly labelled menu button and a keyboard-operable menu. Do not hide essential navigation or the primary action without a discoverable replacement. A menu should close with Escape and return focus to its trigger.

### Card grids

Use an auto-fit or breakpoint-driven grid with a minimum card width that suits the content. Cards should become full-width in narrow layouts. Avoid compressing three or four cards into unreadable narrow columns.

### Dashboard shell

A sidebar may become a drawer or a compact navigation rail at narrow widths. Keep the page title and key action visible. Charts and KPI blocks should reflow, not be clipped. Preserve the order that supports the user's task.

### Tables and dense data

First remove nonessential columns, permit wrapping where it preserves meaning, or convert rows into stacked summaries on narrow screens. If two-dimensional comparison is essential, place the table in a labelled local scroll region with a visible affordance; do not create page-wide horizontal scrolling.

### Dialogs and popovers

Use a bounded width and a height that can scroll within the visual viewport. On phones, consider a near-full-width dialog or bottom sheet while keeping close and primary controls reachable. Handle safe areas and keyboard focus.

### Forms

Use full-width fields on narrow screens. Keep labels, validation, and help text with their fields. Avoid multi-column forms unless the fields are short and the relationship remains clear. Do not place a fixed submit bar over the keyboard or content without accounting for it.

## Input and interaction

- No essential action may require hover. Provide a persistent or tap-accessible alternative for hover-only information.
- Make common touch controls generously sized; target at least 44 by 44 CSS pixels where practical. Keep enough space between adjacent controls to prevent accidental activation. For conformance, check the applicable WCAG 2.2 target-size criteria and exceptions rather than treating a preferred size as a universal requirement.
- Keep keyboard access and visible focus across every breakpoint. Responsive navigation must preserve a logical focus order.
- Avoid interaction changes that rely on color alone. Make active, selected, and error states distinct in text, shape, or icon as well.
- For drag-only interactions, provide buttons or keyboard-operable alternatives.

## Cross-browser and cross-platform behavior

- Use progressive enhancement: the page should remain readable and usable if a visual enhancement or newer CSS feature is unsupported.
- Prefer standard HTML and CSS over device-specific hacks. Use feature detection rather than browser-name branching.
- Avoid relying on native form-control colors that conflict with the dark surfaces; style controls while preserving native semantics, focus, and usability.
- Check system preferences where relevant: reduced motion, increased contrast/forced colors, dark theme, and text scaling. Do not override a preference without a clear product reason.
- Choose fonts with fallbacks that cover the languages used. Test mixed-script content, long names, translated copy, and user-generated text.
- Use browser-supported CSS with graceful fallbacks. For viewport-height panels, keep a `100vh` fallback before `100dvh`. Do not make core layout depend on experimental APIs.

## Inspection matrix

When a browser preview is available, inspect the layouts most likely to reveal breakage. These widths are useful samples, not a guarantee of all devices:

| View | Suggested viewport | Inspect |
|---|---:|---|
| Small phone | 320 × 640 CSS px | Reflow, minimum content width, dense controls |
| Typical phone | 390 × 844 CSS px | Main mobile hierarchy and touch targets |
| Large phone | 430 × 932 CSS px | Whether layouts expand naturally rather than stretch awkwardly |
| Tablet / compact window | 768 × 1024 CSS px | Navigation transition and column density |
| Laptop | 1280 × 800 CSS px | Main desktop layout and vertical clipping |
| Wide desktop | 1440 × 900 CSS px or wider | Max-width, reading line length, unused whitespace |
| Zoom / enlarged text | 200% text zoom or equivalent | Overlap, lost controls, clipped copy |
| Alternate input | Keyboard and touch when available | Focus order, hover dependency, hit targets |

Also inspect portrait and landscape for full-height screens, menus, dialogs, and forms. Check at least the main landing/page state and any important open interaction. If there is no browser preview, do not fabricate results; review the implementation and report that visual inspection remains outstanding.

## Acceptance criteria

- No page-level horizontal scrolling at 320 CSS pixels for ordinary vertical content.
- At 200% text size or browser zoom, no essential text or controls overlap or disappear.
- The user can reach every key action with keyboard, touch, and pointer input as applicable.
- Menus, dialogs, forms, tables, and fixed controls remain usable in narrow and short viewports.
- Layout changes preserve content order and task priority.
- Motion preferences and safe areas are respected where relevant.
- Browser/viewport coverage is reported accurately and never overstated.

## Further reading

- [WCAG 2.2, Success Criterion 1.4.10: Reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html)
- [WCAG 2.2, Success Criterion 2.5.8: Target Size (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html)
- [MDN: Responsive design](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design)
- [MDN: The viewport meta element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta/name/viewport)
- [MDN: Dynamic viewport units](https://developer.mozilla.org/en-US/docs/Web/CSS/length#relative_length_units_based_on_viewport)
- [MDN: Reduced motion media query](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion)
- [MDN: Safe-area environment variables](https://developer.mozilla.org/en-US/docs/Web/CSS/env)
