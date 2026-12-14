# themes

[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)

Color themes for terminal tools.

## Resterm

Themes for [**Resterm**](https://resterm.app/), the terminal API client for HTTP, GraphQL, gRPC, WebSocket and SSE.

| Theme | File | Mode | Description |
| --- | --- | --- | --- |
| **Catppuccin Latte** | [`resterm/catppuccin-latte.toml`](resterm/catppuccin-latte.toml) | ☀️ light | Soft pastel light palette with high-contrast text |

### Catppuccin Latte

A complete light theme: every style that carries a color in Resterm's built-in (dark) default theme is overridden, so no dark-theme text leaks through. The `light` tag also switches Resterm to its light appearance — non-faint inactive text, the `github` syntax style and the light stats/timeline palettes.

The palette comes from [**Catppuccin**](https://github.com/catppuccin/catppuccin); see the [Catppuccin homepage](https://catppuccin.com/palette) for the full color reference. Since Latte accents are mid-luminance, text-on-light uses darkened variants of the same hue (e.g. `blue-ink #1a56d0` alongside `blue #1e66f5`).

### Installation

Copy the theme file from [`resterm/`](resterm/) into your Resterm theme directory — see the [theming docs](https://resterm.app/docs/theming/) for its location on your OS — or set `RESTERM_THEMES_DIR` to a folder containing these themes to try them without installing.

### Activating a theme

Start `resterm`, press `Ctrl+Alt+T` (or `g` then `m`) to open the theme selector, and pick a theme. The selection persists across restarts.

## Leaf

Themes for [**leaf**](https://github.com/rivolink/leaf), the terminal Markdown previewer.

| Theme | File | Mode | Description |
| --- | --- | --- | --- |
| **Catppuccin Latte** | [`leaf/catppuccin-latte.toml`](leaf/catppuccin-latte.toml) | ☀️ light | Soft pastel light palette with high-contrast text |

### Catppuccin Latte

Covers every color key leaf exposes (`[ui]`, `[markdown]` and `[diff]`), on the `arctic` base with the light `InspiredGitHub` syntax style for code blocks (leaf can't load `.tmTheme` files).

Official Latte colors are used wherever they stay readable. Some Latte accents are too faint for small text on the light base, so text uses darkened "ink" variants of the same hue, which are not official Catppuccin values. The same approach is used in the Resterm theme. Every text/background pair in the theme reaches at least 4.5:1 contrast. The color notes at the top of the theme file list which values are official.

### Installation

Copy the theme into leaf's themes directory:

```sh
mkdir -p ~/.config/leaf/themes
cp leaf/catppuccin-latte.toml ~/.config/leaf/themes/
```

### Activating a theme

Run `leaf --theme catppuccin-latte README.md`, or make it the default with `theme = "catppuccin-latte"` in `~/.config/leaf/config.toml` (`leaf --config` opens it). You can also set the `LEAF_THEME` environment variable.

Note: leaf's `Shift+T` theme picker only lists the built-in presets, so custom themes like this one don't appear there.

## Credits

- [Resterm](https://github.com/unkn0wn-root/resterm) by unkn0wn-root
- [leaf](https://github.com/rivolink/leaf) by RivoLink
- [Catppuccin](https://github.com/catppuccin/catppuccin) palette by the Catppuccin team

## License

[MIT](LICENSE)
