# Learn Wgpu, the readable way

Source for the tutorial site: **https://asdf-hash.github.io/learn-wgpu-rust-ch1/**

A rewrite of [Learn Wgpu](https://sotrh.github.io/learn-wgpu/) in the style of
[Learn WebGPU for C++](https://eliemichel.github.io/LearnWebGPU/): theory first, then the
code in small pieces explained line by line, with Rust notes for readers coming from C++.

All 13 chapters (9 beginner + 4 intermediate) are rewritten. The original text dumps a
listing and then summarizes it; these pages never show code before the concept it
implements, and never leave a line unexplained.

## Layout

```
book/                       site content (MkDocs)
  index.md                  landing page
  how-to-read.md            notation and prerequisites
  rust-for-cpp.md           the Rust/C++ reference page
  beginner/01..09-*.md      chapters 1-9
  intermediate/10..13-*.md  chapters 10-13
  assets/extra.css
mkdocs.yml                  site config and navigation
code/beginner/tutorial1-window/
                            the one runnable crate kept in this repo (typechecked)
STYLE.md                    internal style guide for chapters
.github/workflows/pages.yml build + deploy to GitHub Pages
```

Runnable code for chapters 2-13 is linked at the top of each page to the upstream
repository rather than forked here: the goal is to explain that code, not to maintain
thirteen copies of it. `wgpu` 31.0, `winit` 0.30.

## Local preview

```sh
python3 -m venv .venv
.venv/bin/pip install mkdocs-material==9.8.2
.venv/bin/mkdocs serve
```

Then open <http://127.0.0.1:8000>. A strict build, which is what CI runs:

```sh
.venv/bin/mkdocs build --strict
```

## Deployment

Pushing to `main` runs `.github/workflows/pages.yml`, which builds the site and publishes
it with GitHub Pages.

One-time setup in the repository: **Settings → Pages → Build and deployment → Source:
GitHub Actions**. After the first successful run the site is at
`https://asdf-hash.github.io/learn-wgpu-rust-ch1/`.

## Credits and license

Code and chapter order: [sotrh/learn-wgpu](https://github.com/sotrh/learn-wgpu), MIT,
© Benjamin Hansen. Teaching structure: [Learn WebGPU for C++](https://github.com/eliemichel/LearnWebGPU),
© Élie Michel. The rewritten prose is MIT as well; see [Credits](book/credits.md).
Not affiliated with the upstream project.
