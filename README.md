# Stormy Weather

A dual-mode (**Day & Night**), low-eye-strain [Nord](https://www.nordtheme.com/docs/colors-and-palettes) theme for [Obsidian](https://obsidian.md), calibrated against **WCAG 2.2** and **APCA (WCAG 3)** perceptual contrast guidelines.

Created by **[Davide Riboli](https://davideriboli.net)** (personal website and newsletter on Substack).

![Stormy Weather Day & Night overview in Obsidian](screenshot.png)

## Design & Palette

**Stormy Weather** is built for extended reading, writing, and technical note-taking from bright mornings through late-night sessions:

- **Anti-halation Night floor (`#4c566a` / `nord3`)**: instead of pure black or deep charcoal (`nord0` `#2e3440`, `nord1` `#3b4252`), **Stormy Weather Night** uses `nord3` (`#4c566a`) as its primary reading and editing canvas (`6.40:1` WCAG AA+, `APCA Lc = -79.8` with Snow Storm `#eceff4`), preventing character halation while preserving crisp hierarchy against a `nord2` (`#434c5e`) top bar and ribbon.
- **Low-glare Snow Storm Day (`#eceff4` / `nord6`)**: **Stormy Weather Day** pairs soft Snow Storm surfaces (`#eceff4`, `#e5e9f0`, `#d8dee9`) with `nord0` (`#2e3440`) ink (`10.84:1` WCAG AAA, `APCA Lc = 88.7`), framed by a seamless `nord3` (`#4c566a`) top bar and left ribbon.
- **Calibrated Frost & Aurora accents**: preserves the canonical Nord Frost identity (`#5e81ac` / `#3b5d87` in Day, `#88c0d0` / `#b5dde8` in Night) while calibrating link, tag, callout, and code syntax colors for high legibility in both modes (fully customizable via Obsidian's Accent color setting).
- **Readable typography**: uses `Atkinson Hyperlegible` for both UI and body text (`1.6` line height) and `IBM Plex Mono` for inline code and code blocks.

| Role | Day (`Light`) | Night (`Dark`) |
| --- | --- | --- |
| Primary background | `#eceff4` (`nord6`) | `#4c566a` (`nord3`) |
| Alternate background | `#e5e9f0` (`nord5`) | `#525d73` |
| Secondary background / sidebar | `#d8dee9` (`nord4`) | `#465063` |
| Ribbon & focused title bar | `#4c566a` (`nord3`) | `#434c5e` (`nord2`) |
| Unfocused title bar & ribbon | `#5d687e` | `#4c566a` (`nord3`) |
| Default Frost accent (UI / link) | `#5e81ac` / `#3b5d87` | `#88c0d0` / `#b5dde8` |
| Primary text | `#2e3440` (`nord0`, `10.84:1`) | `#eceff4` (`nord6`, `6.40:1`) |
| Muted text | `#3b4252` (`nord1`) | `#e5e9f0` (`nord5`) |
| Borders | `#c3ccd9` | `#5e6a82` |

### Customizing the Accent Color

If you prefer a different accent color than the default Nord Frost blues, you can change it directly in Obsidian under **Settings → Appearance → Accent color**. Active sidebar items, links, tags, checkboxes, focus borders, blockquotes, text selections, and graph nodes automatically adapt to your chosen hue in **both Day (Light) and Night (Dark)** modes while keeping text contrast comfortable (click the reset icon next to **Accent color** at any time to return to the Nord Frost defaults).

### Recommended Fonts

The stylesheet references locally installed fonts and falls back gracefully to system `sans-serif` and `monospace` if they are absent. For the intended typography, install:

- **[Atkinson Hyperlegible](https://fonts.google.com/specimen/Atkinson+Hyperlegible)** (interface and default reading/editing text)
- **[IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono)** (code blocks and monospace elements)
- **[Literata](https://fonts.google.com/specimen/Literata)** — recommended text font for vaults dedicated to long-form writing and reading (set it in **Settings → Appearance → Text font**)

## Installation

> **Note:** Stormy Weather is a **dual-mode (Day & Night)** theme. Under **Settings → Appearance → Base color scheme**, pick **Light** for *Stormy Weather Day*, **Dark** for *Stormy Weather Night*, or **Adapt to system** to follow your OS automatically.

### Via Community Themes (Recommended)

1. Open Obsidian **Settings → Appearance**.
2. Under **Themes**, click **Manage**.
3. Search for **Stormy Weather**.
4. Click **Install and use**, then choose **Light**, **Dark**, or **Adapt to system** under **Base color scheme**.

### Via BRAT (Beta Testing & Pre-Releases)

1. Install and enable the **BRAT** (Beta Reviewers Auto-update Tester) community plugin in Obsidian.
2. Open **Settings → BRAT → Add Beta Theme**.
3. Enter the repository URL:
   ```text
   https://github.com/davideriboli/Obsidian-Stormy-Weather
   ```
4. Click **Add Theme**.
5. Open **Settings → Appearance**, select **Stormy Weather** under **Themes**, and set **Base color scheme** to **Light**, **Dark**, or **Adapt to system**.

### Manual Installation

1. Download `manifest.json` and `theme.css` from this repository (or from the latest GitHub Release).
2. Inside your Obsidian vault, create the folder:
   ```text
   <your-vault>/.obsidian/themes/Stormy Weather/
   ```
3. Copy `manifest.json` and `theme.css` into that folder.
4. In Obsidian, go to **Settings → Appearance**, click the reload icon next to **Themes**, and select **Stormy Weather**.

## Screenshots

All screenshots below were captured directly from Obsidian in **Light (Day)** and **Dark (Night)** modes at **16:9** aspect ratio (`1440×810`) using a sample Linux reference vault (`screenshot.png` in the repository root provides the `512×288` 16:9 diagonal Day & Night preview shown above and used in the Obsidian Community Themes directory).

### Stormy Weather Day — Overview

![Stormy Weather Day overview in Obsidian](screenshots/overview-day.png)

### Stormy Weather Night — Overview

![Stormy Weather Night overview in Obsidian](screenshots/overview-night.png)

### Long-Form Reading & Outline (Night)

![Long-form reading in Night mode with callouts, highlights, and right outline pane](screenshots/reading-prose-night.png)

### Tables & Syntax-Highlighted Code (Day)

![Striped Markdown tables and Bash code blocks in IBM Plex Mono](screenshots/code-and-tables-day.png)

### Text, Diagrams & Images (Night)

![Notes combining Nord-styled architecture diagrams, photography, and prose](screenshots/text-and-images-night.png)

### Split View & Graph View (Night)

![Split workspace pairing systemd unit notes with Graph View in Night mode](screenshots/split-and-graph-night.png)

## Author

**Davide Riboli** — [https://davideriboli.net](https://davideriboli.net) (Substack)

## License

This theme is released under the [MIT License](LICENSE).
