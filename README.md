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

## Credits

- [Resterm](https://github.com/unkn0wn-root/resterm) by unkn0wn-root
- [Catppuccin](https://github.com/catppuccin/catppuccin) palette by the Catppuccin team

## License

[MIT](LICENSE)
