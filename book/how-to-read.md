# How to read this

## Who it is for

You know C++, not Rust, and want to learn GPU programming with `wgpu`. Rust is explained
where the code needs it. No graphics experience is assumed; OpenGL or Vulkan knowledge
translates, and [chapter 1](beginner/01-window.md) maps the objects onto their Vulkan
equivalents.

## What you need

```sh
rustup toolchain install stable   # rustc + cargo
```

A GPU and a desktop session. Chapters 1–9 open a window, so a headless server will not get
you far.

## The shape of a chapter

| Section | What happens there |
|---|---|
| **What this chapter adds** | The visible result and the new concepts. |
| **Before you start** | What earlier code it builds on. |
| **Theory** | Prose and diagrams only. |
| **The code, in order** | A small snippet, then a bullet per line. |
| **Putting it together** | How the pieces connect at runtime. |
| **Run it** | What you should see. |
| **Web notes** | Only if the wasm build differs. |
| **Exercises** | Small changes that use what you read. |
| **What's next** | The next chapter. |

## Conventions

- **Code fences** are labelled `rust`, `wgsl`, `toml` or `text` (output and diagrams).
- **Snippets are excerpts**, in the order you would add them. Where abridged, they say so.
- **`// ...`** means unchanged code from the previous chapter.
- **Bullets after a snippet** name the symbol they explain.
- **`Rust for C++` boxes** are block quotes; skip them if the syntax is obvious.
- **`src/lib.rs:12`** refers to the chapter's crate under `code/` in the
  [repository](https://github.com/asdf-hash/learn-wgpu-rust-ch1), not to the snippet.

## Where the runnable code is

Only chapter 1's crate lives here
([`code/beginner/tutorial1-window`](https://github.com/asdf-hash/learn-wgpu-rust-ch1/tree/main/code/beginner/tutorial1-window)).
Other chapters link the upstream crate at the top of the page, and the snippets come from
that code.

## Versions

`wgpu` 31.0, `winit` 0.30, Rust edition 2021. API details move between `wgpu` releases;
`request_adapter` and `request_device` are the usual casualties. No nightly needed.

## If you get stuck

1. `RUST_LOG=info cargo run` — `wgpu` logs real errors through `log`; without a logger you
   only see a generic panic.
2. Read the validation message: it names the binding, entry point or format that is wrong.
3. Check the version first when something does not compile.

## Rust resources

- [The Rust Book](https://doc.rust-lang.org/book/) — chapters 4, 6, 10 and 13 cover
  everything here.
- [docs.rs/wgpu](https://docs.rs/wgpu) — the API reference.
