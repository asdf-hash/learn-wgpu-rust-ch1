# The Surface

**Code:** [upstream crate](https://github.com/sotrh/learn-wgpu/tree/master/code/beginner/tutorial2-surface) · **Upstream chapter:** [The Surface](https://sotrh.github.io/learn-wgpu/beginner/tutorial2-surface/)

## What this chapter adds

The window starts showing something the GPU put there: a solid dark blue, redrawn every frame. You create the four objects between your code and the display — instance, adapter, device with its queue, and surface — then each frame acquire an image, record a clear, submit, and present. The smallest complete frame: no shaders, no geometry.

## Before you start

- `App` owns `Option<State>`; `resumed` builds it with `pollster::block_on(State::new(window))`.
- The window is an `Arc<Window>`, so `wgpu` can keep its own copy.
- `State::render` only calls `request_redraw()`; this chapter fills it in.
- `State::resize` is empty; this chapter fills it in.
- Key handling moves from `window_event` into `State::handle_key`.

The one dependency change:

```toml
# Cargo.toml
wgpu = "31.0"
```


`wgpu` pulls in its backend crates and, through the platform, the graphics drivers.

## Theory

### 2.1 Five objects, and why there are five

Chapter 1 showed the graph; here is what each object is for.

```
  your code
     │
     ▼
 ┌─────────┐  request_adapter   ┌─────────┐  request_device   ┌────────┐
 │ Instance│ ─────────────────▶ │ Adapter │ ────────────────▶ │ Device │
 └─────────┘                    └─────────┘                   └────────┘
     │                               │                             │
     │ create_surface(window)        │ describes one physical      └──▶ Queue
     ▼                               │ GPU + driver
 ┌─────────┐   get_capabilities      │
 │ Surface │ ◀───────────────────────┘
 └─────────┘
```


| Object | What it is | What it is not |
|---|---|---|
| `Instance` | Entry point; owns the backends and creates adapters and surfaces. | Not the GPU. |
| `Adapter` | One physical GPU through one backend, with features and limits. | Not something you draw with. |
| `Device` | Your logical connection; creates buffers, textures, pipelines, encoders. | Not the GPU itself. |
| `Queue` | Submission timeline for command buffers and writes. | Not a thread you control. |
| `Surface` | The window's presentable images. | Not a texture you allocate. |

The split lets one program choose among integrated, discrete and browser-chosen GPUs: the instance enumerates, the adapter chooses, the device negotiates features and limits.

> **Rust for C++ — handles are values.** `Device`, `Queue` and `Adapter` are small cloneable handles, like a `VkDevice` in a `shared_ptr`. Copying one bumps a refcount; it does not copy the GPU object.

### 2.2 A surface is a swap chain, not a framebuffer

There is no single "window image". The surface owns two or three images and the display system cycles through them:

```
        ┌───────────────┐
        │  image 0      │◀── being scanned out / held by the compositor
        ├───────────────┤
        │  image 1      │◀── you are rendering into this one
        ├───────────────┤
        │  image 2      │◀── queued, waiting to be presented
        └───────────────┘
```


Per frame you acquire an image with `get_current_texture()`, record commands into a view of it, submit, and present. The acquire can block if every image is in use, and can fail for reasons outside your code: a minimized window, a display mode change. Image count and hold time come from `desired_maximum_frame_latency`; a larger ring lets the CPU run ahead, at the cost of latency. An acquired image you drop without presenting never appears.

![The frame cycle: acquire an image, render into it, submit, then present it back to the compositor.](../assets/diagrams/ch2-swapchain.svg){ .diagram }

<span class="figure-caption">Acquire, render, submit, present. The surface owns a small pool of images and hands out one per frame.</span>

### 2.3 Configuration is a contract

A surface does nothing until configured. `SurfaceConfiguration` fixes format, size, usage, present synchronization and alpha handling, and allocates the image ring.

- Resizing invalidates it: update the size and call `configure` again before acquiring.
- Zero is not a valid size; minimizing yields `Resized(0, 0)`.
- Formats, present modes and alpha modes are queried per surface and adapter, never assumed.

### 2.4 Formats, and why sRGB matters before you draw anything

Shaders compute linear values, where `0.5` is half the light. Displays expect sRGB encoding, where half the light is about `0.73`. An sRGB target encodes on write; a linear target does not, so the same shader output looks darker. Pick the sRGB format when the surface offers one, and keep the clear color in linear values: on an sRGB surface it looks lighter than the numbers suggest.

### 2.5 Why requesting a device is asynchronous

`request_adapter` probes the backends and matches the surface; `request_device` negotiates features and limits and allocates driver state. On the web both are genuinely asynchronous, and `wgpu` keeps one signature everywhere. On native, `pollster::block_on` drives the future on the current thread, the bridge from chapter 1. Failures are `Result` values: `State::new` propagates them with `?`, and `resumed` unwraps once because a winit callback cannot return an error.

### 2.6 A frame is an encoded command buffer

You record into a `CommandEncoder`, call `finish()` for a `CommandBuffer`, and submit it. Nothing executes before the submit. That is the content timeline handing work to the queue timeline.

## The code, in order

### 2.7 The new `State`

```rust
pub struct State {
    surface: wgpu::Surface<'static>,
    device: wgpu::Device,
    queue: wgpu::Queue,
    config: wgpu::SurfaceConfiguration,
    is_surface_configured: bool,
    window: Arc<Window>,
}
```


- `surface` — the image ring; must outlive every view made from it.
- `device` — creates the encoder and every later resource.
- `queue` — submits and presents each frame.
- `config` — kept for `resize` and the `Outdated` path.
- `is_surface_configured` — a redraw can arrive before the first `Resized`.
- `window` — still needed for `request_redraw`.

`Surface<'static>` is generic over the window handle's lifetime. Passing `Arc<Window>` makes `wgpu` own the handle, so the surface borrows nothing and is `'static`.

> **Rust for C++ — lifetime parameters on types.** `Surface<'static>` is a type parameter, not a promise: it means "holds no references that expire". Building it from `&window` would bind it to that borrow and prevent storing it here.

### 2.8 The instance

```rust
async fn new(window: Arc<Window>) -> anyhow::Result<State> {
    let size = window.inner_size();

    let instance = wgpu::Instance::new(wgpu::InstanceDescriptor {
        backends: wgpu::Backends::PRIMARY,
        flags: Default::default(),
        memory_budget_thresholds: Default::default(),
        backend_options: Default::default(),
        display: None,
    });
```


- `size` — drawable size in physical pixels; the surface must match it, not logical points.
- `Instance::new` takes the descriptor by value.
- `backends: PRIMARY` — Vulkan, Metal, DX12, WebGPU. GL is weaker and left out.
- `flags` — validation and debug layers, enabled by default in debug builds.
- The rest — memory thresholds, per-backend options, display handles: defaults, not needed with winit.

### 2.9 The surface

```rust
    let surface = instance.create_surface(window.clone()).unwrap();
```


- `window.clone()` clones the `Arc`, not the window; the surface keeps the handle alive.
- `create_surface` fails if no enabled backend accepts the handle.
- `.unwrap()` — there is no frame without a surface; `expect` would be kinder.

### 2.10 The adapter

```rust
    let adapter = instance
        .request_adapter(&wgpu::RequestAdapterOptions {
            power_preference: wgpu::PowerPreference::default(),
            compatible_surface: Some(&surface),
            force_fallback_adapter: false,
            apply_limit_buckets: true,
        })
        .await?;
```


- `.await` — `pollster` drives this from `resumed`.
- `power_preference` — `LowPower`, `HighPerformance`, or the default, no preference.
- `compatible_surface` — only an adapter that can present to this surface.
- `force_fallback_adapter` — software adapter, for machines without a usable driver.
- `apply_limit_buckets` — coarse limits, to reduce browser fingerprinting.
- `?` — no match becomes the `unwrap` panic in `resumed`.

> **Rust for C++ — `Result` over `Option`.** Older `wgpu` returned `Option<Adapter>`, collapsing "no adapter" and "request failed". `wgpu` 31 returns `Result<Adapter, RequestAdapterError>`, so `?` works and the error says why.

### 2.11 The device and queue

```rust
    let (device, queue) = adapter
        .request_device(&wgpu::DeviceDescriptor {
            label: None,
            required_features: wgpu::Features::empty(),
            experimental_features: wgpu::ExperimentalFeatures::disabled(),
            required_limits: wgpu::Limits::default(),
            memory_hints: Default::default(),
            trace: wgpu::Trace::Off,
            default_queue: wgpu::QueueDescriptor::default(),
        })
        .await?;
```


- `let (device, queue) = ...` destructures the tuple, like C++17 structured bindings.
- `label` — debug name shown in validation messages.
- `required_features` — optional hardware; `empty()` keeps this portable.
- `experimental_features` — unstabilized; disabled.
- `required_limits` — `default()` is the guaranteed baseline.
- `memory_hints`, `trace`, `default_queue` — defaults are fine here.

### 2.12 What the surface can do

```rust
    let surface_caps = surface.get_capabilities(&adapter);

    let surface_format = surface_caps
        .formats
        .iter()
        .copied()
        .find(|f| f.has_srgb_suffix())
        .unwrap_or(surface_caps.formats[0]);
```


- `get_capabilities` — the formats, present modes and alpha modes this surface and adapter support.
- `.iter().copied()` — iterate values instead of references.
- `.find(...)` — the first sRGB format.
- `.unwrap_or(formats[0])` — fall back rather than fail; colors then differ.

> **Rust for C++ — iterator chains.** `iter().copied().find(...)` compiles to a loop and returns `Option`, the idiomatic replacement for a `for` with a "found" flag.

### 2.13 The surface configuration

```rust
    let config = wgpu::SurfaceConfiguration {
        usage: wgpu::TextureUsages::RENDER_ATTACHMENT,
        format: surface_format,
        width: size.width,
        height: size.height,
        present_mode: surface_caps.present_modes[0],
        alpha_mode: surface_caps.alpha_modes[0],
        desired_maximum_frame_latency: 2,
        view_formats: vec![],
        color_space: wgpu::SurfaceColorSpace::Auto,
    };
```


- `usage` — `RENDER_ATTACHMENT`: draw into these images.
- `format` — the sRGB format from 2.12.
- `width` / `height` — physical pixels, non-zero, updated on resize.
- `present_mode` — `Fifo` is vsync and always supported.
- `alpha_mode` — first supported; transparent windows need more thought.
- `desired_maximum_frame_latency` — how many frames the engine may hold.
- `view_formats` — extra formats for views; empty means the configured one.
- `color_space` — `Auto` matches the platform; right unless you do HDR.

### 2.14 Finishing the constructor

```rust
    Ok(Self {
        surface,
        device,
        queue,
        config,
        is_surface_configured: false,
        window,
    })
}
```


- Field-init shorthand moves the locals into the struct.
- `false` — `resize` configures on the first `Resized` event.

### 2.15 Resizing

```rust
pub fn resize(&mut self, width: u32, height: u32) {
    if width > 0 && height > 0 {
        self.config.width = width;
        self.config.height = height;
        self.surface.configure(&self.device, &self.config);
        self.is_surface_configured = true;
    }
}
```


- The `if` skips zero sizes; the next resize configures.
- Update `config` before `configure`, or the images get the old size.
- `configure` reallocates the ring; call it on resize, not every frame.
- Setting the flag here is why it exists.

### 2.16 Render: skip, acquire

```rust
fn render(&mut self) -> anyhow::Result<()> {
    self.window.request_redraw();

    if !self.is_surface_configured {
        return Ok(());
    }

    let output = match self.surface.get_current_texture() {
        wgpu::CurrentSurfaceTexture::Success(surface_texture) => surface_texture,
        wgpu::CurrentSurfaceTexture::Suboptimal(surface_texture) => surface_texture,
        wgpu::CurrentSurfaceTexture::Timeout
        | wgpu::CurrentSurfaceTexture::Occluded
        | wgpu::CurrentSurfaceTexture::Validation => return Ok(()),
        wgpu::CurrentSurfaceTexture::Outdated => {
            self.surface.configure(&self.device, &self.config);
            return Ok(());
        }
        wgpu::CurrentSurfaceTexture::Lost => anyhow::bail!("Lost device"),
    };
```


- `request_redraw()` first, so the loop continues even when this frame is skipped.
- The guard avoids acquiring before any image ring exists.
- `get_current_texture()` returns an enum, not a `Result`.
- `Success` / `Suboptimal` — draw; suboptimal means the swap chain has not caught up.
- `Timeout` / `Occluded` / `Validation` — no image; skip and retry.
- `Outdated` — reconfigure, skip.
- `Lost` — device gone; report and exit.
- `anyhow::bail!` expands to `return Err(anyhow!(...))`.

> **Rust for C++ — or-patterns.** `Timeout | Occluded | Validation => ...` is one arm for three variants, like stacked `case` labels, but without fallthrough.

### 2.17 The view

```rust
    let view = output
        .texture
        .create_view(&wgpu::TextureViewDescriptor::default());
```


- `output` — the acquired image plus the bookkeeping to present it.
- `.texture` — the image; a view says how to use it: mips, layers, format.
- The view must not outlive `output`.

### 2.18 The encoder

```rust
    let mut encoder = self
        .device
        .create_command_encoder(&wgpu::CommandEncoderDescriptor {
            label: Some("Render Encoder"),
        });
```


- `create_command_encoder` allocates the recorder.
- `mut` — recording mutates it.
- `label` — appears in validation errors.

### 2.19 The render pass and the clear

```rust
    {
        let _render_pass = encoder.begin_render_pass(&wgpu::RenderPassDescriptor {
            label: Some("Render Pass"),
            color_attachments: &[Some(wgpu::RenderPassColorAttachment {
                view: &view,
                resolve_target: None,
                depth_slice: None,
                ops: wgpu::Operations {
                    load: wgpu::LoadOp::Clear(wgpu::Color {
                        r: 0.1,
                        g: 0.2,
                        b: 0.3,
                        a: 1.0,
                    }),
                    store: wgpu::StoreOp::Store,
                },
            })],
            depth_stencil_attachment: None,
            occlusion_query_set: None,
            timestamp_writes: None,
            multiview_mask: None,
        });
    }
```


- The braces end the pass's mutable borrow of `encoder`, so `finish()` can consume it.
- `_render_pass`, not `_`: `_` drops immediately, `_render_pass` lives to the end of the block.
- `color_attachments` is a sparse slice of `Option<...>`.
- `view` — the surface image; what you draw appears on screen.
- `resolve_target` / `depth_slice` — multisampling and 3D layers; unused here.
- `LoadOp::Clear(color)` — discard the old contents and fill; the color is linear.
- `StoreOp::Store` — keep the result; `Discard` is for attachments you will not present.
- `depth_stencil_attachment: None` — chapter 8 adds one.
- The remaining fields are optional GPU queries, all off.

> **Rust for C++ — scopes.** The braces end a local's lifetime and release its borrow, like a C++ scope ending. Drop order is deterministic, so the pattern is reliable.

### 2.20 Submit and present

```rust
    self.queue.submit(std::iter::once(encoder.finish()));
    self.queue.present(output);

    Ok(())
}
```


- `finish()` consumes the encoder and freezes the commands.
- `std::iter::once` — `submit` takes any iterable of buffers.
- `submit` queues in order and returns immediately.
- `present(output)` returns the image to the display; wgpu 31 presents through the queue.
- `Ok(())` ends the frame.

### 2.21 Wiring it into the event loop

```rust
WindowEvent::RedrawRequested => {
    state.update();
    match state.render() {
        Ok(_) => {}
        Err(e) => {
            log::error!("{e}");
            event_loop.exit();
        }
    }
}
```


- `update()` — reserved for animation and input; empty today.
- `render()` returns `Result`; a winit callback cannot.
- On `Err`, log and exit; continuing only repeats the error.
- `{e}` — inline format capture.

### 2.22 Escape, moved out

```rust
fn handle_key(&mut self, event_loop: &ActiveEventLoop, code: KeyCode, is_pressed: bool) {
    match (code, is_pressed) {
        (KeyCode::Escape, true) => event_loop.exit(),
        _ => {}
    }
}
```


- The chapter 1 match, moved so input does not grow inside `App`.
- `&mut self` — later chapters mutate camera state.
- `event_loop` is passed, never stored.

### 2.23 A typed event loop

```rust
let event_loop = EventLoop::with_user_event().build()?;
```


- `with_user_event()` types the loop; `build()` finalizes it.
- The type is `State`, hence `ApplicationHandler<State>`.
- Native sends no user events; the web delivers `State` this way.

## Putting it together

Startup, once:

```
resumed
  └─ create window
      └─ pollster::block_on(State::new)
           ├─ Instance::new(PRIMARY)
           ├─ create_surface(window.clone())      → Surface<'static>
           ├─ request_adapter(compatible_surface) → Adapter
           ├─ request_device(empty features,
           │                  default limits)     → (Device, Queue)
           ├─ get_capabilities → pick sRGB format
           └─ build SurfaceConfiguration (size, Fifo, …)

first Resized event
  └─ State::resize → config.size = window size
                   → surface.configure()
                   → is_surface_configured = true
```


Every frame after:

```
RedrawRequested
  └─ update()                      (empty for now)
  └─ render()
       ├─ request_redraw()          → schedule the next frame
       ├─ get_current_texture()     → SurfaceTexture  (or skip)
       ├─ create_view()             → TextureView
       ├─ create_command_encoder()
       ├─ begin_render_pass { clear }   ← borrow of encoder, ends at `}`
       ├─ encoder.finish()          → CommandBuffer
       ├─ queue.submit([buffer])
       └─ queue.present(texture)    → image goes to the display
```


