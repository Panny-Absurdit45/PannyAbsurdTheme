# PannyAbsurdTheme

![PannyAbsurdTheme](docs/screenshots/cover.png)

Built around my three main colors: **absurd blue** (`#557AFF`), **banana yellow** (`#FFE500`) and **green nature** (`#01BF43`). It gives you two dark styles (**Cosmic Night** and **Full Brand**) and one light style (**Daylight Cloud**). It works completely offline and sticks to Obsidian's standard CSS variables without forced overrides.

On first run, dark mode opens on **Cosmic Night** (deep navy editor and sidebar, green top and bottom bars, yellow headings). Light mode switches directly to **Daylight Cloud** (off-white editor, pale blue sidebar, vivid blue ribbon, green top and bottom bars). If you want the brighter **Full Brand** look, you can pick it from **Style Settings** or set it on a single note with `cssclasses`.

## Features

- **Cosmic Night (default dark)** – deep navy workspace (`#111937` editor, `#0C1228` sidebar) framed by the green titlebar and status bar, with yellow titles and active tab, green H2s, cyan links and soft yellow highlights. Mobile uses the same navy colors along with dark floating bars.

![Cosmic Night on mobile](docs/screenshots/cosmic-night-mobile.jpeg)

- **Graph view** – in Cosmic Night, blue-lavender nodes stand out against the dark pane, and the control panel uses a yellow toggle and yellow sliders for *Arrows*, *Text fade threshold*, *Node size* and *Link thickness*.

![Graph view in Cosmic Night](docs/screenshots/graph-cosmic-night.png)

- **Full Brand (vivid dark)** – switches the sidebar to vivid absurd blue (`#557AFF`), the editor to cobalt blue (`#2B44A2`), and the ribbon and code blocks to pure black (`#000000`). The active tab and highlights turn solid banana yellow (`#FFE500`) with black text, and H2s become bright mint green. On mobile, it pairs the cobalt background with black floating pill buttons.

![Full Brand on desktop](docs/screenshots/full-brand-desktop.png)

![Full Brand on mobile](docs/screenshots/full-brand-mobile.jpeg)

- **Daylight Cloud (light)** – moves to an off-white page (`#F6F8FF`) and pale blue sidebar (`#E9EEFF`), keeps the green top and bottom bars, and uses absurd blue for the ribbon and main headings. Code blocks stay dark (`#0B1126`) so they stand out, and mobile uses light translucent floating bars.

![Daylight Cloud on desktop](docs/screenshots/daylight-cloud-desktop.png)

![Daylight Cloud on mobile](docs/screenshots/daylight-cloud-mobile.jpeg)

- **Colored text and elements** – headings, bold, italics, links, tags and highlights each take a color from the palette. Tags and primary buttons are pill-shaped, properties boxes and code blocks have rounded corners, blockquotes have a colored left border, and horizontal rules (`---`) fade from green to yellow to blue. Uses `Lexend` and `JetBrains Mono` if they are already installed on your device; otherwise it falls back to normal system fonts.
- **Custom callouts** – adds palette colors for `panny` / `nature` (green), `banana` / `absurd` (yellow), `star` / `cosmos` (blue) and `flower` / `chill` (lime green), plus adjusted colors for `info` and `danger` / `error`.
- **Style Settings support** – optional panel to switch dark variants, wrap H1 headings in a green pill, or change the three main color tokens.
- **Optional snippet** – `panny-snippets.css` adds a thin palette-colored strip at the top of a note (`panny-banner`) and a faint starry background in reading view (`panny-stars`).
- **Desktop and mobile** – works on both Obsidian Desktop and Obsidian Mobile.

## Usage

1. Open *Settings → Appearance*.
2. Set *Base color scheme* to **Dark** (for Cosmic Night or Full Brand) or **Light** (for Daylight Cloud).
3. Under *Themes*, pick **PannyAbsurdTheme**.
4. *(Optional)* Install the **Style Settings** community plugin, then open *Settings → Style Settings → PannyAbsurdTheme Settings* to switch dark variants or change the extra options.
5. *(Optional)* To apply a style to just one note, add `panny-cosmic`, `panny-vivid` or `panny-daylight` to the note's `cssclasses` property.
6. *(Optional)* To use the extra snippet, copy `panny-snippets.css` into `<your vault>/.obsidian/snippets/`, enable it in *Settings → Appearance → CSS snippets*, then add `panny-banner` and/or `panny-stars` to a note's `cssclasses`.

