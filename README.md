# Citric

Two palettes. One perceptual lightness.

Citric is a pair of dark themes for [Oh My Pi](https://github.com/can1357/oh-my-pi), designed around four OKLCH accent colors at L = 0.80, a neutral grayscale foundation, and shared semantic colors.

| Lime | Lemon |
| --- | --- |
| Lime · Green · Cyan · Blue | Yellow · Orange · Rose · Magenta |
| `#B8CA38` · `#67D89F` · `#51D3DD` · `#82C5FD` | `#D6BF0B` · `#FDA762` · `#FE9FA6` · `#E6A5DC` |
| [lime.json](lime.json) | [lemon.json](lemon.json) |

Matching accent positions use the same target OKLCH lightness and chroma. Hex values are rounded to 8-bit sRGB.

## Installation

Clone this repository, then copy the theme files into OMP's custom theme directory:

```sh
git clone https://github.com/jini5913/omp-citric.git
cd omp-citric
themes_dir="${PI_CODING_AGENT_DIR:-$HOME/.omp/agent}/themes"
mkdir -p "$themes_dir"
cp -n lime.json lemon.json "$themes_dir/"
```

Existing files with the same name are not overwritten. If you use a named profile or a custom agent directory, copy to that profile's themes directory instead.

In OMP, open `/settings`, go to **Appearance → Dark Theme**, and select **lime** or **lemon**.

Alternatively:

```sh
omp config set theme.dark lime
# or
omp config set theme.dark lemon
```

These are dark themes. Set your terminal's background to `#0C0C0C` and foreground to `#E8E8E8` for the intended appearance. OMP does not change the host terminal's colors.

On versions with colorful Markdown enabled, terminal ANSI colors may override some Markdown accent colors. To use the theme's explicit Markdown colors instead, optionally run:

```sh
omp config set tui.colorfulMarkdown false
```

## Design

The two themes share the same semantic color assignments for success, warnings and errors. The four main accents drive the interface, syntax highlighting and thinking-level borders. The palette was designed in OKLCH before conversion to HEX to maintain comparable perceived brightness across the two variants.

## Compatibility

The JSON structure and required color tokens have been checked against the [OMP theme documentation](https://github.com/can1357/oh-my-pi/blob/main/docs/theme.md). Live rendering in OMP has not yet been verified for this release.

## License

[MIT](LICENSE).
