# Chapter 1 — Dependencies and the window

**Code:** [`code/beginner/tutorial1-window`](https://github.com/asdf-hash/learn-wgpu-rust-ch1/tree/main/code/beginner/tutorial1-window) · **Upstream:** [Dependencies and the window](https://sotrh.github.io/learn-wgpu/beginner/tutorial1-window/)

Theory first, then the code in build order, one bullet per line, after
[Learn WebGPU](https://eliemichel.github.io/LearnWebGPU/).

---

## 0. What you are building

`cargo run` opens an empty window you can move, resize and close; `Esc` also quits.

Nothing is drawn: the pixels are whatever the compositor shows for a window that never
presented an image. This chapter is the platform layer.

---

## 1. Theory

### 1.1 A GPU API knows nothing about windows

`wgpu` does not create windows. It draws into a **surface**, which wraps a native window
handle passed through [`raw-window-handle`](https://github.com/rust-windowing/raw-window-handle).
The order is forced:

```
window (winit)  ──raw-window-handle──▶  surface (wgpu)  ──▶  images on screen
```

This chapter builds the left side with [winit](https://docs.rs/winit).

> **Rust for C++ devs — crates.** A crate is what Cargo builds: a compilation unit with
> enforced module boundaries. Adding one is like adding a CMake dependency, minus headers —
> the compiler reads its metadata directly.

### 1.2 The five objects you are about to meet

Chapter 2 builds these in this order:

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

| Object | Job | Vulkan |
|---|---|---|
| `Instance` | Entry point; picks backends (Vulkan/Metal/DX12/GL) | `VkInstance` |
| `Adapter` | A concrete GPU + driver | `VkPhysicalDevice` |
| `Device` | Your logical connection to that adapter | `VkDevice` |
| `Queue` | Submits command buffers and buffer writes | `VkQueue` |
| `Surface` | The window's chain of presentable images | `VkSurfaceKHR` + swapchain |

Two timelines: content (this CPU code) and queue (the GPU); only the queue crosses between them.

> **Rust for C++ devs — no inheritance.** These are separate structs, not subclasses of a
> `GPUObject`. Rust has no inheritance; shared behavior comes from traits.

### 1.3 Control is inverted: the event loop

The OS owns the main loop. winit calls your `ApplicationHandler` methods when something
happens:

```
main() → run() → EventLoop::run_app(&mut app)
                      │
                      ├── app.resumed(...)          ← app is live; create windows here
                      ├── app.window_event(...)     ← resize / key / redraw / close
                      ├── app.about_to_wait(...)    ← idle point
                      └── ...repeats until event_loop.exit()
```

- **Windows are created in `resumed`, not `main`.** On desktop once at startup; on mobile
  again after returning from the background.
- **Nothing redraws unless asked.** `RedrawRequested` follows `window.request_redraw()`,
  which is why `State::render` requests the next frame.

### 1.4 Why winit's API looks like this now

Older winit ran one closure holding all state; 0.30 uses a trait, so state is a normal
struct. That is what makes mobile suspend/resume expressible.

```rust
let event_loop = EventLoop::new()?;
let mut app = App::new();
event_loop.run_app(&mut app)?;
```

`&ActiveEventLoop` is a borrow valid for one call: you can create windows and exit through
it, but not store it. Lifetimes enforce that.

> **Rust for C++ devs — traits.** A trait is a set of method signatures; `impl Trait for
> Type` says the type satisfies it. Like an abstract base class, except you can implement
> it for foreign types, it holds no data, and dispatch is static unless you ask for
> `dyn Trait`.

### 1.5 The four decisions baked into the file

1. **`window: Arc<Window>`** — two owners need it (state and, later, the surface), and
   `Window` is not `Clone`.
2. **`state: Option<State>`** — no state can exist before `resumed`, but `App` must.
3. **`async fn State::new`** — GPU setup is asynchronous.
4. **`pollster::block_on(...)`** — `resumed` is synchronous; the tiny executor blocks on
   that future. (The web build uses an `EventLoopProxy` instead; see the appendix.)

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

`wgpu` is absent on purpose: this chapter never uses it, and unused dependencies warn.

| Crate | Why |
|---|---|
| `winit` | Window and event loop |
| `anyhow` | One error type so `run()` can propagate with `?` |
| `env_logger` | Installs the `log` backend; wgpu reports real errors through `log` |
| `log` | Logging facade; used in the exercises |
| `pollster` | Blocks on the async `State::new` |

- `edition = "2021"` — language edition and Cargo's v2 resolver, required by `wgpu` in
  chapter 2.
- `name = "tutorial1-window"` imports as `tutorial1_window`: `-` is subtraction.
- A recent `cargo new` may default to 2024; either edition works with resolver v2.

> **Rust for C++ devs — no headers.** One unit of name resolution: no forward
> declarations, no `#include`, no declaration/definition mismatch.

---

## 3. The code, line by line

What follows is [`src/lib.rs`](https://github.com/asdf-hash/learn-wgpu-rust-ch1/blob/main/code/beginner/tutorial1-window/src/lib.rs),
in the order it is written. Line numbers refer to that file.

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

- `use std::sync::Arc;` — `std` is the standard library crate, `sync` a module, `Arc` a type.
- `use winit::{ ... };` — one brace group instead of five `use` statements.
- `application::ApplicationHandler` — the trait implemented at line 47.
- `event::*` — every name in `winit::event`, notably `WindowEvent` and `KeyEvent`.
- `event_loop::{ActiveEventLoop, EventLoop}` — the loop you create and the per-callback borrow.
- `keyboard::{KeyCode, PhysicalKey}` — `Escape` as a physical key, independent of layout.
- `window::{Window, WindowId}` — the window handle and winit's event tag for it.

> **Rust for C++ devs — modules.** `mod` builds a tree; `use` only aliases. Nothing is
> textually included, so declaration order is irrelevant and names cannot collide across
> modules.

### 3.2 The state struct — `src/lib.rs:11-14`

```rust
/// Holds everything that must survive between frames.
pub struct State {
    window: Arc<Window>,
}
```

- `///` is a doc comment, kept in crate metadata and rendered by `cargo doc`.
- `pub` exposes the struct. Visibility is per item; fields need their own `pub`.
- `window: Arc<Window>` — shared ownership of the handle.
- Data lives in the struct; behavior comes from `impl` blocks.

Chapter 2 needs two copies of the window and `Window` is not `Clone`; `Arc` shares it with
a stable address.

> **Rust for C++ devs — `Arc<T>`.** `std::shared_ptr<T>` with an atomic count, so it
> crosses threads. Deref coercion makes `self.window.request_redraw()` call through like
> `ptr->method()`. Cycles still leak; `Weak` breaks them.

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

- `impl State { ... }` — the method block. `new` is a convention, not a constructor; with
  no `self` it is an associated function, called `State::new(...)`.
- `async` — calling returns a future that must be awaited or driven; the body runs later.
- `window: Arc<Window>` — same name as the field is idiomatic. Parameter types are mandatory.
- `-> anyhow::Result<Self>` — `Result` is `Ok(T)` or `Err(E)`; `Self` is the `impl` type.
- `Ok(Self { window })` — field init shorthand for `window: window`.
- No `return`, no semicolon: the last expression is the value.

> **Rust for C++ devs — `Result`.** Nothing throws. Failures are values; `?` propagates
> them. `anyhow::Error` is type-erased like `std::exception_ptr`. `unwrap()` panics, which
> is an abort, not an exception.

> **Rust for C++ devs — `async`.** Like a C++20 coroutine, but with no runtime in `std`.
> `pollster::block_on` polls it to completion on this thread; no thread is spawned.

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

- `&mut self` — mutable borrow; a non-`const` method. `&self` is the `const` form.
- `_width`, `_height` — the underscore silences the unused warning; `u32` is `uint32_t`.
  winit reports physical pixels, not logical points.
- `resize` is a no-op until chapter 2 reconfigures the surface.
- `self.window.request_redraw()` — auto-deref through `Arc`; it schedules
  `WindowEvent::RedrawRequested`, it does not draw.
- Calling it every frame is the whole game loop; without it the window redraws only on
  resize or expose.

> **Rust for C++ devs — no overloading.** One `new`, one `render` per type, and no default
> arguments, hence `default_attributes()` plus chainable `with_*`.

### 3.5 The app struct — `src/lib.rs:36-39`

```rust
/// The winit-facing half of the app: it owns the window and our `State`.
pub struct App {
    state: Option<State>,
}
```

- `Option<State>` is `Some(State)` or `None`: the "not created yet" marker.
- It replaces a nullable pointer, and the compiler makes you handle `None`.

> **Rust for C++ devs — `Option<T>`.** `std::optional<T>`, but checked: you match to get
> the value out. There is no null pointer in safe Rust.

### 3.6 A trivial constructor — `src/lib.rs:41-45`

```rust
impl App {
    pub fn new() -> Self {
        Self { state: None }
    }
}
```

- `Self` is the `impl` type, so renaming the struct does not break the block.
- Every field needs a value; there is no uninitialized safe struct.
- `pub fn new()` without arguments would trip a Clippy `Default` lint; it mirrors upstream.

### 3.7 Implementing the trait — `src/lib.rs:47`

```rust
impl ApplicationHandler for App {
```

"`App` implements `ApplicationHandler`" — the link between your struct and `run_app`.

`ApplicationHandler` is `ApplicationHandler<T = ()>`, with a default type parameter for user
events, so this means `ApplicationHandler<()>`, matching `EventLoop<()>`.

Required methods: `resumed`, `window_event`. Provided with defaults: `suspended`,
`user_event`, `new_events`, `device_event`, `about_to_wait`, `exiting`, `memory_warning`.

> **Rust for C++ devs — required vs provided.** Required is pure virtual; provided is
> virtual with a default body. A wrong signature is a compile error, not a silently hidden
> function.

### 3.8 `resumed`: creating the window — `src/lib.rs:48-52`

```rust
    fn resumed(&mut self, event_loop: &ActiveEventLoop) {
        let attributes = Window::default_attributes();
        let window = Arc::new(event_loop.create_window(attributes).unwrap());
        self.state = Some(pollster::block_on(State::new(window)).unwrap());
    }
```

- The signature must match the trait exactly; `&ActiveEventLoop` cannot be stored.
- `Window::default_attributes()` — default title and size, visible; chain `with_*` to change.
- `create_window` returns `Result<Window, OsError>`; there is no display server on CI, so
  it can fail.
- `Arc::new(...)` wraps it for sharing.
- `pollster::block_on(State::new(window))` — drives the future, yielding `Result<State>`.
- The second `.unwrap()` unwraps that `Result`; `state` is now inhabited.

> **Rust for C++ devs — `unwrap`.** Panics by unwinding (or aborting), not a catchable
> exception. Here the trait callback has no way to return an error, so panicking is honest.

Chapter 2 switches to `expect("...")`, so a failure names itself.

### 3.9 `window_event`: the event loop body — `src/lib.rs:54-83`

```rust
    fn window_event(
        &mut self,
        event_loop: &ActiveEventLoop,
        _window_id: WindowId,
        event: WindowEvent,
    ) {
```

- Four parameters: state, loop, the sending window's ID, the event.
- `event: WindowEvent` by value — cheap to move, and lets patterns bind fields directly.
- `_window_id` is unused with one window; it matters with several.

#### 3.9.1 Get the state, or bail out — `src/lib.rs:60-63`

```rust
        let state = match &mut self.state {
            Some(state) => state,
            None => return,
        };
```

- `&mut self.state` borrows the `Option` without moving it.
- `match` as an expression; both arms are `&mut State`.
- `Some(state)` binds through the reference automatically ("match ergonomics").
- `None => return` leaves the callback; `return` is `!`, so the arms agree.
- The borrow lasts while every arm below uses it; `event_loop` is separate and unaffected.

> **Rust for C++ devs — `match` instead of `if (ptr)`.** Check and use are one operation;
> the `&mut` borrow blocks any other access, so a stale pointer cannot happen.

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

- `match event` is exhaustive; `_` covers the rest. No `default:`, no fallthrough, no `break`.
- `CloseRequested` — the user clicked close; `exit()` stops after this batch of events.
- `Resized(size)` — tuple variant binding `size: PhysicalSize<u32>` in physical pixels.
- `RedrawRequested` — draw now; today `render` only schedules the next frame.
- `KeyboardInput { event: KeyEvent { .. }, .. }` — nested struct pattern; the inner `..`
  skips `logical_key`, `text`, `location`, `repeat`, `platform_specific`; the outer skips
  `is_synthetic` and the device ID.
- `PhysicalKey::Code(code)` matches only keys with a known physical code.
- `state: key_state` renames the field binding; before `:` is the field, after is the variable.
- `match (code, key_state.is_pressed())` matches a tuple: which key, pressed or released.
- `(KeyCode::Escape, true)` quits; release falls to `_`.
- `_ => {}` ignores every other event and key.

> **Rust for C++ devs — `match` is not `switch`.** It destructures, is an expression, has no
> fallthrough, and the compiler proves exhaustiveness.

> **Rust for C++ devs — shadowing.** `let` may reuse a name with a new type; these are new
> bindings, not assignments.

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

- `anyhow::Result<()>` — success carries no value; `void` as a real type.
- `env_logger::init()` — reads `RUST_LOG`; without it wgpu's diagnostics are swallowed.
- `EventLoop::new()?` — must be created on the main thread.
- `let mut app` — `run_app` takes `&mut app`.
- `run_app(&mut app)?` — blocks until the loop exits; `App` is borrowed throughout.
- `Ok(())` — the tail expression.

> **Rust for C++ devs — `?`.** On `Err(e)`, return `Err(e.into())` immediately; otherwise
> continue with the `Ok` value. Only in functions returning `Result` or `Option`.

### 3.11 The binary — `src/main.rs`

```rust
use tutorial1_window::run;

fn main() {
    run().unwrap();
}
```

- A package can hold a library (`src/lib.rs`, crate `tutorial1_window`) and a binary
  (`src/main.rs`, a separate crate that depends on it). Hence the `use`.
- `main` returns `()`, so it cannot use `?`; `unwrap()` panics with the error printed.
- The split exists for the wasm build (`crate-type = ["cdylib", "rlib"]`) and for
  testability; the native-only version would not need it.

---

## 4. Running it

```sh
cargo run
```

You should get a window with winit's default title that moves and resizes; closing it or
pressing `Esc` exits.

| Symptom | Likely cause |
|---|---|
| `linker 'cc' not found` | No C toolchain: `build-essential` or Xcode tools. |
| Fails on `xkbcommon`/Wayland | Missing `libxkbcommon-dev`, `libwayland-dev`. |
| `Failed to initialize any backend` | No display server (headless, container, SSH without X). |
| Window appears then vanishes | `run_app` returned early; check the `Result`. |
| Never redraws after being covered | `request_redraw()` was removed. |
| Nothing on Wayland | No buffer has been presented yet; chapter 2 fixes it. |

`RUST_LOG=debug cargo run` turns on winit's and wgpu's logging.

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

---

## 6. Appendix: what the web build adds

Skip this unless you target the browser; nothing later requires it.

| Piece | Purpose |
|---|---|
| `#[cfg(target_arch = "wasm32")]` | Rust's `#ifdef`, per item. |
| `[lib] crate-type = ["cdylib", "rlib"]` | Also produce a C-ABI library for wasm-bindgen. |
| `EventLoopProxy<State>` | The web cannot block, so the future is spawned and sends `State` back as a user event; hence `ApplicationHandler<State>`. |
| `console_log`, `console_error_panic_hook` | Logs and panics to the browser console. |
| `WindowAttributesExtWebSys::with_canvas` | Use an existing `<canvas>` instead of a window. |
| `wasm-pack build --target web` | Bundles the result and JS glue. |

Our crate omits all of it, so the native code has no `cfg` noise.

---

## 7. Rust ↔ C++ cheat sheet for this chapter

| Concept | Rust here | C++ analogue |
|---|---|---|
| Immutable binding | `let x = 1;` | `const auto x = 1;` |
| Mutable binding | `let mut x = 1;` | `auto x = 1;` |
| Shared ownership | `Arc<Window>` | `std::shared_ptr<Window>` |
| Maybe-absent value | `Option<State>` | `std::optional<State>` / pointer |
| Fallible function | `-> anyhow::Result<T>` | `T` + exceptions |
| Propagate error | `expr?` | rethrow |
| Assert success | `.unwrap()` | `assert` / `std::terminate` |
| Interface | `trait ApplicationHandler` | abstract base class / concept |
| Implement interface | `impl Trait for App` | `class App : public Trait` |
| Const method | `fn f(&self)` | `void f() const` |
| Mutating method | `fn f(&mut self)` | `void f()` |
| Static method | `Type::new()` | `static Type make()` |
| Path / import | `use winit::event::*;` | `#include` + `using namespace` |
| Conditional compilation | `#[cfg(...)]` | `#ifdef` |
| Branch + destructure | `match` | `switch` + `std::visit` |
| Int sizes | `u32`, `usize` | `uint32_t`, `size_t` |
| Destructor | `impl Drop` | `~T()` |
| Namespacing | `mod` + `use` | `namespace` + `using` |

---

## 8. Exercises

1. **Title and size.** `Window::default_attributes().with_title("Chapter 1").with_inner_size(...)`
   with `winit::dpi::LogicalSize`.
2. **Log resizes.** `log::info!` in `State::resize`; run with `RUST_LOG=info` and drag the
   window between monitors with different scale factors.
3. **Fullscreen on F11.** Add `fullscreen: bool` to `State` and call `set_fullscreen(...)`.
   What happens to the redraw rate?
4. **Key echo.** Log every `KeyCode` instead of only handling Escape. Which keys never
   produce `PhysicalKey::Code`?

---

## 9. What's next

Add `wgpu = "31.0"` to `[dependencies]`; it is absent now because this chapter never uses it.

Chapter 2 makes the window drawable:

1. `Instance::new(InstanceDescriptor::default())` — the entry point.
2. `instance.create_surface(window.clone())?` — where the `Arc` from 3.2 pays off.
3. `instance.request_adapter(&RequestAdapterOptions { compatible_surface: Some(&surface), .. }).await?`
   — in wgpu 31 this returns `Result<Adapter, RequestAdapterError>`, so `?` works.
4. `adapter.request_device(...).await?` — get `(Device, Queue)`.
5. `surface.configure(...)` in `resize`, and a `render` that acquires an image, records a
   clear pass, and presents it.

That is the first time your code crosses from the content timeline to the queue timeline.

---

### Credits

Code and chapter outline: [Learn Wgpu](https://github.com/sotrh/learn-wgpu) by Benjamin
Hansen (sotrh). Teaching structure: [Learn WebGPU for C++](https://github.com/eliemichel/LearnWebGPU)
by Élie Michel.

---

[Next: The Surface →](02-surface.md)
