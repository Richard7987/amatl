# Amatl

An academic poster template for [Typst](https://typst.app): a full-width title band, numbered section bars, callout boxes, badges, and tables and captions styled from one color palette.

![Amatl poster](thumbnail.png)

*Amatl* is the Nahuatl word for the bark paper of Mesoamerican codices.

## Usage

```sh
typst init @preview/amatl:0.1.0
```

or, in an existing document:

```typ
#import "@preview/amatl:0.1.0": poster, section, callout, badge

#show: poster.with(
  title: [Title of Your Research Poster],
  subtitle: [One line with the main finding],
  authors: ([*First Author*], [Second Author]),
  affiliation: [Department, University],
  size: "a0",      // "a0", "a1", or (width, height)
  columns: 3,
)

#section[Abstract][
  Lead with the result.
  #callout[*Goal:* the objective in one sentence.]
]

#section[Results #badge[new]][ ... ]
```

## Options

| Argument | Default | Description |
|---|---|---|
| `title`, `subtitle` | | Title band text |
| `authors` | `()` | Array of names, or a single content |
| `affiliation` | `none` | Line under the authors |
| `logo` | `none` | Content on the left of the title band, e.g. `image("logo.png", height: 7cm)` |
| `header-right` | `none` | Content on the right of the title band, e.g. QR codes |
| `size` | `"a0"` | `"a0"`, `"a1"`, or `(width, height)`; text and spacing scale with the page |
| `flipped` | `false` | Landscape |
| `columns` | `3` | Number of columns |
| `palette` | `(:)` | Overrides for the colors in `palettes.navy`: `primary`, `secondary`, `light`, `accent`, `muted`, `rule`, `on-primary`, `on-primary-muted` |
| `font`, `math-font`, `mono-font` | Inter, New Computer Modern Math, DejaVu Sans Mono | Fonts |
| `lang` | `"en"` | Document language |
| `footer` | `none` | Content at the bottom of the page, e.g. references |

`section(title, body, numbered: true)` draws a section with a colored title bar. `callout(body)` highlights a short statement. `badge(body, fill: auto)` adds a small label in the accent color.

The default font is [Inter](https://rsms.me/inter/); install it, or pass another one with `font:`.

## Amatl Pro

A paid edition with more palettes, layouts, chart and diagram styles, and complete example posters is available at [nezzontli.xyz](https://nezzontli.xyz).

## License

MIT No Attribution (MIT-0).
