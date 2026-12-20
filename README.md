# PannyAbsurdTheme

![PannyAbsurdTheme Cosmic Night desktop](docs/screenshots/cover.png)

A theme for Obsidian built around the Panny Absurdit45 palette (`#557AFF` Blu Assurdo, `#FFE500` Giallo Banana, `#01BF43` Verde Natura). It ships with two dark variants (`Cosmic Night` and `Full Brand`) and one light variant (`Daylight Cloud`), works offline with zero remote requests, and stays close to standard Obsidian CSS variables without forced overrides.

When you first enable it, dark mode uses **Cosmic Night** (deep navy editor and sidebar, bright green titlebar and status bar, yellow headings and active controls). Light mode switches directly to **Daylight Cloud** (cool off-white editor, pale blue sidebar, vivid blue ribbon, green titlebar and status bar). **Full Brand** is available from the Style Settings plugin or via note `cssclasses`.

## Features

- **Three coordinated variants** – `Cosmic Night` (default dark), `Full Brand` (vivid dark with `#557AFF` sidebar and `#000000` code blocks), and `Daylight Cloud` (light).
- **Fixed chrome framing** – the top titlebar and bottom status bar stay solid Verde Natura (`#01BF43`) with dark text (`#02180A`) and crisp `#000000` borders across desktop variants.
- **Hierarchy-colored typography** – headings, bold text, italics, links, external links, tags, and highlights each map to distinct colors from the palette. Uses `Lexend` for interface/text and `JetBrains Mono` for code only if already installed locally, otherwise falls back to system fonts.
- **Component styling** – rounded pill tags, rounded metadata/properties containers, left-bordered blockquotes, green-to-yellow-to-blue gradient horizontal rules, rounded code blocks, yellow-bordered notices, and pill-shaped primary CTA buttons.
- **Custom callouts** – dedicated color mappings for `panny` / `nature` (green), `banana` / `absurd` (yellow), `star` / `cosmos` (blue), `flower` / `chill` (lime green), plus styled `info` (cyan) and `danger` / `error` (red).
- **Style Settings support** – optional dropdown to switch dark variants, toggle pill-style green H1 badges, and override the three base color tokens (`--color-blue`, `--color-yellow`, `--color-green`). Defaults are remembered by Style Settings.
- **Desktop and mobile layouts** – tested on Obsidian Desktop and Obsidian Mobile, styling both docked desktop panes and floating mobile action bars.

### Visual overview

**Cosmic Night (default dark)**
In the desktop view, the deep navy workspace (`#111937` editor, `#0C1228` sidebar, `#080C1C` ribbon) keeps long notes calm while the green titlebar/status bar (`#01BF43`) frame the window. The active tab sits on `#111937` with yellow text and a yellow top border; note titles and H1 headings use `#FFE500`, H2 headings use `#28E068` with subtle blue underlines (`#26387A`), italic terms and links use `#00B4FF`, and highlighted text uses translucent yellow (`rgba(255, 229, 0, 0.34)`) with white text. The Style Settings modal mirrors this with dark navy cards (`#1A2756`) and `#050914` inputs. On mobile, the same deep navy palette carries through to the note view and dark rounded floating navigation bars.

![PannyAbsurdTheme Cosmic Night mobile](docs/screenshots/cosmic-night-mobile.jpeg)

In the Graph View panel (Cosmic Night), blue-lavender nodes (`#7A99FF`) stand out clearly against the dark background, paired with a rounded control drawer featuring a yellow toggle switch for `Arrows` and yellow-filled slider tracks (`Text fade threshold`, `Node size`, `Link thickness`) over blue rails with white circular thumbs.

![PannyAbsurdTheme Graph View in Cosmic Night](docs/screenshots/graph-cosmic-night.png)

**Full Brand (vivid dark)**

