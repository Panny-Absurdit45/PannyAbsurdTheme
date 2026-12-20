# PannyAbsurdTheme

![PannyAbsurdTheme banner](./Banner_Panny_Absurdit45_Obsidian_Theme_1.png)

> *a student of anything*

an obsidian theme built with the palette from my site and socials — blue sky, yellow bananas, and green moss. supports both **dark** and **light** modes, graph view, canvas, yaml properties, custom callouts, and obsidian mobile native interface.

no external network calls, no remote css imports, and no forced overrides.

## variants

| variant | mode | vibe |
| --- | --- | --- |
| **cosmic night** | dark (default) | deep cosmic blue background, green header & status bar, yellow accents and tags. |
| **full brand** | dark (style settings / `panny-vivid`) | vivid brand blue sidebar, yellow active tabs, and sunglasses-black code blocks. |
| **daylight cloud** | light (default) | soft cloud canvas, brand blue ribbon, and green chrome. |

## palette

| name | hex | used for |
| --- | --- | --- |
| **blu assurdo** | `#557AFF` | sky, cosmic accents, active nav, keywords, links |
| **giallo banana** | `#FFE500` | accents, active tabs, h1, tags, highlights |
| **verde natura** | `#01BF43` | titlebar, status bar, borders, strings, checkboxes |
| **verde collina** | `#66CF27` | hover states, h4, secondary green accents |
| **lime collina** | `#98D61A` | numbers, constants, h5 |
| **azzurro cielo** | `#00B4FF` | functions, links, info callouts, h3 |

## install

### from obsidian community themes

1. open **settings → appearance → themes → manage**.
2. search for **PannyAbsurdTheme** and select **install and use**.
3. toggle **base color scheme** between *dark* (cosmic night) and *light* (daylight cloud).

### manual install

1. create `<your-vault>/.obsidian/themes/PannyAbsurdTheme/`.
2. copy `manifest.json` and `theme.css` from the latest github release into that folder.
3. restart obsidian and select **PannyAbsurdTheme** in **settings → appearance → themes**.

## customization (optional)

- install the **style settings** community plugin to toggle between **cosmic night** and **full brand**, enable green pill h1 headings, or tweak the semantic palette tokens.
- or add `cssclasses: [panny-vivid]`, `cssclasses: [panny-cosmic]`, `cssclasses: [panny-daylight]`, or `cssclasses: [panny-h1-pill]` to any note frontmatter.
- `panny-snippets.css` in this repo is an optional user snippet for `.obsidian/snippets/` (`panny-banner` and `panny-stars`).

## custom callouts

- `> [!panny]` / `> [!nature]` — verde natura
- `> [!banana]` / `> [!absurd]` — giallo banana
- `> [!star]` / `> [!cosmos]` — blu assurdo
- `> [!flower]` / `> [!chill]` — verde collina

## fonts

this theme prefers **lexend** (ui/notes) and **jetbrains mono** (code) when installed locally on your device, with clean system fallbacks so it stays 100% offline.

## license

[MIT](./LICENSE) — © 2026 Panny-Absurdit45 | [Visit my Personal Website](https://main.pannyabsurdit45.workers.dev)
