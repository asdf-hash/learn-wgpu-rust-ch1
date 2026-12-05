# Learn Wgpu, the readable way

A rewrite of the [Learn Wgpu](https://sotrh.github.io/learn-wgpu/) tutorial in the style of
[Learn WebGPU for C++](https://eliemichel.github.io/LearnWebGPU/): **theory first, then
the code in small pieces, each one explained as you meet it** — never a wall of code
followed by an after-the-fact summary. Written for readers who know C++ and are new to
Rust, so Rust syntax gets its own notes throughout.

## The contract every chapter follows

1. **Theory before code.** What the objects are, what the GPU or the OS is doing, and why
   the API is shaped the way it is — before a single line.
2. **Code in build order.** Snippets are small, appear in the order you would type them,
   and each one is followed by a bullet per line or per small group of lines.
3. **Nothing left as an exercise in reading.** If a line is in the snippet, it is
   explained.
4. **Rust for C++ notes.** Ownership, `Option`, traits, `?`, `async`, `Arc`, pattern
   matching — mapped onto the C++ thing you already know.
5. **Platform noise kept out of the way.** The walkthrough is native-first. WebAssembly
   differences get a short section at the end of each chapter instead of `#[cfg]`
   branches woven through every snippet.

## Start here

- [How to read this](how-to-read.md) — notation, versions, and what the snippets are.
- [Chapter 1 — Dependencies and the window](beginner/01-window.md)
- [Rust for C++](rust-for-cpp.md) — the reference page, if you want it up front.

## Chapters

### Beginner

| # | Chapter | What you end up with |
|---|---|---|
| 1 | [Dependencies and the window](beginner/01-window.md) | A window and an event loop |
| 2 | [The Surface](beginner/02-surface.md) | A GPU device and a cleared window |
| 3 | [The Pipeline](beginner/03-pipeline.md) | A triangle |
| 4 | [Buffers and Indices](beginner/04-buffer.md) | Geometry on the GPU |
| 5 | [Textures and Bind Groups](beginner/05-textures.md) | A textured quad |
| 6 | [Uniform Buffers and a 3D Camera](beginner/06-uniforms.md) | A spinning 3D scene |
| 7 | [Instancing](beginner/07-instancing.md) | Many objects, one draw call |
| 8 | [The Depth Buffer](beginner/08-depth.md) | Correct overlap in 3D |
| 9 | [Model Loading](beginner/09-models.md) | A loaded mesh |

### Intermediate

| # | Chapter | What you end up with |
|---|---|---|
| 10 | [Working with Lights](intermediate/10-lighting.md) | Point and directional lighting |
| 11 | [Normal Mapping](intermediate/11-normals.md) | Surface detail from a texture |
| 12 | [A Better Camera](intermediate/12-camera.md) | A free-flying, mouse-driven camera |
| 13 | [High Dynamic Range Rendering](intermediate/13-hdr.md) | Bloom and tone mapping |

## Versions

| Component | Version |
|---|---|
| `wgpu` | **31.0** |
| `winit` | **0.30** |
| Rust edition | 2021 |
| Platform | Windows, macOS, Linux (native path) |

The tutorial tracks current upstream `master`, which moves quickly. When an API changes,
the chapter's page is what gets updated; the pinned version above is what the code was
written against.

## What this is not

This is not the upstream project and is not affiliated with it. It is a teaching
rewrite: the code and chapter order come from [Learn Wgpu](https://github.com/sotrh/learn-wgpu)
(MIT, © Benjamin Hansen), and the explanation structure follows
[Learn WebGPU for C++](https://github.com/eliemichel/LearnWebGPU) (© Élie Michel).
See [Credits](credits.md).
