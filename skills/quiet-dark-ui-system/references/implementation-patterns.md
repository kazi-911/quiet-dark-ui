# Implementation Patterns

## Contents

- [CSS token foundation](#css-token-foundation)
- [Surface and control patterns](#surface-and-control-patterns)
- [Responsive layout pattern](#responsive-layout-pattern)
- [Component state matrix](#component-state-matrix)
- [Implementation workflow](#implementation-workflow)

## CSS token foundation

Start with the existing project's token conventions. If the project has no design tokens, use a small foundation like this and adjust it to the codebase:

```css
:root {
  color-scheme: dark;
  --ui-canvas: #09090b;
  --ui-surface: #18181b;
  --ui-surface-raised: #202024;
  --ui-surface-hover: #27272a;
  --ui-border: #323238;
  --ui-border-strong: #45454d;
  --ui-text: #f4f4f5;
  --ui-text-secondary: #a1a1aa;
  --ui-text-muted: #71717a;
  --ui-accent: #00c995;
  --ui-accent-hover: #00b889;
  --ui-info: #14b8e6;
  --ui-warning: #f5b400;
  --ui-danger: #f87171;
  --ui-radius-control: 12px;
  --ui-radius-card: 24px;
  --ui-radius-dialog: 28px;
  --ui-space-1: 4px;
  --ui-space-2: 8px;
  --ui-space-3: 12px;
  --ui-space-4: 16px;
  --ui-space-5: 20px;
  --ui-space-6: 24px;
  --ui-space-8: 32px;
  --ui-space-10: 40px;
  --ui-content-max: 1200px;
  --ui-focus-ring: 0 0 0 2px var(--ui-canvas), 0 0 0 4px var(--ui-accent);
  --ui-font: Inter, Vazirmatn, system-ui, sans-serif;
}

html {
  color-scheme: dark;
  background: var(--ui-canvas);
  color: var(--ui-text);
  font-family: var(--ui-font);
}

body {
  min-width: 320px;
  margin: 0;
  background: var(--ui-canvas);
  line-height: 1.55;
}

:focus-visible {
  outline: none;
  box-shadow: var(--ui-focus-ring);
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    scroll-behavior: auto !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

## Surface and control patterns

```css
.ui-card {
  border: 1px solid var(--ui-border);
  border-radius: var(--ui-radius-card);
  background: var(--ui-surface);
  padding: clamp(18px, 2.5vw, 28px);
}

.ui-button-primary {
  min-height: 44px;
  border: 0;
  border-radius: var(--ui-radius-control);
  padding: 0 18px;
  background: var(--ui-accent);
  color: #05251d;
  font: 600 15px/1 var(--ui-font);
  cursor: pointer;
  transition: background-color 160ms ease, transform 160ms ease;
}

.ui-button-primary:hover { background: var(--ui-accent-hover); }
.ui-button-primary:active { transform: translateY(1px); }
.ui-button-primary:focus-visible { box-shadow: var(--ui-focus-ring); }
.ui-button-primary:disabled { cursor: not-allowed; opacity: 0.55; }

.ui-field {
  width: 100%;
  min-height: 46px;
  border: 1px solid var(--ui-border-strong);
  border-radius: var(--ui-radius-control);
  padding: 0 14px;
  background: var(--ui-surface-raised);
  color: var(--ui-text);
  font: inherit;
}

.ui-field::placeholder { color: var(--ui-text-muted); }
.ui-field:focus-visible { border-color: var(--ui-accent); }
.ui-field[aria-invalid="true"] { border-color: var(--ui-danger); }
```

Use these examples as patterns, not as a demand to replace a project's established CSS architecture. For utility-first projects, express the same tokens in the existing theme configuration. For component libraries, bind variants to shared tokens rather than duplicating color values.

## Responsive layout pattern

```css
.ui-page {
  width: min(100% - 40px, var(--ui-content-max));
  margin-inline: auto;
}

.ui-grid {
  display: grid;
  grid-template-columns: repeat(12, minmax(0, 1fr));
  gap: 24px;
}

@media (max-width: 1024px) {
  .ui-grid { grid-template-columns: repeat(6, minmax(0, 1fr)); gap: 20px; }
}

@media (max-width: 640px) {
  .ui-page { width: min(100% - 32px, var(--ui-content-max)); }
  .ui-grid { grid-template-columns: minmax(0, 1fr); gap: 16px; }
}
```

Use logical properties such as `margin-inline`, `padding-inline`, and `text-align: start` when the interface can be right-to-left. Avoid fixed widths for text-heavy content.

## Component state matrix

Before finishing an interactive component, identify its relevant states:

| Component | States to consider |
|---|---|
| Button | Default, hover, focus-visible, active, disabled, loading |
| Text field | Default, focus-visible, filled, invalid, disabled, read-only |
| Card link | Default, hover, focus-visible, active |
| Menu item | Default, hover, focus-visible, selected, disabled |
| Progress | Empty, partial, complete, unknown/loading |
| Status tag | Each semantic status; include label and optional symbol |
| Dialog | Open, closing, focus entry, focus return, escape dismissal |
| Page section | Loading, empty, populated, error when data-driven |

Implement only states that are meaningful for the component and product; do not invent nonfunctional states solely to fill a checklist.

## Implementation workflow

1. Locate the existing page, global styles, tokens, and reusable components.
2. Identify existing visual constraints and interaction behavior before editing.
3. Add or adapt shared tokens first; avoid introducing near-duplicate values.
4. Build the page structure with semantic HTML and responsive layout.
5. Implement states and accessible names as part of each component, not as a later patch.
6. Reuse existing icons and dependencies when available. Do not add packages for basic CSS or HTML behavior.
7. Inspect the result in the available viewport or preview when the user asks for visual verification or when that tooling is part of the task. Otherwise, describe the implementation accurately without claiming visual inspection.
8. Summarize changed files, behavior, and any unverified details.

## Fluid sizing and viewport safety

```css
:root {
  --page-gutter: clamp(16px, 4vw, 40px);
  --content-max: 1200px;
}

.page-shell {
  width: min(calc(100% - 2 * var(--page-gutter)), var(--content-max));
  margin-inline: auto;
}

.content-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 17rem), 1fr));
  gap: clamp(12px, 2vw, 24px);
}

.full-height-panel {
  min-height: 100vh;  /* fallback */
  min-height: 100dvh;
  padding-bottom: max(20px, env(safe-area-inset-bottom, 0px));
}
```

Use the supported browser matrix in the product to decide whether additional fallbacks are needed. Do not rely on device names or user-agent checks. Let content wrap naturally, and add `min-width: 0` to grid/flex children that contain long text or media.

## Accessible control states

```css
.control {
  min-height: 44px;
  border: 1px solid var(--ui-border-strong);
  border-radius: var(--ui-radius-control);
  background: var(--ui-surface-raised);
  color: var(--ui-text);
}

.control:focus-visible {
  outline: 2px solid var(--ui-accent);
  outline-offset: 3px;
}

.control[aria-invalid="true"] { border-color: var(--ui-danger); }

@media (hover: hover) and (pointer: fine) {
  .button-secondary:hover { background: var(--ui-surface-hover); }
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    scroll-behavior: auto !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

A hover query may add a visual enhancement, but the control must remain fully usable without hover. Keep actual disabled semantics in HTML or the framework component; CSS appearance alone does not disable a control.

## Responsive implementation sequence

1. Implement the content in a narrow single-column layout.
2. Add a breakpoint only when the content needs another structure or density.
3. Set a max-width for long-form content and let wide layouts use intentional columns.
4. Check long labels, translated text, user-generated content, and validation messages.
5. Reflow navigation, dialogs, tables, and fixed controls explicitly; do not assume cards alone make the page responsive.
6. Inspect actual rendered layouts when preview tools are available. See [responsive-ui.md](responsive-ui.md) for a viewport and input matrix.
