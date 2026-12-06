# Quiet Dark UI System

A framework-independent design skill for building polished dark web interfaces that stay readable and usable across phone, tablet, laptop, and desktop viewports.

The visual direction comes from a restrained charcoal interface: near-black canvas, layered surfaces, subtle borders, crisp type, rounded controls, and purposeful teal accents. The skill translates that direction into practical design and implementation guidance instead of copying one screenshot.

## Current release

`v1.0.0` — first public-ready draft. Create the matching GitHub tag after publishing the repository.

## What it helps with

- Create or refine landing pages, dashboards, portfolios, settings, forms, navigation, and reusable components.
- Apply a consistent color, type, spacing, and component system.
- Build mobile-first layouts that reflow with content and viewport width.
- Account for touch, keyboard, browser chrome, safe areas, zoom, text scaling, and reduced motion.
- Review page states and responsive behavior without claiming checks that were not performed.
- Keep the existing project's framework, dependencies, and visual identity intact.

## Install

Install with the [Skills CLI](https://github.com/vercel-labs/skills) from a public GitHub repository:

```bash
npx skills add kazi-911/quiet-dark-ui \
  --skill quiet-dark-ui-system \
  --agent codex
```

Add `--global` to make it available across your own Codex projects:

```bash
npx skills add kazi-911/quiet-dark-ui \
  --skill quiet-dark-ui-system \
  --agent codex \
  --global
```

To install it for another supported agent, replace `codex` with that agent's identifier, such as `claude-code` or `cursor`. Each person installs it into their own environment. A public repository makes it available; it does not silently install it for other people.

## Use

Ask naturally, for example:

- “Use the quiet dark UI system to make this dashboard responsive.”
- “Use `$quiet-dark-ui-system` to redesign this settings page without changing its behavior.”
- “Review this page at mobile and desktop widths and fix the layout issues.”
- “Translate this screenshot into a reusable component system that fits our current stack.”

## Repository structure

```text
skills/quiet-dark-ui-system/
├── SKILL.md
├── STYLE-GUIDE.md
└── references/
    ├── design-system.md
    ├── implementation-patterns.md
    └── responsive-ui.md
examples/preview.html
```

The skill is instruction-only: it does not install dependencies, call a remote service, or require an MCP server. It adapts to the project and tools available in the user's environment.

## Preview

Open [`examples/preview.html`](examples/preview.html) in a browser to see the visual direction and its responsive layout. It uses plain HTML, CSS, and a tiny local-only form interaction. No form data leaves the browser.

To publish the preview with GitHub Pages after creating the public repository, open **Settings → Pages**, choose **Deploy from a branch**, select the default branch and its root folder, then save. The preview will be available at `https://kazi-911.github.io/quiet-dark-ui/examples/preview.html` after Pages finishes publishing.

## Quality and scope

The skill provides responsive implementation rules and an inspection matrix; no static guide can guarantee a perfect result on every device/browser combination. Agents should inspect the actual project in available previews and report the viewports checked. WCAG-oriented guidance is included, but the skill does not claim certification or replace a formal accessibility audit.

## Discovery

After publishing the public repository, people can install it directly with the command above. Skills may also appear on [skills.sh](https://skills.sh) after installs through its CLI; discovery and ranking depend on real installs, so no listing or popularity level is guaranteed.

## Contributing

Open an issue with the framework, browser, viewport, or interaction that needs improvement. Include a short reproduction and, when possible, screenshots at both the failing and expected sizes. Keep changes focused, framework-independent, and compatible with the project's established conventions.

## License

MIT. See [`LICENSE`](LICENSE).
