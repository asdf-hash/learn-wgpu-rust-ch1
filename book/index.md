# Learn Wgpu, the readable way

A rewrite of [Learn Wgpu](https://sotrh.github.io/learn-wgpu/) in the style of
[Learn WebGPU for C++](https://eliemichel.github.io/LearnWebGPU/): theory first, then small
snippets explained line by line. Written for C++ programmers new to Rust.

## The contract

1. **Theory before code:** concepts first.
2. **Code in build order**, one bullet per line.
3. **Every line in a snippet is explained.**
4. **Rust notes for C++:** ownership, `Option`, traits, `?`, `async`.
5. **Native-first:** WebAssembly notes at the end of each chapter.

## Start here

- [How to read this](how-to-read.md)
- [Chapter 1 — Dependencies and the window](beginner/01-window.md)
- [Rust for C++](rust-for-cpp.md)

## Chapters

### Beginner

| # | Chapter | Result |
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

| # | Chapter | Result |
|---|---|---|
| 10 | [Working with Lights](intermediate/10-lighting.md) | Point and directional lighting |
| 11 | [Normal Mapping](intermediate/11-normals.md) | Surface detail from a texture |
| 12 | [A Better Camera](intermediate/12-camera.md) | A free-flying, mouse-driven camera |
| 13 | [High Dynamic Range Rendering](intermediate/13-hdr.md) | HDR target, tone mapping, skybox |

## Versions

| Component | Version |
|---|---|
| `wgpu` | **31.0** |
| `winit` | **0.30** |
| Rust edition | 2021 |
| Platform | Windows, macOS, Linux (native) |

## What this is not

Not the upstream project. Code and chapter order come from
[Learn Wgpu](https://github.com/sotrh/learn-wgpu) (MIT, © Benjamin Hansen); the structure
follows [Learn WebGPU for C++](https://github.com/eliemichel/LearnWebGPU) (© Élie Michel).
See [Credits](credits.md).