Two things to note: the surface is configured by a window event, so the first frames can be skipped; and `render` requests the next redraw, so the loop is self-sustaining.

## Run it

```sh
RUST_LOG=info cargo run
```


You should get a dark blue window that stays blue while resizing and between monitors, with no stretching or garbage at the edges. `Esc` or the close button quits.

| Symptom | Likely cause |
|---|---|
| Window stays empty | No `Resized` yet, so the surface was never configured; resize it by hand. |
| Panic at `request_adapter` | No compatible adapter: no GPU, headless session, or disabled backend. |
| `Outdated` repeatedly | Window minimized or swap chain out of date; restore the window. |
| Clear color too dark | A non-sRGB format was chosen (2.4). |
| Validation error naming the Vulkan SDK | Old SDK producing false positives; update it. |
| `Lost device` at once | Driver reset or GPU removed; check `RUST_LOG=wgpu_hal=trace`. |

## Web notes

The native path omits upstream's `#[cfg(target_arch = "wasm32")]` branches. For the browser:

- `Backends::GL` and the `webgl` feature, since WebGPU is not everywhere.
- `Limits::downlevel_webgl2_defaults()` instead of the native baseline.
- WebGL caps surface dimensions at 2048 px; clamp `config.width` and `height`.
- `resumed` cannot block: spawn the future and return `State` as a user event.
- The window is an existing `<canvas>` via `WindowAttributesExtWebSys::with_canvas`.

## Exercises

1. **Change the clear color.** Try `(0.0, 1.0, 0.0, 1.0)`, then alpha below `1.0` with the first supported alpha mode. What does the window show?
2. **Print the adapter.** Log `adapter.get_info()` after `request_adapter`; it reports backend, device name and type. Integrated or discrete on your machine?
3. **Mouse-driven clear color.** Handle `WindowEvent::CursorMoved`, store the color in `State`, use it in the clear. Cursor positions are physical pixels by default.
4. **Choose Fifo explicitly.** Replace `present_modes[0]` with `wgpu::PresentMode::Fifo` and compare pacing. Why is Fifo the safe default?

## What's next

The pass is empty: it clears and ends. Chapter 3 writes a WGSL vertex and fragment shader, wraps them in a `RenderPipeline` with a layout, vertex format and topology, and calls `draw` inside the pass. Acquire, encode, submit and present all stay; only the inside of the pass changes.

---

[← Previous: Dependencies and the window](01-window.md) · [Next: The Pipeline →](03-pipeline.md)
