---
name: quiet-dark-ui-system
description: Design, implement, and improve polished, responsive dark web interfaces using a restrained charcoal visual system, crisp typography, subtle borders, rounded surfaces, and purposeful teal accents. Use for new or existing landing pages, dashboards, portfolios, settings, forms, navigation, cards, and component systems; for translating UI references into code; and for auditing responsive behavior, accessibility, and cross-browser consistency.
---

# Quiet Dark UI System

Create a cohesive dark web interface that feels calm, precise, and useful. The visual foundation is near-black canvas, layered charcoal surfaces, quiet borders, readable neutral text, rounded geometry, and small, meaningful areas of teal or semantic status color. Treat the supplied image as a visual direction, not a layout template.

## Operating principles

1. **Inspect first.** Identify the framework, package manager, routing, styling system, design tokens, component library, current page, and existing behavior. Keep the project's conventions and dependencies unless the user asks for a change.
2. **Understand the experience.** Identify the user, page purpose, content hierarchy, primary action, meaningful states, language and text direction, and target platforms. Ask only for information that blocks a sound implementation; otherwise make an explicit, reversible assumption.
3. **Respect the product.** Apply the visual system as a starting point. Keep any stronger existing brand, user-provided reference, or explicit request in control. Do not force dark colors onto a requested light interface.
4. **Design mobile-first and fluidly.** Make the content work at narrow widths first, then expand it. Choose breakpoints when the content needs a layout change, not to target named devices.
5. **Build systematically.** Reuse project tokens and components. If absent, introduce a small token layer and shared patterns before adding page-specific styling.
6. **Implement real interaction states.** For each interactive element, support its relevant default, hover, focus, active, disabled, loading, empty, success, and error states. Do not deliver a static mockup when the task requires a working interface.
7. **Check the result honestly.** When a preview/browser is available, inspect representative narrow and wide layouts and correct visible issues. Do not claim testing, browser coverage, or accessibility conformance that was not actually checked.
8. **Finish with a useful handoff.** Summarize changed files, behavior, responsive decisions, what you verified, and any unverified edge cases.

## Non-negotiable quality rules

- Never create page-level horizontal overflow at 320 CSS pixels. Preserve information and functionality at narrow widths; allow local two-dimensional scrolling only for content whose meaning requires it, such as a data table.
- Do not use fixed widths or heights for content containers when text may grow. Prefer fluid sizing, `minmax(0, 1fr)`, sensible `min-width: 0`, `max-width`, `clamp()`, and content-driven wrapping.
- Do not disable browser zoom, text resizing, keyboard navigation, or platform accessibility preferences.
- Do not make any action depend on hover. Support touch, keyboard, and pointer input.
- Do not communicate status with color alone. Pair color with text, shape, or icon.
- Do not add a framework or dependency for a small interaction that native HTML and CSS can handle.
- Do not fabricate product content or remove existing working behavior during a visual redesign.

## Workflow

### 1. Inspect and plan

Read the existing implementation and identify the smallest coherent set of files to change. Check whether a shared theme or component already exists before introducing one. Identify the main conversion or task on the page and keep it visually prominent. If given a screenshot, extract its spacing, hierarchy, color roles, component states, and responsive implications rather than copying coordinates blindly.

### 2. Establish the system

Read [design-system.md](references/design-system.md) for visual foundations and component guidance. Read [responsive-ui.md](references/responsive-ui.md) for fluid layout and cross-device behavior. Read [implementation-patterns.md](references/implementation-patterns.md) when coding reusable tokens, controls, layouts, or component states.

Use the existing design tokens when possible. Otherwise define semantic tokens for surfaces, text, borders, accent, status, spacing, radii, and focus. Avoid repeated one-off values. Keep the accent limited and intentional.

### 3. Compose the page

Build semantic structure and information hierarchy before decorative effects. Use cards only to group meaningful content. Give each section a clear heading and purpose. Keep one primary action per section and make secondary actions visually quieter. Preserve real copy and ensure long or translated text can wrap without breaking the layout.

### 4. Make it responsive

Follow the progressive layout guidance in [responsive-ui.md](references/responsive-ui.md). Adapt columns, navigation, controls, tables, dialogs, and spacing to available space. Consider touch and hover capability, browser chrome, safe areas, orientation, system text size, zoom, and right-to-left scripts when relevant. Avoid device-name detection.

### 5. Implement states and accessibility

Use semantic HTML and the project's existing component system. Give every control an accessible name and visible keyboard focus. Keep form labels persistent and connect errors to their fields. Honor `prefers-reduced-motion`, text scaling, and contrast needs. See the accessibility section in [design-system.md](references/design-system.md).

### 6. Inspect at representative sizes

When browser or preview tools are available, inspect at least one narrow phone viewport, one tablet or compact window, one standard desktop, and one wide desktop. Also inspect the most complex page section and any open menu or dialog. Check content at 320 CSS px and at 200% text zoom where practical. Correct overflow, clipping, awkward wrapping, inaccessible controls, and excessive empty space. Use the reference matrix in [responsive-ui.md](references/responsive-ui.md). If preview tools are unavailable, review the CSS and state the limitation accurately.

### 7. Hand off

Report the page or components changed, the responsive behavior implemented, and the checks actually performed. Call out any important browser, content, or interaction case that remains unverified. Never promise that a design works perfectly on every device; state the coverage you observed.

## Resource map

- [design-system.md](references/design-system.md): tokens, typography, geometry, composition, components, accessibility, and content.
- [responsive-ui.md](references/responsive-ui.md): mobile-first rules, viewport behavior, device capabilities, layout recipes, and visual inspection matrix.
- [implementation-patterns.md](references/implementation-patterns.md): framework-neutral CSS patterns, component states, and implementation sequence.
- [STYLE-GUIDE.md](STYLE-GUIDE.md): concise visual summary for human readers.

## Definition of done

The interface has a clear hierarchy and primary action; follows the existing product architecture; uses consistent tokens; preserves real content and functionality; reflows without page-level horizontal scrolling at narrow widths; supports keyboard and touch; handles relevant loading, empty, error, and success states; respects motion and text preferences; and has been inspected at representative sizes when a preview was available. Describe any part that could not be verified.
