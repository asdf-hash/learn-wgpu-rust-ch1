# How to read this

## Who it is for

You know C++ — classes, pointers, templates, RAII — and you want to learn GPU programming
with `wgpu`, but you do not know Rust yet. Every chapter assumes the C++ background and
teaches the Rust you need at the point where the code needs it.

No graphics experience is assumed. If you have written OpenGL or Vulkan before, the
concepts will feel familiar; the [chapter 1 theory](beginner/01-window.md) maps the wgpu
objects onto their Vulkan equivalents anyway.

## What you need installed

```sh
rustup toolchain install stable   # rustc + cargo
```

A machine with a GPU and a desktop session. There is no point running the first nine
chapters on a headless server: the whole application is a window with a swap chain.

## The shape of a chapter

Every chapter is built the same way, and the headings tell you which part you are in.

| Section | What happens there |
|---|---|
| **What this chapter adds** | One paragraph: the visible result, and the new concepts. |
| **Before you start** | The three or four things from earlier chapters the new code depends on. |
| **Theory** | Prose and diagrams only. No code you are expected to type yet. |
| **The code, in order** | Numbered subsections. Each has a small snippet, then a bullet per line. |
| **Putting it together** | How the new pieces connect at runtime. |
| **Run it** | What you should see, and how to tell it worked. |
| **Web notes** | Only if the WebAssembly build differs. |
| **Exercises** | Small changes that force you to use what you just read. |
| **What's next** | One paragraph linking the next chapter. |

## Conventions

- **Code fences** are labelled: `rust`, `wgsl`, `toml`, `text` (for output or diagrams).
- **Snippets are excerpts.** They show the lines under discussion, in the order you would
  add them — not necessarily contiguous lines of the final file. Where a snippet is
  abridged, it says so.
- **`// ...` in a snippet** means "unchanged code from the previous chapter".
- **Bullets after a snippet** name the symbol they explain: `` `device` — … ``. You should
  be able to read the snippet, then the bullets, and never need to guess.
- **`Rust for C++` boxes** are block quotes with a bold heading. Skip them if the syntax is
  already obvious; they never contain new graphics information.
- **Line numbers** (for example `src/lib.rs:12`) refer to the chapter's crate under
  `code/` in the [repository](https://github.com/asdf-hash/learn-wgpu-rust-ch1), not to the
  snippet.

## Where the runnable code is

Only chapter 1's crate lives in this repository
([`code/beginner/tutorial1-window`](https://github.com/asdf-hash/learn-wgpu-rust-ch1/tree/main/code/beginner/tutorial1-window)).
For every other chapter, the complete, runnable crate is the upstream one linked at the
top of the page — the tutorial's job is to explain it, not to fork it. The snippets you
see are taken from that code.

## A note on versions

`wgpu` changes its API between releases, sometimes in ways that invalidate older
tutorials. This site tracks upstream `master`: **wgpu 31.0**, **winit 0.30**, Rust edition
2021. If you are on an older `wgpu`, expect argument types to differ (`request_adapter`
and `request_device` in particular have changed shape several times).

The Rust language itself is stable; nothing here needs nightly.

## If you get stuck

1. Run with logging on: `RUST_LOG=info cargo run`. `wgpu` reports real errors through
   `log`, and without a logger installed you only see a generic panic.
2. Read the validation error. `wgpu` validation messages name the binding, the entry
   point or the format that is wrong. They are long but specific.
3. Check the version. Most "this does not compile" reports against tutorials are an API
   change between `wgpu` releases.

## Rust resources worth having open

- [The Rust Book](https://doc.rust-lang.org/book/) — chapters 4 (ownership), 6 (enums and
  matching), 10 (generics, traits, lifetimes) and 13 (iterators/closures) cover everything
  this tutorial uses.
- [docs.rs/wgpu](https://docs.rs/wgpu) — the API reference, searchable by type.
