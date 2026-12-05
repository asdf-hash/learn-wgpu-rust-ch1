# Credits

This site is a teaching rewrite, not an original work.

## Where the material comes from

- **[Learn Wgpu](https://github.com/sotrh/learn-wgpu)** by **Benjamin Hansen (sotrh)** —
  chapter structure, order of topics, and the example code that every page explains.
  [Read the original](https://sotrh.github.io/learn-wgpu/).
- **[Learn WebGPU for C++](https://github.com/eliemichel/LearnWebGPU)** by **Élie Michel** —
  the teaching structure this rewrite follows: concept first, then the code in small,
  explained pieces.

## License

The upstream Learn Wgpu code and text are MIT licensed:

```text
MIT License

Copyright (c) 2020 Benjamin Hansen

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

The rewritten explanations and the site itself are released under the same MIT terms.
The `wgpu` and `winit` crates have their own licenses (MIT/Apache-2.0); see their
repositories.

## What was changed

- Chapters are reordered: theory before code, then code in build order with a bullet per
  line, instead of one listing followed by a summary.
- The walkthrough is native-first. WebAssembly-only branches are collected into a short
  "Web notes" section at the end of each chapter instead of being interleaved.
- Rust syntax notes for C++ readers, and a [Rust for C++](rust-for-cpp.md) reference page,
  were added.
- The prose was rewritten; the example code is adapted from upstream.

## Not affiliated

This project is not endorsed by or affiliated with the upstream Learn Wgpu project or its
author.