Built directly around the core brand triad: the file explorer and side panes switch to vivid Blu Assurdo (`#557AFF`) with dark navy labels (`#04091D`), the ribbon and code blocks drop to pure black (`#000000`), and the editor shifts to cobalt blue (`#2B44A2`) with pure white body text. The active tab is highlighted in solid Giallo Banana (`#FFE500`) with black text and a green top border (`#01BF43`). H1 headings and bold text stay `#FFE500`, H2 headings shift to bright mint green (`#58FF91`) with `#01BF43` underlines, italics turn bright cyan (`#6CE0FF`), and highlights become solid `#FFE500` with black text. The Style Settings panel adopts cobalt cards, `#000000` form fields, yellow links (`Import` / `Export`), and a yellow scrollbar thumb. Mobile keeps the cobalt blue canvas, mint-green H2 dividers, black floating pill buttons, and solid yellow highlights.

![PannyAbsurdTheme Full Brand desktop](docs/screenshots/full-brand-desktop.png)

![PannyAbsurdTheme Full Brand mobile](docs/screenshots/full-brand-mobile.jpeg)

**Daylight Cloud (light)**
Replaces the dark backgrounds with cool off-white paper (`#F6F8FF`) and a pale ice-blue sidebar (`#E9EEFF`), while keeping the green titlebar/status bar (`#01BF43`) and setting the desktop ribbon to vivid Blu Assurdo (`#557AFF`). The active tab gets a blue top accent (`#557AFF`), titles and H1 headings use `#3656CA`, H2 headings use dark green (`#01862F`) with light blue underlines (`#B4C4FF`), italics and links use `#006899`, and highlights use bright translucent yellow (`rgba(255, 229, 0, 0.62)`) with black text. Code blocks stay dark (`#0B1126`) for separation. On desktop, the Graph View shows `#557AFF` nodes and blue sliders on the pale background, and Style Settings uses crisp white panels framed in `#557AFF`. On mobile, the off-white canvas pairs with translucent light floating pills and crisp black body text.

![PannyAbsurdTheme Daylight Cloud desktop](docs/screenshots/daylight-cloud-desktop.png)

![PannyAbsurdTheme Daylight Cloud mobile](docs/screenshots/daylight-cloud-mobile.jpeg)

## Usage

1. Open Obsidian **Settings** → **Appearance**.
2. Set **Base color scheme** to **Dark** (for Cosmic Night / Full Brand) or **Light** (for Daylight Cloud).
3. Under **Themes**, select **PannyAbsurdTheme**.
4. *(Optional)* Install and enable the **Style Settings** community plugin, then open **Settings** → **Style Settings** → **PannyAbsurdTheme Settings** to switch between dark variants, enable pill-style green H1 headings, or edit the semantic color tokens.
5. *(Optional)* To apply a variant to a single note without changing the global setting, add `panny-cosmic`, `panny-vivid`, or `panny-daylight` to the note's `cssclasses` property.

| Control / option | Action |
| --- | --- |
| **Base color scheme → Dark** | Activates `Cosmic Night` by default (or `Full Brand` if selected in Style Settings) |
| **Base color scheme → Light** | Activates `Daylight Cloud` |
| **Dark Mode Variant** dropdown | Switches between `Cosmic Night` and `Full Brand` while Obsidian is in Dark mode |
| **Pill-style green H1 headings** toggle | Wraps Markdown H1 headings in a rounded `#01BF43` badge with a `#000000` border |
| **Semantic Palette Tokens** | Opens color pickers for `Blu Assurdo`, `Giallo Banana`, and `Verde Natura` |
| `cssclasses: [panny-vivid]` (or `panny-cosmic` / `panny-daylight`) | Applies that variant's palette rules directly to an individual note |
| `> [!panny]` / `[!nature]` / `[!banana]` / `[!absurd]` / `[!star]` / `[!cosmos]` / `[!flower]` / `[!chill]` | Renders custom palette-matched callout boxes |

### Settings

Requires the community plugin **Style Settings** (settings section ID: `panny-absurdit45-settings`).

- **Dark Mode Variant** (`panny-dark-variant`) – switches dark mode between `Cosmic Night` (deep blue workspace) and `Full Brand` (vivid `#557AFF` sidebar and `#000000` code blocks). Default: `Cosmic Night`.
- **Pill-style green H1 headings** (`panny-h1-pill`) – wraps Markdown H1 headings (`.markdown-rendered h1` / `.HyperMD-header-1`) in a rounded Verde Natura badge with black outline. Default: `false` (off).
- **Blu Assurdo** (`--color-blue`, under *Semantic Palette Tokens*, collapsed by default) – hex color token for primary blue accents. Default: `#557AFF`.
- **Giallo Banana** (`--color-yellow`, under *Semantic Palette Tokens*, collapsed by default) – hex color token for primary yellow accents. Default: `#FFE500`.
- **Verde Natura** (`--color-green`, under *Semantic Palette Tokens*, collapsed by default) – hex color token for primary green structural bars and accents. Default: `#01BF43`.

