# ntexup Templates

This repository contains ready-to-use templates for `ntexup` — a text-based, developer-friendly presentation and document generator for academics, researchers, and technical communicators.

`ntexup` is an open-source tool that makes creating professional, math-heavy, and reusable teaching or research materials effortless.

It is built on `Java`, `Nuts`, and `TSON`, combining the simplicity of Markdown with the power of LaTeX and the flexibility of template-driven document generation — all while being version-control friendly.

## Purpose of This Repository
This project serves as a central collection of reusable templates, including:

- Lecture and course templates
- Academic paper and report layouts
- Technical documentation frameworks
- Thematic design presets for slides (themes)
- Custom style and branding examples

All templates here are provided in `.ntx` format, ready to be used directly with `ntexup`.

## Using the Templates

Install `ntexup` from the main repository.

In your `main.ntx` file, declare the repository and the theme:

```tson
theme-repositories(
    default
)

theme("classic#1.0")
```

The `default` alias points at `github://thevpc/ntexup-templates`. You can change
the theme name (here `classic`) to one of the available themes:

| Theme | Look |
|---|---|
| `classic` | light, sophisticated and modern: warm paper, ink cover panel, accent-tab cards (recommended default) |
| `meridian` | dark, sleek and modern: night background, luminous accents, "globe meridians" cover |
| `lucid` | clean and minimalist: white page, hairlines, editorial typography (the former classic look) |
| `eniso` | academic: ENISo (Université de Sousse) institutional header, serif headings, navy and crimson |
| `atelier` | a light editorial theme with a teal accent |
| `pleat` | a warm editorial theme with sculpted plum and copper bookends |
| `orbit` | a midnight theme with orbital geometry |
| `ibtihel` | personal theme |

`classic`, `meridian`, `lucid` and `eniso` share one component API and page grid (`cover-slide`, `section-slide`,
`agenda-slide`, `content-slide` with `body`/`body2a`/`body2b`/`body3a..c`, `conclusion-slide`,
`thankyou-slide`, `card`, `kicker`, `stat`, `quote`, `panel`, `callout`, `hint-*`, `definition`,
`theorem`, `example`, `remark`, `image-fig`), so a deck switches between them without edits.

`theme(...)` uses the `name#version` shape. Layouts are only used when
scaffolding a project with `new`; rendering only needs the name and version.

You can customize the theme by setting variables in your `main.ntx` before the
`theme(...)` declaration:

```tson
documentColorAccent = 0
themeShowPalette = true

theme("classic#1.0")
```

`documentColorAccent` accepts an index from 0 to 11.

### Using Pleat

Set your document title and author details before the theme declaration. To
use a local checkout of this repository, point `theme-repositories` at its root:

```tson
theme-repositories("./ntexup-templates")
theme("pleat#1.0")
```

In the documentation showcase, set `themeName = "pleat"` on the first line
of `main.ntx`, then run `./make-images` from the showcase directory.

To start a deck from a registered repository, use
`nuts ntexup new --template=pleat:medium`. For a local checkout, pass
`--template=./ntexup-templates/pleat/v1.0/templates/medium`. Use `small` for a
single file or `large` for section folders and a separate styles directory.

Pleat uses a serif display face, sans-serif body text, and monospace labels.
`documentColorAccent` rotates the content palette. The cover and closing
artwork keep their plum and copper colors across accent choices.

For a portable deck, vendor the theme and every external asset:

```bash
nuts ntexup normalize .
nuts ntexup portable .
```

## Creating New Projects from Scratch
You can create a new project from scratch using the ntexup command-line tool.

### Create a Single-File Project
This will create a project with the small template — suitable for quick tests in a single file.

```bash
nuts ntexup new --template=classic-small
```

### Create a Multi-File Project
This will create a project with the medium template — a good starting point where slides are split into multiple files.

```bash
nuts ntexup new --template=classic-medium
```

### Create a Complex/Large Project
Use this when you are familiar enough with ntexup. It creates a project foundation with many sections and stylings.

```bash
nuts ntexup new --template=classic-large
```

Note that you can always edit the .ntx files and choose another template; these are just simple startup projects.


Note also that you can choose templates from themes other than classic.


## Repository Format

`ntexup-repository.tson` caches all selection data in one read. It uses a
table fragment: the first row is the header, the following rows are data.

```tson
{name, version, binaries, layouts, recommended}
{atelier, "1.0", "1.2.0.0", [small, medium, large], medium}
{classic, "1.0", "1.2.0.0", [small, medium, large], medium}
{eniso, "1.0", "1.2.0.0", [small, medium, large], medium}
{ibtihel, "1.0", "1.1.0.0", [small, medium, large], medium}
{meridian, "1.0", "1.2.0.0", [small, medium, large], medium}
{orbit, "1.0", "1.2.0.0", [small, medium, large], medium}
{pleat, "1.0", "1.2.0.0", [small, medium, large], medium}
```

`nuts ntexup build-repo .` also derives one compatibility-filtered index for
each binary version referenced by the themes:

```text
ntexup-repository-1.2.0.0.tson
ntexup-repository-1.1.0.0.tson
```

The theme version file is the source from which the index is generated, and it
uses the same table shape:

```tson
{name, version, binaries, layouts, recommended}
{classic, "1.0", "1.2.0.0", [small, medium, large], medium}
```

If an index omits `layouts`, the loader falls back to `ntexup-theme.tson` and
then to the folders under `templates/`. Run `nuts ntexup build-repo .` after
changing a theme so the main and per-binary indexes are regenerated.
`build-repo` migrates old `theme(...)`/`template(...)` metadata and removes
`ndoc-*` indexes; `ndoc-*` files are no longer read at runtime.

## Related Repositories

- [ntexup](https://github.com/thevpc/ntexup):  
  The main ntexup presentation and document generator tool.

- [ntexup-doc-slides](https://github.com/thevpc/ntexup-doc-slides):  
  A showcase slide deck demonstrating ntexup capabilities and theme compatibility.

