# Citric

![Citric — Lime and Lemon, two matched OKLCH palettes for Oh My Pi](assets/citric.png)

A pair of dark themes for [Oh My Pi](https://github.com/can1357/oh-my-pi). Four matched accent colors, neutral grayscale, and consistent semantic colors across both variants.

**[Lime](lime.json) · [Lemon](lemon.json) · [Installation](#installation) · [License](LICENSE)**

## Preview

![Side-by-side Lime and Lemon theme previews showing TypeScript syntax, tool output, diffs, thinking-level colors, editor borders, and status line](assets/preview.png)

*Illustrative preview rendered from the theme JSON; not an OMP screenshot.*

<details>
<summary>Example TypeScript code</summary>

```ts
// A small typed greeting
export function greet(name: string) {
  const limit = 24;
  if (name.length > limit) {
    return "Hello, friend!";
  }
  return "Hello, " + name;
}
```

</details>

## Color palette

Each pair uses a target OKLCH lightness of **0.80** and matching chroma. The values below are the 8-bit sRGB equivalents.

| Accent | Lime | Lemon | Chroma | Primary roles |
| --- | --- | --- | ---: | --- |
| 1 | `#B8CA38` | `#D6BF0B` | 0.165 | Accent, headings, functions, low thinking |
| 2 | `#67D89F` | `#FDA762` | 0.133 | Strings, inline code, medium thinking |
| 3 | `#51D3DD` | `#FE9FA6` | 0.113 | Links, types, numbers, high thinking |
| 4 | `#82C5FD` | `#E6A5DC` | 0.105 | Keywords, context, extra-high thinking |

Both themes use a neutral `#0C0C0C` background, `#E8E8E8` foreground, and shared success (`#67D89F`), error (`#FE9FA6`), and warning (`#D6BF0B`) colors.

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

## Compatibility

The JSON structure and required color tokens have been checked against the [OMP theme documentation](https://github.com/can1357/oh-my-pi/blob/main/docs/theme.md). Live rendering in OMP has not yet been verified for this release.

## License

[MIT](LICENSE).