## Where the data is

- Theme files live in `<vault>/.obsidian/themes/PannyAbsurdTheme/` (`manifest.json` and `theme.css`).
- Obsidian saves your active theme and Dark/Light base scheme in `<vault>/.obsidian/appearance.json`.
- If you customize options via **Style Settings**, those values are stored in `<vault>/.obsidian/plugins/obsidian-style-settings/data.json`.

## Important notes

- This theme is pure CSS and does not modify your Markdown notes, run scripts, or call internal Obsidian APIs.
- **Zero forced overrides** – `theme.css` relies on Obsidian variables and low-specificity selectors so plugins can still style their own interfaces cleanly.
- **Fonts are not bundled** – `Lexend` and `JetBrains Mono` are only used if installed locally on your system; otherwise Obsidian falls back to standard sans-serif and monospace fonts.
- **Dark Mode Variant scope** – the `Cosmic Night` / `Full Brand` dropdown only affects dark mode. While Obsidian is set to Light mode, `Daylight Cloud` stays active even if the dropdown shows `Cosmic Night` (visible in the Daylight Cloud desktop screenshot).
- **H1 pill scope** – the `Pill-style green H1 headings` toggle targets Markdown `#` headings (`.markdown-rendered h1` / `.HyperMD-header-1`), not the note's inline filename title.
- **Known contrast quirks in Full Brand** – in `panny-dark-vivid`, both `--background-secondary` and `--graph-node` are set to `#557AFF`, so graph view nodes inside the vivid blue pane have low contrast against their background (visible in the Full Brand desktop screenshot). Likewise, solid yellow highlights (`#FFE500`) keep cyan italic text (`#6CE0FF`), which lowers contrast for italicized words inside `==highlights==` (visible in the Full Brand mobile screenshot).

## Privacy and disclosures

- **Network requests:** none. No remote fonts, images, or external CSS imports.
- **Accounts & telemetry:** none.
- **File access & executables:** none. CSS only.
- **Supported platforms:** desktop and mobile (`minAppVersion`: `1.5.0`).

## Installation

### From the community themes directory

1. Open **Settings** → **Appearance** → **Themes** → **Manage**.
2. Search for `PannyAbsurdTheme`.
3. Click **Install and use**.

### Manual installation

1. Download `theme.css` and `manifest.json` from the latest release.
2. Put both files into `<vault>/.obsidian/themes/PannyAbsurdTheme/`.
3. Open **Settings** → **Appearance** → **Themes** and select **PannyAbsurdTheme**.
4. *(Optional)* Install the **Style Settings** community plugin to switch dark variants and adjust theme toggles.

## Development

- Edit `theme.css` directly inside `<vault>/.obsidian/themes/PannyAbsurdTheme/` — no build step or bundler is required.
- Reload Obsidian (or re-select the theme in **Settings** → **Appearance**) to verify CSS changes across Dark (`Cosmic Night` and `Full Brand`) and Light (`Daylight Cloud`) modes.
- Before pushing a new release:
  1. Update `version` in `manifest.json` (and update `versions.json` if included, keeping the same version string without a `v` prefix).
  2. Create a Git tag matching the exact version (for example, `1.0.0`).
  3. Attach `theme.css` and `manifest.json` to the GitHub release.
- **Screenshot hygiene** – store images in `docs/screenshots/` using only lowercase letters, digits, and hyphens (for example `cover.png`, `full-brand-desktop.jpg`). Before committing them, crop or retake any shot that reveals private vault folder names, personal paths, plugin lists, or non-English UI text.

## ⚠️ Disclaimer

This theme is still under developement, it may have errors and will change over time.

## License

[MIT](LICENSE) – made by [Panny-Absurdit45](https://github.com/Panny-Absurdit45).
