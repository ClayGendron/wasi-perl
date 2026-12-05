# The README banner

- **Status:** research, 2026-12-05. A record of how `docs/assets/wasi-perl*.svg` were made, so they can be remade.
- **Owner:** Clay Gendron
- **Researcher:** an agent (Claude Opus 5.5), preparing the 0.1.0 release at the owner's request that the project look like a public product.

## Labels

A claim carries READ (seen in a file or source), EXECUTED (run and observed) or INFERRED (reasoned, not run).

## What was made

Three SVG files under `docs/assets/`, each the text "WASI-PERL" in IBM Plex Sans Bold with every glyph converted to an outline path, so nothing loads a font when the page is viewed. They match wasi-python's banner, made the same way (READ: wasi-python's `context/research/2026-10-22-the-readme-banner.md`).

| file | fill |
|---|---|
| `wasi-perl.svg` | dark text `#1f2328`, the fallback |
| `wasi-perl-light.svg` | dark text `#1f2328`, for a light page |
| `wasi-perl-dark.svg` | light text `#f0f6fc`, for a dark page |

The README shows them through a `<picture>` element with one `<source>` per scheme and the fallback as the `<img>`, at width 512 so the letters are the size of wasi-python's at 640. Every URL is absolute and names `main`, since the README is also the wheel's description on PyPI. PyPI's renderer keeps only the `<img>` (EXECUTED: `readme_renderer` on the README keeps the `<picture>` and drops both `<source>` elements), so PyPI shows the dark-text fallback, which wasi-python chose for PyPI's white page.

## How

`make_banner.py` beside this memo is wasi-python's script, unchanged but for a docstring line saying so. It was run as

```
uv run --no-project --with fonttools --with uharfbuzz python -I make_banner.py \
  ~/Library/Fonts/IBMPlexSans-Bold.ttf "WASI-PERL" wasi-perl.svg 160 20
```

(size 160 px, 20 font units of tracking, as for wasi-python), which gave a 1025×224 image of 9 glyphs (EXECUTED). The three files were made from its output by dropping the media query and setting the one `fill` rule. Each was rendered in headless Chrome on a white and on GitHub's dark background and looked at (EXECUTED).

The font file came from the owner's machine (`~/Library/Fonts`). IBM Plex is published under the SIL Open Font License 1.1, which licenses the font software; an outline drawn from it into an image carries no font. No font file is in the repository.
