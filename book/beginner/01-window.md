# Chapter 1 — Dependencies and the window

**Code:** [`code/beginner/tutorial1-window`](https://github.com/asdf-hash/learn-wgpu-rust-ch1/tree/main/code/beginner/tutorial1-window) · **Upstream:** [Dependencies and the window](https://sotrh.github.io/learn-wgpu/beginner/tutorial1-window/)

This chapter is the same program as the upstream chapter, reordered to match how
[Learn WebGPU](https://eliemichel.github.io/LearnWebGPU/) teaches:

1. **Theory** — the ideas the code is made of, before you see it.
2. **Setup** — what goes in `Cargo.toml` and why.
3. **Line by line** — small snippets, in the order a program is built, each one
   explained as you meet it.
4. **Cheat sheet** — Rust constructs used here, mapped onto C++.

Read the theory once, then work through the snippets. The full file at the end should
look obvious in retrospect; that is the test of the ordering.

---

## 0. What you are building

At the end of this chapter you run `cargo run` and get a plain OS window that you can
move, resize and close. Pressing `Esc` also closes it.

Nothing is drawn. There is no triangle, no clear color, not even a deliberate black
fill: the window's pixels are whatever your compositor decides to show for a window
that has never presented an image. On some Wayland compositors that means you may see
very little at all until chapter 2 starts presenting frames.

That is deliberate. This chapter is about the **platform layer**. The GPU enters in
chapter 2, and by then you will know exactly which object owns what.

---

## 1. Theory

### 1.1 A GPU API knows nothing about windows

`wgpu` is a GPU API. It talks to drivers and devices; it does not create windows, handle
keyboard input, or know what a "title bar" is. To display anything it needs a
**surface**: an object that wraps a *native window handle* and represents the set of
images the OS will show on screen.

That handle is passed across a boundary defined by the
[`raw-window-handle`](https://github.com/rust-windowing/raw-window-handle) crate. Any
windowing library that implements it can feed `wgpu`. So the order is forced:

```
window (winit)  ──raw-window-handle──▶  surface (wgpu)  ──▶  images on screen
```

This chapter builds the left side of that arrow with [winit](https://docs.rs/winit), the
same windowing library the reference tutorial uses. You could use `SDL2`, `glfw` or a
platform API instead; nothing in wgpu cares.

> **Rust for C++ devs — crates.** A *crate* is what Cargo builds: roughly a C++
> translation unit with enforced module boundaries. Adding one to `Cargo.toml` is like
> adding a dependency to CMake/vcpkg, except the compiler reads the dependency's
> metadata directly — there are no headers to install, `#include`, or keep in sync.

### 1.2 The five objects you are about to meet

Even though this chapter only creates a window, it helps to have the whole map before
you start walking. These are the objects chapter 2 will build, in this order:

```
        your code (CPU)                              GPU
 ┌────────────────────────────────────────────────────────────┐
 │  Instance        entry point: enumerates backends           │
 │    └── Adapter   one physical device + driver  ────────────▶│
 │          └── Device   your logical connection               │
 │                └── Queue   command/data submission ────────▶│
 │  Surface ◀── Window (winit, this chapter)   images to present│
 └────────────────────────────────────────────────────────────┘
```

| Object | Job | Vulkan equivalent (for orientation) |
|---|---|---|
| `Instance` | Entry point; picks backends (Vulkan/Metal/DX12/GL) | `VkInstance` |
| `Adapter` | A concrete GPU + driver you can use | `VkPhysicalDevice` |
| `Device` | Your logical connection to that adapter | `VkDevice` |
| `Queue` | Where you submit command buffers and buffer writes | `VkQueue` |
| `Surface` | The OS window's chain of presentable images | `VkSurfaceKHR` + swapchain |

Keep two timelines in mind, as Learn WebGPU puts it: the **content timeline** (your CPU
code, this whole chapter) and the **queue timeline** (work the GPU executes later). The
only thing that crosses between them in chapter 2 is the queue.

> **Rust for C++ devs — no inheritance.** None of these types derive from a common
> `GPUObject` base class. They are separate structs, and relationships are expressed by
> methods that take or return them (`adapter.request_device(...)`). Rust has no
> inheritance at all; shared behavior comes from traits, which are closer to C++20
> concepts plus type-safe interfaces.

### 1.3 Control is inverted: the event loop

A graphics application does not run top to bottom. The OS owns the main loop and calls
*you* when something happens: the window was resized, a key went down, the compositor
wants a new frame, the user clicked close.

winit gives you that loop as an `EventLoop` plus a trait, `ApplicationHandler`, that you
implement. winit calls your methods:

```
main() → run() → EventLoop::run_app(&mut app)
                      │
                      ├── app.resumed(...)          ← app is live; create windows here
                      ├── app.window_event(...)     ← resize / key / redraw / close
                      ├── app.about_to_wait(...)    ← idle point
                      └── ...repeats until event_loop.exit()
```

Two consequences that explain most of the code:

- **You cannot create a window in `main`.** Windows must be created once the app is
  *resumed*. On desktop that happens immediately at startup; on mobile it also happens
  after returning from the background, when the OS has invalidated your graphical
  resources.
- **Nothing redraws unless you ask.** winit only sends `RedrawRequested` after
  `window.request_redraw()`. That is why `State::render` ends by requesting the next
  frame — it is the simplest possible "game loop".

### 1.4 Why winit's API looks like this now

Older winit versions gave you one giant closure: `event_loop.run(|event, _, control_flow| { ... })`.
Everything — your window, your renderer, your game state — had to live inside that
closure or in globals, and the closure could never return a value or be paused cleanly.

winit 0.30 replaced it with the trait you are about to implement:

```rust
let event_loop = EventLoop::new()?;
let mut app = App::new();
event_loop.run_app(&mut app)?;
```

Your state is a normal struct that the loop borrows mutably. The trait's methods are
callbacks into it. This is what makes suspend/resume on Android and iOS expressible:
`resumed` and `suspended` are just methods, and "the app is between them" is just an
`Option<State>`.

Note that the loop hands you an `&ActiveEventLoop` on every callback. It is a borrow,
valid only for that call: you may call `create_window`, `exit` or `request_redraw`
through it, but you cannot store it in your struct. Rust's lifetimes enforce what a C++
API would only document.

> **Rust for C++ devs — traits.** `trait` is a set of method signatures. `impl Trait for Type`
> says "Type satisfies Trait". It is like deriving from an abstract base class, except
> (a) you can implement a trait for a type you did not write, (b) there is no data in the
> trait, and (c) dispatch is static unless you explicitly ask for `dyn Trait`.
> Traits can provide default method bodies; implementors override what they need.

### 1.5 The four decisions baked into the file

The shape of `App` and `State` is not arbitrary. Four constraints produce it, and
knowing them now means the snippets later need no "and here is why we did that"
afterthought:

1. **`window: Arc<Window>`** — two owners need the window. `State` needs it for
   `request_redraw` and, in chapter 2, to create the surface; the surface must also keep
   the window alive. `Window` is not `Clone`, so it is wrapped in a reference-counted
   pointer (`Arc`) and cloned cheaply.
2. **`state: Option<State>`** — `State` cannot exist before `resumed`, but `App` must
   exist before the loop starts. `Option` is Rust's "maybe absent", checked at every use.
3. **`async fn State::new`** — asking the GPU for an adapter and a device is
   asynchronous, even on desktop. Chapter 2 needs `.await` inside `new`, so the signature
   is async from the start.
4. **`pollster::block_on(...)`** — `resumed` is a synchronous callback, so something has
   to drive that future to completion right there. `pollster` is a tiny executor that
   blocks the current thread until the future finishes. (On the web there is no blocking,
   so the reference tutorial routes the future through an `EventLoopProxy` instead; see
   the appendix.)

---

## 2. Setting up the project

```sh
cargo new tutorial1-window
```

`Cargo.toml`:

```toml
[package]
name = "tutorial1-window"
version = "0.1.0"
edition = "2021"

[dependencies]
anyhow = "1.0"
winit = "0.30"
env_logger = "0.10"
log = "0.4"
pollster = "0.3"
```

`wgpu` is deliberately absent. This chapter never touches it, and Cargo warns about
unused dependencies, so it arrives at the top of chapter 2 instead.

| Crate | Why it is here |
|---|---|
| `winit` | Creates the window and runs the event loop. The whole chapter. |
| `anyhow` | `anyhow::Result<T>` = `Result<T, anyhow::Error>`: one catch-all error type so `run()` can propagate several different error types with `?`. |
| `env_logger` | Installs the `log` backend; without it, wgpu's real error messages (which go through `log`) are swallowed and you get only a generic panic. |
| `log` | The logging facade behind `env_logger`; used directly in the exercises. |
| `pollster` | Blocks on the async `State::new` until it finishes. |

Two details worth knowing:

- `edition = "2021"` selects the language edition *and* Cargo's v2 feature resolver, which
  `wgpu` (added in chapter 2) requires. Without it (e.g. edition 2018 without
  `resolver = "2"`) feature unification can go wrong and `wgpu` may fail to build.
- `name = "tutorial1-window"` has a hyphen, but the code imports `tutorial1_window`. Cargo
  converts hyphens to underscores for the crate name, because `-` is subtraction in Rust.

A recent `cargo new` may default to edition 2024 and derive `Cargo.lock` from that; this
project uses 2021 to match the reference tutorial. Either edition compiles this chapter,
as long as the resolver is v2 (the default in both).

> **Rust for C++ devs — no headers, no link order.** Rust compiles the whole crate as one
> unit of name resolution: there are no forward declarations, no `#include`, and no
> "declared here, defined there" mismatch. `Cargo.toml` is both the build file and the
> dependency manifest.

---

## 3. The code, line by line

What follows is [`src/lib.rs`](https://github.com/asdf-hash/learn-wgpu-rust-ch1/blob/main/code/beginner/tutorial1-window/src/lib.rs), in the order it is written. Line numbers
refer to that file.

### 3.1 Imports — `src/lib.rs:1-9`

```rust
use std::sync::Arc;

use winit::{
    application::ApplicationHandler,
    event::*,
    event_loop::{ActiveEventLoop, EventLoop},
    keyboard::{KeyCode, PhysicalKey},
    window::{Window, WindowId},
};
```

- `use std::sync::Arc;` — `std` is the standard library crate, `sync` a module inside it,
  `Arc` a type. `::` is scope resolution, as in C++.
  `Arc` = *atomically reference counted*, the `std::shared_ptr` equivalent.
- `use winit::{ ... };` — one `use` with a brace group is shorthand for five separate
  `use` statements; it saves repeating the `winit::` prefix.
- `application::ApplicationHandler` — the trait implemented at line 47.
- `event::*` — imports every name in `winit::event`, most importantly `WindowEvent` and
  `KeyEvent`. This is `using namespace winit::event;` with two differences: it applies only
  to this module, and it imports *items*, not nested modules.
- `event_loop::{ActiveEventLoop, EventLoop}` — the loop you create (`EventLoop`) and the
  borrow handed to each callback (`ActiveEventLoop`).
- `keyboard::{KeyCode, PhysicalKey}` — `KeyCode::Escape` is a *physical* key: the position
  on the keyboard, independent of layout. `PhysicalKey` is the enum that either has a
  known code or an unidentified native scancode.
- `window::{Window, WindowId}` — the window handle, and the ID winit tags events with
  (relevant only once you have more than one window).

> **Rust for C++ devs — modules.** `mod` declarations build a tree; `use` only creates
> aliases. Nothing is textually included, so declaration order inside a file is
> irrelevant, and two modules may each define `State` without collision.

### 3.2 The state struct — `src/lib.rs:11-14`

```rust
/// Holds everything that must survive between frames.
pub struct State {
    window: Arc<Window>,
}
```

- The `///` comment is a **doc comment**. It is attached to the item and rendered by
  `cargo doc`; `//` would be an ordinary comment. C++ equivalent: `///` Doxygen comments,
  but here the compiler keeps them in the crate metadata.
- `pub` makes the struct visible outside the crate. Visibility in Rust is per item, and
  private is the default — there is no `public:` section that stays in effect until
  changed. (The fields stay private even though the struct is `pub`; each field would
  need its own `pub`.)
- One field, `window`, of type `Arc<Window>`: shared ownership of the window handle.
- `State` has no methods *declared* in it. Data and behavior are separate: the struct is
  the data, `impl` blocks below add behavior.

Why `Arc` and not just `Window`: winit's `Window` owns an OS resource and is not `Clone`.
Chapter 2 needs to hand a copy to `wgpu::Instance::create_surface` while keeping one in
`State`, and the surface must keep the window alive for as long as it exists. `Arc` gives
shared ownership with a stable address — cloning bumps a refcount, it does not copy the
window.

> **Rust for C++ devs — `Arc<T>`.** It is `std::shared_ptr<T>` with an atomic counter, so
> it is usable across threads. Deref coercion means `self.window.request_redraw()` calls
> straight through to `Window`, just like `ptr->method()` through a smart pointer. The
> difference from C++: reference cycles are still a leak, and there is a separate `Weak`
> for breaking them, same as `std::weak_ptr`.

### 3.3 Constructing it, asynchronously — `src/lib.rs:16-23`

```rust
impl State {
    /// Build the render state for `window`.
    ///
    /// `async` even though this body awaits nothing yet: the next chapter
    /// asks the GPU for a device, and that request is asynchronous.
    pub async fn new(window: Arc<Window>) -> anyhow::Result<Self> {
        Ok(Self { window })
    }
```

- `impl State { ... }` opens the block of methods for the type. There is no constructor
  syntax and no destructor to write; `new` is only a naming convention, and an *associated
  function* (no `self` parameter), called as `State::new(...)`.
- `pub async fn new(...)` — `async` means the function does not run when called; it
  returns an opaque future that must be `.await`ed or driven by an executor. Today the
  body is trivial, but the signature is the one chapter 2 needs.
- `window: Arc<Window>` — the parameter has the same name as the field, which is legal and
  idiomatic. Types are mandatory in signatures; C++'s `auto` parameters have no analogue
  here.
- `-> anyhow::Result<Self>` — the return type. `Result<T, E>` is an enum with variants
  `Ok(T)` and `Err(E)`; `anyhow::Result<T>` fixes `E` to `anyhow::Error`. `Self` is an
  alias for the type in the surrounding `impl` — here `State`.
- `Ok(Self { window })` — constructs a `State` with `window: window`. The shorthand is
  called *field init shorthand*: when the variable has the field's name, the `: window`
  can be omitted.
- The function is the tail expression of the block: no `return` keyword, no semicolon.
  The last expression *is* the return value.

> **Rust for C++ devs — `Result` instead of exceptions.** Nothing throws. A function that
> can fail says so in its type, and callers either handle the `Err` variant or use `?` to
> propagate it. `anyhow::Error` is a type-erased error (like `std::exception_ptr`) that
> prints a backtrace with `{:?}`. `unwrap()` is the "I assert this cannot fail" escape
> hatch: it panics on `Err`, which is an abort, not a catchable exception in normal use.

> **Rust for C++ devs — `async`.** An `async fn` compiles to a state machine, like a C++20
> coroutine, but Rust's standard library ships no executor. `pollster::block_on` is that
> executor here: it polls the future until it is ready, on the current thread. No thread
> is spawned, and `.await` is not a context switch.

### 3.4 The two callbacks that do nothing yet — `src/lib.rs:25-33`

```rust
    /// Called whenever the window's drawable size changes, in pixels.
    pub fn resize(&mut self, _width: u32, _height: u32) {
        // Chapter 2: reconfigure the surface with the new size.
    }

    /// Called once per frame. For now it only asks for the next frame.
    pub fn render(&mut self) {
        self.window.request_redraw();
    }
```

- `&mut self` — a mutable borrow of the instance: a non-`const` member function. `&self`
  would be a `const` member function. Rust also has `self` (by value, consumes the
  object), which is how builder methods and `Drop` work.
- `_width`, `_height`: the leading underscore marks a parameter as intentionally unused,
  which suppresses the unused-variable warning. The types are `u32`, i.e. `uint32_t`;
  winit reports *physical* pixels here, not logical points.
- `resize` is a no-op with a comment: in chapter 2 it reconfigures the surface so its
  images match the new size. Ignoring it today is safe because nothing is drawn.
- `self.window.request_redraw()` — method call through the `Arc`, auto-deref to `Window`.
  `request_redraw` does not draw; it asks winit to deliver `WindowEvent::RedrawRequested`
  as soon as convenient.
- `render` calling `request_redraw` is what makes the window redraw continuously: each
  frame schedules the next. Delete that line and the window only redraws when the OS
  forces it (resize, expose).

> **Rust for C++ devs — no overloading.** There is exactly one `new`, one `resize`, one
> `render` per type. Rust has no default arguments either, which is why winit offers
> `Window::default_attributes()` and chainable `with_*` methods instead of a 20-argument
> constructor with defaults.

### 3.5 The app struct — `src/lib.rs:36-39`

```rust
/// The winit-facing half of the app: it owns the window and our `State`.
pub struct App {
    state: Option<State>,
}
```

- `Option<State>` is `Some(State)` or `None`. It is the "not yet created" marker: `App` is
  built before the event loop starts, the window only exists once `resumed` runs.
- It replaces a nullable pointer. The difference is enforcement: to reach the `State` you
  must go through a `match`, so the `None` case cannot be forgotten. There is no `nullptr`
  dereference in safe Rust.

> **Rust for C++ devs — `Option<T>`.** `std::optional<T>`, except the compiler forces you
> to handle emptiness before you can use the value. `None` and `Some(x)` are enum variants
> you match on, not booleans and pointers.

### 3.6 A trivial constructor — `src/lib.rs:41-45`

```rust
impl App {
    pub fn new() -> Self {
        Self { state: None }
    }
}
```

- `Self` as a return type means the type the `impl` block is for. Returning `Self` rather
  than `App` keeps the block copy-pasteable if the type is renamed.
- `Self { state: None }` — the field must be given a value; there is no "uninitialized but
  assigned later" state for a safe struct. No `Default` needed yet, though adding
  `#[derive(Default)]` and calling `App::default()` would work the same here.
- `pub fn new()` with no arguments would trigger a Clippy lint suggesting `Default`; it is
  written this way to mirror the reference tutorial's `App::new()`.

### 3.7 Implementing the trait — `src/lib.rs:47`

```rust
impl ApplicationHandler for App {
```

Read it as: "`App` implements the trait `ApplicationHandler`". This is the link between
your struct and winit's loop; `EventLoop::run_app(&mut app)` requires this trait.

`ApplicationHandler` is declared as `ApplicationHandler<T = ()>`, with a default type
parameter for "user events". Writing `ApplicationHandler for App` therefore means
`ApplicationHandler<()>`, which matches the `EventLoop<()>` created in `run()`.

The trait has two **required** methods — `resumed` and `window_event` — and several
**provided** ones with default bodies: `suspended`, `user_event`, `new_events`,
`device_event`, `about_to_wait`, `exiting`, `memory_warning`. We implement only what we
need. (The reference tutorial also implements `user_event`; that is web-only, see the
appendix.)

> **Rust for C++ devs — required vs provided.** Provided methods are like virtual
> functions with a default implementation in a base class; you override the ones you care
> about. Required ones are pure virtual. Unlike C++, the compiler will not let you
> *accidentally* hide a method with a slightly wrong signature: a mismatch is an error, not
> a silently uncalled function.

### 3.8 `resumed`: creating the window — `src/lib.rs:48-52`

```rust
    fn resumed(&mut self, event_loop: &ActiveEventLoop) {
        let attributes = Window::default_attributes();
        let window = Arc::new(event_loop.create_window(attributes).unwrap());
        self.state = Some(pollster::block_on(State::new(window)).unwrap());
    }
```

- `fn resumed(&mut self, event_loop: &ActiveEventLoop)` — the signature must match the
  trait exactly. `&ActiveEventLoop` is a borrow handed to you for this call only; storing
  it in `self` does not compile, which is the compiler enforcing "do not keep the loop".
- `Window::default_attributes()` — a plain `WindowAttributes` value: default title, no
  explicit size, visible. Chainable setters build on it:
  `Window::default_attributes().with_title("Ch 1")`. In older winit this was
  `WindowBuilder::new()`.
- `event_loop.create_window(attributes)` — returns `Result<Window, OsError>`; failure is
  a real possibility (no display server, denied permission). Here it is `unwrap`ped
  because `resumed` cannot return an error; a panic is the only way out.
- `Arc::new(...)` — wraps the window in the shared pointer from 3.2.
- `pollster::block_on(State::new(window))` — drives the async constructor to completion on
  this thread, yielding `anyhow::Result<State>`. The second `.unwrap()` unwraps *that*
  `Result`, so `self.state` receives a `State`.
- `self.state = Some(...)` — the `Option` becomes inhabited. Every later callback checks
  it before use.

Two `unwrap`s in one line is a lot, and worth reading as a sentence: "create the window,
or die; then build the state around it, or die". Chapter 2 replaces them with
`expect("...")` messages so a failure says what failed.

> **Rust for C++ devs — `unwrap` vs exceptions.** `unwrap()` on `Err` panics: unwinding
> (or abort, depending on profile), not a typed exception you can catch meaningfully.
> Panics are for bugs and unrecoverable situations. Expected failures travel as
> `Result` values; the trait callback gives us nowhere to return one, so this is the
> honest place for a panic.

### 3.9 `window_event`: the event loop body — `src/lib.rs:54-83`

```rust
    fn window_event(
        &mut self,
        event_loop: &ActiveEventLoop,
        _window_id: WindowId,
        event: WindowEvent,
    ) {
```

- Four parameters: your mutable state, the loop borrow, the ID of the window that sent the
  event, and the event itself.
- `event: WindowEvent` is taken **by value**. `WindowEvent` is an enum; moving it in is
  cheap (resize carries two `u32`s, keyboard carries a small event struct) and lets the
  patterns below bind fields without borrowing gymnastics.
- `_window_id` is unused: with one window there is nothing to dispatch on. It becomes
  relevant with multiple windows, or with child windows/popups.

#### 3.9.1 Get the state, or bail out — `src/lib.rs:60-63`

```rust
        let state = match &mut self.state {
            Some(state) => state,
            None => return,
        };
```

- `&mut self.state` — borrow the `Option` mutably, without moving it out of `self`.
- `match` is an expression here: its value is bound to `state`. Both arms must have the
  same type, `&mut State`.
- `Some(state)` — matching a reference to an `Option` binds `state` as `&mut State`
  automatically ("match ergonomics": you do not write `&mut Some(ref mut ...)`).
- `None => return` — if no state exists yet, leave the callback. `return` has type `!`
  ("never"), which coerces to any type, so the arms type-check.
- The local `state` is a new binding, not the field: it borrows from `self.state` and
  stays alive for the rest of the function, since every arm below uses it. `event_loop` is
  a separate borrow that does not come from `self`, so using it here is fine.

> **Rust for C++ devs — why `match` instead of `if (ptr)`.** The borrow checker makes the
> check and the use one operation: you cannot test `self.state` and then have it become
> `None` before you use it, because the `&mut` borrow blocks any other access. This is the
> class of bug where C++ checks a pointer, calls something that resets it, then
> dereferences the stale pointer.

#### 3.9.2 Dispatching the event — `src/lib.rs:65-83`

```rust
        match event {
            WindowEvent::CloseRequested => event_loop.exit(),
            WindowEvent::Resized(size) => state.resize(size.width, size.height),
            WindowEvent::RedrawRequested => state.render(),
            WindowEvent::KeyboardInput {
                event:
                    KeyEvent {
                        physical_key: PhysicalKey::Code(code),
                        state: key_state,
                        ..
                    },
                ..
            } => match (code, key_state.is_pressed()) {
                (KeyCode::Escape, true) => event_loop.exit(),
                _ => {}
            },
            _ => {}
        }
```

- `match event` must be **exhaustive**: every `WindowEvent` variant either matches an arm
  or falls into the final `_`. There is no `default:` label and no fallthrough; arms are
  separated by commas, not `break`.
- `CloseRequested => event_loop.exit()` — the user clicked the close button. `exit()`
  asks the loop to stop after the current batch of events. It returns `()`, and so do all
  the other arms; a `match` used as a statement still needs its arms to agree on a type.
- `Resized(size)` — a *tuple variant*: `WindowEvent::Resized` carries one unnamed field,
  bound here as `size: PhysicalSize<u32>`. Then `size.width`/`size.height` are the new
  drawable dimensions in physical pixels.
- `RedrawRequested => state.render()` — winit is telling you it is a good time to draw.
  Today `render` only schedules the next redraw; chapter 2 puts the actual frame here.
- `KeyboardInput { event: KeyEvent { ... }, .. }` — a *struct variant* nested inside
  another struct pattern. `event` is the field holding a `KeyEvent`, and `..` means
  "ignore the remaining fields" (there are several: `logical_key`, `text`, `location`,
  `repeat`, `platform_specific`). The outer `..` ignores `is_synthetic` and the device id.
- `physical_key: PhysicalKey::Code(code)` — only match keys with a known physical code,
  binding the `KeyCode`. Keys the platform cannot identify fall into the `_` arm.
- `state: key_state` — the field is named `state`, the binding is renamed `key_state`.
  Important: in a pattern, the identifier before `:` is the *field name*; only the one
  after `:` becomes a new variable. Renaming avoids confusion with our own `state` local.
- `match (code, key_state.is_pressed())` — matching a **tuple**. This is the idiomatic
  way to handle "which key" and "pressed or released" together, like a `switch` over
  `std::pair` with structured bindings, but exhaustive.
- `(KeyCode::Escape, true) => event_loop.exit()` — Escape *pressed* quits. Release
  (`false`) falls through to `_`.
- `_ => {}` — do nothing for every other key and every other event (mouse, focus, scale
  factor changes, …). A no-op arm is an empty block, `{}`.

> **Rust for C++ devs — `match` is not `switch`.** It destructures, it is an expression,
> it has no fallthrough, and the compiler proves you covered every case. `_` is the
> catch-all; there is no `break`, and each arm can bind different parts of the value.

> **Rust for C++ devs — shadowing.** `let` can reuse an existing name, even with a
> different type: `let window = ...` inside `resumed` and `let state = match ...` here are
> new bindings, not assignments. Shadowing is scoped and immutable, and it is how Rust
> code converts a value in place without inventing names like `state_opt`.

### 3.10 Starting the loop — `src/lib.rs:86-93`

```rust
pub fn run() -> anyhow::Result<()> {
    env_logger::init();

    let event_loop = EventLoop::new()?;
    let mut app = App::new();
    event_loop.run_app(&mut app)?;
    Ok(())
}
```

- `anyhow::Result<()>` — the unit type `()` means "no meaningful value on success", the
  moral equivalent of `void`, but as a real type. So this is "either an error or nothing".
- `env_logger::init()` — installs the logger, reading `RUST_LOG` (e.g. `RUST_LOG=info`).
  Call it once, before anything that might log. Without it, `wgpu` logs its real
  diagnostics into the void and all you see is a generic panic.
- `EventLoop::new()?` — creates the loop, or propagates the error. The loop must be
  created on the main thread; on macOS in particular, creating it elsewhere is a hard
  error.
- `let mut app = App::new();` — `mut` is required because `run_app` takes `&mut app`.
  Bindings are immutable by default; mutation is opt-in and visible at the declaration.
- `event_loop.run_app(&mut app)?` — transfers control to winit. This call **blocks until
  the loop exits**, then returns `Result<()>`. Your `App` is borrowed for that entire
  time; you cannot touch it from outside, which is the ownership answer to "global app
  state".
- `Ok(())` — explicit success value; the tail expression of the function.

> **Rust for C++ devs — the `?` operator.** `expr?` means: if the value is `Err(e)`,
> return `Err(e.into())` from the enclosing function immediately; otherwise unwrap the
> `Ok` value and continue. It is like a `try` block compressed to one character, with an
> implicit conversion between error types. It only works in functions returning
> `Result` (or `Option`).

### 3.11 The binary — `src/main.rs`

```rust
use tutorial1_window::run;

fn main() {
    run().unwrap();
}
```

- A package can contain both a library (`src/lib.rs`) and a binary (`src/main.rs`). Cargo
  builds the library as crate `tutorial1_window` and the binary as a *separate* crate that
  depends on it. That is why `main.rs` must `use tutorial1_window::run;` — it is a
  different crate, not a different file in the same one.
- `fn main()` returns `()`, so it cannot use `?` on `run()`'s `Result`. `unwrap()` turns a
  startup failure into a panic with the error printed.
- Why the split at all: the reference tutorial needs `crate-type = ["cdylib", "rlib"]` in
  `Cargo.toml` so the same code can be compiled to WebAssembly. Keeping `run()` in the
  library also makes it testable and lets examples reuse it. The native-only version here
  does not need `[lib] crate-type`, but the layout is kept.

---

## 4. Running it

```sh
cargo run
```

What you should get: a window with winit's default title, which you can move and resize.
Closing it, or pressing `Esc`, ends the program.

If something goes wrong:

| Symptom | Likely cause |
|---|---|
| `error: linker 'cc' not found` | No C toolchain: install `build-essential` / Xcode command line tools. |
| Build fails on `xkbcommon` or Wayland | Missing dev packages: `libxkbcommon-dev`, `libwayland-dev` on Debian/Ubuntu. winit's `x11` and `wayland` features are enabled by default. |
| `Failed to initialize any backend` / panic in `create_window` | No display server (SSH without X forwarding, headless CI, container). A window cannot be created there. |
| Window appears then vanishes | `run_app` returned early; check the `Result` instead of `unwrap`ping it. |
| Window never redraws after being covered | Expected if you removed `request_redraw()` from `render`. |
| Nothing appears at all on Wayland | The window has never presented a buffer. Chapter 2 fixes this; until then the compositor may show nothing. |

`RUST_LOG=debug cargo run` turns on winit's and wgpu's logging. It is the first thing to
try whenever a graphics program "does nothing".

---

## 5. The call flow, end to end

```
main()                       src/main.rs
 └─ run()                    src/lib.rs:86
     ├─ env_logger::init()
     ├─ EventLoop::new()?
     └─ run_app(&mut app) ──▶ winit takes over
          ├─ App::resumed          → create window (Arc) → State::new (async, block_on)
          ├─ App::window_event     → Resized        → State::resize
          │                        → RedrawRequested→ State::render → request_redraw()
          │                        → KeyboardInput  → Esc pressed → exit()
          │                        → CloseRequested → exit()
          └─ (loop ends) ────────▶ run_app returns → run() returns Ok(())
```

Everything the GPU will do later hangs off `State::render`. That is the seam this chapter
exists to create.

---

## 6. Appendix: what the web build adds

The reference tutorial compiles the same program to WebAssembly. If you do not care about
the browser yet, skip this; nothing later in the guide requires it.

The differences are all behind compile-time switches:

| Piece | Purpose |
|---|---|
| `#[cfg(target_arch = "wasm32")]` | Rust's `#ifdef`: the item exists only for that target. Used on the imports, the `proxy` field, and the `console_log` init. |
| `[lib] crate-type = ["cdylib", "rlib"]` | Produce a C-ABI dynamic library for wasm-bindgen as well as a normal Rust library. |
| `EventLoopProxy<State>` | `resumed` cannot block on the web, so the future is spawned with `wasm_bindgen_futures::spawn_local` and sends the finished `State` back as a *user event*; `App::user_event` receives it. That is why the trait is `ApplicationHandler<State>` there. |
| `console_log`, `console_error_panic_hook` | Send `log` output and panic messages to the browser console. |
| `WindowAttributesExtWebSys::with_canvas` | Point winit at an existing `<canvas>` element instead of creating a window. |
| `wasm-pack build --target web` | Bundles the result plus the generated JS glue. |

Our `Cargo.toml` and `src/lib.rs` omit all of this on purpose, so the native code you read
has no `cfg` noise. Add it back from the upstream chapter if and when you target the web.

---

## 7. Rust ↔ C++ cheat sheet for this chapter

| Concept | Rust here | C++ analogue |
|---|---|---|
| Immutable binding | `let x = 1;` | `const auto x = 1;` |
| Mutable binding | `let mut x = 1;` | `auto x = 1;` |
| Shared ownership | `Arc<Window>` | `std::shared_ptr<Window>` |
| Maybe-absent value | `Option<State>` | `std::optional<State>` / pointer |
| Fallible function | `-> anyhow::Result<T>` | `T` + exceptions / `expected<T,E>` |
| Propagate error | `expr?` | `try { } catch` rethrow |
| Assert success | `.unwrap()` / `.expect("msg")` | `assert` / `std::terminate` |
| Interface | `trait ApplicationHandler` | abstract base class / concept |
| Implement interface | `impl Trait for App` | `class App : public Trait` |
| Const method | `fn f(&self)` | `void f() const` |
| Mutating method | `fn f(&mut self)` | `void f()` |
| Static method | `fn new() -> Self` + `Type::new()` | `static Type make()` |
| Path / import | `use winit::event::*;` | `#include` + `using namespace` |
| Conditional compilation | `#[cfg(target_arch = "wasm32")]` | `#ifdef` |
| Branch + destructure | `match` | `switch` + `std::visit` |
| Int sizes | `u32`, `usize` | `uint32_t`, `size_t` |
| Destructor | `impl Drop` | `~T()` |
| Namespacing | `mod` + `use` | `namespace` + `using` |

---

## 8. Exercises

1. **Title and size.** Give the window a title and an initial size:
   `Window::default_attributes().with_title("Chapter 1").with_inner_size(...)`.
   You will need `winit::dpi::LogicalSize`.
2. **Log resizes.** In `State::resize`, log the dimensions (`log::info!`). Run with
   `RUST_LOG=info`. Confirm the values are physical pixels and watch them change when you
   drag the window between monitors with different scale factors.
3. **Fullscreen on F11.** Add a `fullscreen: bool` field to `State`, and in the key match
   call `window.set_fullscreen(Some(Fullscreen::Borderless(None)))` or
   `set_fullscreen(None)`. What happens to the redraw rate?
4. **Key echo.** Change the keyboard arm to log the `KeyCode` for every key press instead
   of only handling Escape. Notice which keys never produce `PhysicalKey::Code`.

---

## 9. What's next

First, add `wgpu = "30.0"` to `[dependencies]`. Chapter 1 does not use it, so it is not
in the manifest yet (an unused dependency is a warning).

Chapter 2 turns the window into something drawable:

1. `Instance::new(InstanceDescriptor::default())` — the entry point.
2. `instance.create_surface(window.clone())?` — wrap the window handle. This is the first
   place the `Arc` from 3.2 pays off.
3. `instance.request_adapter(&RequestAdapterOptions { compatible_surface: Some(&surface), .. }).await?`
   — pick a GPU. In wgpu 31 this returns `Result<Adapter, RequestAdapterError>`, so `?`
   works directly.
4. `adapter.request_device(...).await?` — get `(Device, Queue)`.
5. `surface.configure(...)` in `resize`, and a `render` that acquires the next image,
   records a clear pass, and presents it.

The chapter closes the loop with `render`: instead of only calling `request_redraw`, it
submits a command buffer to the queue — the first time your code crosses from the content
timeline into the queue timeline.

---

### Credits

Code and chapter outline: [Learn Wgpu](https://github.com/sotrh/learn-wgpu) by Benjamin
Hansen (sotrh). Teaching structure: [Learn WebGPU for C++](https://github.com/eliemichel/LearnWebGPU)
by Élie Michel.

---

[Next: The Surface →](02-surface.md)
