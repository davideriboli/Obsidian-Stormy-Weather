# Contributing to Stormy Weather

Thank you for your interest in improving **Stormy Weather**. Bug reports, visual contrast fixes, and focused pull requests are welcome.

## Reporting Bugs & Visual Issues

Before opening an issue, please verify that:

1. You note whether the issue occurs in **Light (Day)** mode, **Dark (Night)** mode, or both (**Settings → Appearance → Base color scheme**), and whether you use the default or a custom **Accent color**.
2. The issue still occurs with other CSS snippets temporarily disabled.

When opening an issue on [GitHub Issues](https://github.com/davideriboli/Obsidian-Stormy-Weather/issues), please include:

- Your **Obsidian version**, **operating system** (Linux, macOS, Windows, or mobile), and **Base color scheme** (Light or Dark).
- A **screenshot** showing the visual defect or contrast issue.
- The **plugin name**, if the issue occurs inside a specific community plugin view.
- Steps to reproduce the issue.

## Testing Changes Locally

1. Fork and clone the repository:
   ```bash
   git clone https://github.com/<your-username>/Obsidian-Stormy-Weather.git
   ```
2. Open a test or Sandbox vault in Obsidian and copy `manifest.json` and `theme.css` into:
   ```text
   <test-vault>/.obsidian/themes/Stormy Weather/
   ```
3. Select **Stormy Weather** under **Settings → Appearance → Themes**.
4. Edit `theme.css` and reload Obsidian (or re-select the theme) to verify your changes in **both Light (Day) and Dark (Night)** modes across reading view, live preview, sidebars, tabs, callouts, code blocks, tables, and graph view—as well as with both the default and a custom Accent color.

## Style & Design Guidelines

Pull requests should preserve the design goals of **Stormy Weather**:

- **Dual-mode Nord identity & ergonomic contrast:** maintain the WCAG 2.2 / APCA calibrated palette—**Day** Snow Storm surfaces (`#eceff4` / `#e5e9f0`), sidebars (`#d8dee9`), `nord3` chrome (`#4c566a`), and Frost accent (`#5e81ac` / `#3b5d87`); **Night** anti-halation `nord3` canvas (`#4c566a`), `nord2` chrome (`#434c5e`), and Frost accent (`#88c0d0` / `#b3dce8`). Avoid darker pure-black or deep-charcoal backgrounds in Night mode that reintroduce character halation.
- **Custom accent support:** derive interactive, link, tag, focus, and highlight accents from `--accent-h`, `--accent-s`, `--accent-l`, and `--interactive-accent` so Obsidian's **Accent color** picker works reliably in both Light and Dark modes.
- **CSS variables first:** override Obsidian's built-in CSS custom properties whenever possible instead of targeting fragile DOM structures.
- **No `!important`:** resolve cascade conflicts with clean selector specificity so users can still customize the theme with CSS snippets.
- **Offline-first & zero network calls:** do not load external fonts, images, or remote assets in `theme.css`, in compliance with Obsidian's Developer Policies.

## Submitting a Pull Request

1. Create a focused branch from `main` (for example `fix/callout-border-contrast`).
2. Keep changes minimal and scoped to a single fix or improvement.
3. Do not bump `version` in `manifest.json` unless asked—releases are managed by the maintainer.
4. Include **before and after screenshots** in the PR description (in both Light and Dark modes when a change affects both schemes).

## License

By contributing to this repository, you agree that your contributions will be licensed under the [MIT License](LICENSE).