| Entry | What it does |
| --- | --- |
| Base color scheme → Dark | Uses Cosmic Night by default (or Full Brand if selected in Style Settings) |
| Base color scheme → Light | Uses Daylight Cloud |
| Dark Mode Variant | Switches dark mode between Cosmic Night and Full Brand |
| Pill-style green H1 headings | Wraps Markdown H1 headings in a rounded green pill with a black border |
| Semantic Palette Tokens | Color pickers for absurd blue, banana yellow and green nature |
| `cssclasses: [panny-vivid]` | Applies a variant (`panny-cosmic`, `panny-vivid`, `panny-daylight`) to a single note |
| `cssclasses: [panny-banner]` / `[panny-stars]` | Color strip / starry background (needs the optional snippet enabled) |
| `> [!panny]` (`nature`, `banana`, `absurd`, `star`, `cosmos`, `flower`, `chill`) | Renders a callout box colored to match the theme |

### Commands

There are no commands and no hotkeys. Everything is set from *Settings → Appearance* (and *Style Settings*, if you install it).

### Settings

Available through the **Style Settings** plugin (`PannyAbsurdTheme Settings`):

- **Dark Mode Variant** – switches dark mode between **Cosmic Night** and **Full Brand** (default: `Cosmic Night`).
- **Pill-style green H1 headings** – wraps Markdown `#` headings in a rounded green badge with a black outline (default: off).
- **absurd blue** – primary blue color token, under *Semantic Palette Tokens* (default: `#557AFF`).
- **banana yellow** – primary yellow color token, under *Semantic Palette Tokens* (default: `#FFE500`).
- **green nature** – primary green color token, under *Semantic Palette Tokens* (default: `#01BF43`).

## Where the data is

- Theme files (`manifest.json` and `theme.css`) live in `<your vault>/.obsidian/themes/PannyAbsurdTheme/`.
- Your active theme and Dark/Light choice are stored by Obsidian in `<your vault>/.obsidian/appearance.json`.
- Choices you make in **Style Settings** are stored in `<your vault>/.obsidian/plugins/obsidian-style-settings/data.json`.
- The optional snippet, if you use it, lives in `<your vault>/.obsidian/snippets/panny-snippets.css`.

## Important notes

- **Pure CSS.** The theme never edits your notes, runs scripts or touches internal Obsidian APIs. It uses standard CSS variables and low-specificity rules, so plugins can still style themselves without fighting forced overrides.
- **Fonts are not bundled.** `Lexend` and `JetBrains Mono` are used only if you already have them installed locally; otherwise Obsidian uses its system fallbacks.
- **Dark Mode Variant only changes dark mode.** While Obsidian is set to Light mode, **Daylight Cloud** stays active even if the dropdown still says `Cosmic Night`.
- **Green H1 pill scope.** The toggle only wraps Markdown `#` headings inside a note, not the inline filename title at the top.
- **Known contrast quirks in Full Brand.** The sidebar background and the graph nodes both use `#557AFF`, so graph nodes inside the blue sidebar are hard to see. Also, italic cyan text (`#6CE0FF`) inside solid yellow highlights (`#FFE500`) has low contrast.

## Privacy and disclosures

- No network requests, no accounts, no payments, no ads and no telemetry.
- No remote fonts, images or external CSS imports.
- Works on desktop and mobile (`minAppVersion`: `1.5.0`).

## Installation

### From the community themes directory

Open *Settings → Appearance → Themes → Manage*, search for **PannyAbsurdTheme**, then install and use it.

### Manual installation

1. Download `theme.css` and `manifest.json` from the latest release.
2. Put them in `<your vault>/.obsidian/themes/PannyAbsurdTheme/`.
3. Reload Obsidian and select **PannyAbsurdTheme** in *Settings → Appearance → Themes*.
4. *(Optional)* Install **Style Settings** to switch dark variants and tweak the extra options.

## Development

The theme is plain CSS with no build step. If you want to change anything for yourself, edit `theme.css` inside `<your vault>/.obsidian/themes/PannyAbsurdTheme/`, then reload Obsidian (or pick the theme again in *Settings → Appearance*).

Releases are made by hand: raise `version` in `manifest.json` and add it to `versions.json`, create a Git tag with the exact same number (no `v` prefix), then attach `theme.css` and `manifest.json` to a new GitHub release.

## ⚠️ Disclaimer

This theme is still under development: it may have errors and it will change over time.

## License

[MIT](LICENSE) – made by [Panny-Absurdit45](https://github.com/Panny-Absurdit45).