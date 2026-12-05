# The Surface

**Code:** [upstream crate](https://github.com/sotrh/learn-wgpu/tree/master/code/beginner/tutorial2-surface) · **Upstream chapter:** [The Surface](https://sotrh.github.io/learn-wgpu/beginner/tutorial2-surface/)

## What this chapter adds

The window stops being a blank OS rectangle and starts showing something the GPU put
there: a solid dark blue, redrawn every frame. To get there you create the four objects
that sit between your code and the display — an **instance**, an **adapter**, a
**device** with its **queue**, and a **surface** — then each frame you acquire an image
from the surface, record a command buffer that clears it, submit that buffer, and present
the image. It is the smallest complete frame: no shaders, no pipeline, no geometry,
but the full acquire → record → submit → present cycle.

## Before you start

- `App` owns `Option<State>`, and `resumed` creates the state with
  `pollster::block_on(State::new(window))`. That is still the shape here; `State::new`
  just does real work now.
- The window is an `Arc<Window>`. That is what lets you hand a copy to `wgpu` while
  keeping one for yourself.
- `State::render` currently only calls `request_redraw()`. This chapter replaces its body.
- `State::resize` is an empty placeholder. This chapter fills it in.
- Keyboard handling currently lives inline in `window_event`. This chapter moves it into
  `State::handle_key`.

You also need the GPU crate in `Cargo.toml`:

```toml
# Cargo.toml
wgpu = "31.0"
```

That is the only dependency change. `wgpu` pulls in its own backend crates
(`wgpu-hal`, `wgpu-core`, `wgpu-types`) and, through the platform, the graphics drivers.

## Theory

### 2.1 Five objects, and why there are five

`wgpu` talks to the GPU through a small object graph. You met it as a diagram in chapter
1; here is what each object is actually for:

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
| `Instance` | The entry point. Owns the loaded backends (Vulkan, Metal, DX12, GL) and creates adapters and surfaces. | Not the GPU, and not a device. You can have several. |
| `Adapter` | One physical GPU as seen through one backend and driver, with a feature set and limits. | Not something you draw with. It is a description plus a factory for devices. |
| `Device` | Your logical connection to that adapter. It creates every resource: buffers, textures, pipelines, encoders. | Not the GPU itself; it is the per-application handle. |
| `Queue` | The submission timeline. Command buffers and buffer writes go through it in order. | Not a thread you control; it is a stream the GPU consumes. |
| `Surface` | The window's supply of presentable images, and the thing that connects the GPU to the display server. | Not a texture you allocate; its images are managed for you. |

The split exists because the same program must work on a laptop with an integrated GPU, a
desktop with two discrete GPUs, and a browser where the GPU is chosen by the browser. The
instance enumerates what exists; the adapter is a choice among those; the device is a
negotiated connection with exactly the features and limits you asked for.

> **Rust for C++ — handles are values.** `Device`, `Queue` and `Adapter` are small
> cloneable handles, like a Vulkan `VkDevice` wrapped in a `shared_ptr`. Copying one does
> not copy the GPU object; it bumps a reference count inside `wgpu`. That is why they can
> sit in a struct and be used from several places without lifetime gymnastics.

### 2.2 A surface is a swap chain, not a framebuffer

It is tempting to imagine one image that is "the window". It is not. The surface owns a
small ring of images — two or three — and the display system cycles through them:

```
        ┌───────────────┐
        │  image 0      │◀── being scanned out / held by the compositor
        ├───────────────┤
        │  image 1      │◀── you are rendering into this one
        ├───────────────┤
        │  image 2      │◀── queued, waiting to be presented
        └───────────────┘
```

Per frame you do four things:

1. **Acquire** the next image with `get_current_texture()`. The call can make you wait if
   all images are still in use, and it can fail for reasons that have nothing to do with
   your code (the window is minimized, the compositor took the surface away, the display
   mode changed).
2. **Record** commands that write into that image, through a view.
3. **Submit** the command buffer to the queue.
4. **Present** the image, handing it back to the display system.

The number of images and how long they may be held is part of the surface configuration
(`desired_maximum_frame_latency`). A larger ring lets the CPU run ahead of the GPU at the
cost of input latency; a smaller ring keeps latency down but can stall the CPU.

Because the images belong to the display system, they are not yours to keep. If you drop
an acquired image without presenting it, that frame never appears — the image goes back
into the ring. That is why a window that never presents can look empty even though
your code "ran fine".

![The frame cycle: acquire an image, render into it, submit, then present it back to the compositor.](../assets/diagrams/ch2-swapchain.svg){ .diagram }

<span class="figure-caption">Acquire, render, submit, present. The surface owns a small pool of images and hands out one per frame.</span>

### 2.3 Configuration is a contract

A surface does nothing until it is configured. `SurfaceConfiguration` is the contract:
which image format, what size, what the images will be used for, how presentation should
be synchronized, and how alpha is interpreted. Configuring allocates the image ring and
tells the display system what to expect.

Three consequences:

- **Resizing invalidates the contract.** The old images are the wrong size. You must
  update `width`/`height` and call `configure` again before acquiring.
- **Zero is not a valid size.** Minimizing a window on some platforms produces a
  `Resized(0, 0)` event; configuring the surface with a zero dimension is an error.
- **Capabilities are queried, not assumed.** Formats, present modes and alpha modes are
  what *this* surface on *this* adapter supports. A format that works on your desktop may
  not exist on a browser.

### 2.4 Formats, and why sRGB matters before you draw anything

The surface's image format decides how the numbers your shaders produce are stored — and,
on an sRGB format, encoded for display. Shaders compute in linear space: a value of `0.5`
means half the light. Displays expect sRGB-encoded values, where half the light is about
`0.73`. An sRGB target performs that encoding on write; a linear target does not, so the
same shader output appears darker.

That is why the tutorial picks a format with the sRGB suffix when the surface offers one:
it makes the math in later chapters come out right. The clear color in this chapter is
also given in linear values, so on an sRGB surface `0.1, 0.2, 0.3` looks lighter than the
raw numbers suggest — they are being encoded on the way out.

### 2.5 Why requesting a device is asynchronous

`request_adapter` has to probe every enabled backend, match the surface, and respect your
power and fallback preferences. `request_device` has to negotiate features and limits and
allocate driver state. On the web both are genuinely asynchronous — the browser may need
to ask the user, or the page may be suspended — and `wgpu` uses one signature for all
platforms.

On native, nothing else can run while you wait, so `pollster::block_on` drives the future
to completion on the current thread. That is the same bridge chapter 1 set up in
`resumed`, and it is why `State::new` has been `async` since the beginning even though it
did nothing.

Failures here are ordinary `Result` values, not panics: no adapter matched, the device
request was refused, the surface handle was rejected. `State::new` propagates them with
`?`; `resumed` unwraps once at the top because a winit callback has nowhere to return an
error to.

### 2.6 A frame is an encoded command buffer

Recording is separate from executing. You build a `CommandEncoder`, record one or more
render passes into it, call `finish()` to produce a `CommandBuffer`, and submit that buffer
to the queue. Nothing has executed until the submit; the GPU may run it later, in order
with previously submitted work.

That separation is the *content timeline* versus the *queue timeline* from chapter 1. Your
Rust code runs on the CPU and records; the queue runs on the GPU and executes. The only
data that crosses is the command buffer you submit.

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

- `surface` — the window's image ring. It must outlive every view you create from it, so
  it lives in `State` next to the window it presents to.
- `device` — used to create the encoder, the texture views, and every resource later.
- `queue` — used at the end of every frame to submit and present.
- `config` — kept, not discarded, because `resize` and the `Outdated` path both need to
  reconfigure with it.
- `is_surface_configured` — `configure` is called from `resize`, and `resize` only happens
  after the first `Resized` event. A redraw can arrive before that. This flag lets
  `render` skip until the surface is usable.
- `window` — still needed for `request_redraw`, and for `inner_size` on the web.

`Surface<'static>` deserves a note. `wgpu::Surface` is generic over the lifetime of the
window handle it targets: it may borrow a window that lives on the stack, or own a
reference-counted one. Here you pass `Arc<Window>`, which `wgpu` stores inside the
surface, so there is nothing borrowed and the lifetime is `'static`.

> **Rust for C++ — lifetime parameters on types.** `Surface<'static>` is not a cast or a
> promise you can lie about; it is a type parameter, like `std::span<T, N>` but for a
> lifetime. `'static` means "contains no references that expire". Because the surface owns
> an `Arc<Window>`, it qualifies. If you tried to build it from `&window`, the surface
> would be `Surface<'_>` tied to that borrow and could not be stored in a struct that
> outlives it.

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

- `size` — the window's drawable size in **physical pixels**. Store it: the surface must
  match it, not the logical size in points.
- `Instance::new` takes the descriptor by value. The instance is the object that knows
  which backends this build of `wgpu` enabled.
- `backends: wgpu::Backends::PRIMARY` — Vulkan, Metal, DX12 and (on the web) WebGPU. The
  GL backend is deliberately excluded here; it is weaker and only needed for old browsers
  or machines without a modern driver.
- `flags` — validation and debug layers. The default turns the useful checks on in debug
  builds, which is exactly what you want while learning; release builds can omit them.
- `memory_budget_thresholds` — when `wgpu` warns about approaching the adapter's memory
  budget. Defaults are fine.
- `backend_options` — per-backend tuning (for example GLES-specific behavior). Defaults
  here.
- `display: None` — a display handle, for platforms where a surface is tied to a display
  rather than a window. Not needed with winit's window handles.

### 2.9 The surface

```rust
    let surface = instance.create_surface(window.clone()).unwrap();
```

- `window.clone()` — clones the `Arc`, not the window. The surface keeps that clone for as
  long as it exists, which is what guarantees the native window outlives the images
  presented to it.
- `create_surface` returns a `Result`. It fails if the window handle cannot be used with
  any enabled backend — a real possibility on remote/X-forwarded setups.
- `.unwrap()` — acceptable here because success is a precondition for the rest of the
  program; there is no meaningful fallback frame to draw without a surface. `expect` with
  a message would be kinder, and chapter 1's crate does that.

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

- `.await` — the request is a future; on native `pollster` is driving it from `resumed`.
- `power_preference` — `LowPower` prefers integrated GPUs, `HighPerformance` prefers
  discrete ones, and the default (`None`) expresses no preference. On a laptop the default
  may pick the integrated GPU.
- `compatible_surface` — the crucial one: find an adapter that can actually present to
  *this* surface. Without it you can get an adapter whose queue cannot show anything on
  your window.
- `force_fallback_adapter` — forces a software adapter (SwiftShader, WARP, llvmpipe). Slow,
  but useful for testing on machines with no usable driver. `false` means "use hardware if
  there is any".
- `apply_limit_buckets` — groups the adapter's reported limits into coarse buckets. It
  reduces fingerprinting when `wgpu` is exposed to untrusted content such as a browser
  page; for a desktop application it changes nothing you will notice. The type's default
  is `false`; the tutorial turns it on.
- `?` — if no adapter matches, the error propagates out of `State::new` and surfaces as a
  panic at the `pollster::block_on(...).unwrap()` in `resumed`.

> **Rust for C++ — `Result` versus `Option` here.** Older `wgpu` returned
> `Option<Adapter>` from `request_adapter`, which collapsed "no adapter" and "request
> failed" into one empty value. In `wgpu` 31 it returns
> `Result<Adapter, RequestAdapterError>`, so `?` works directly and the error says what
> went wrong.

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

- `let (device, queue) = ...` — `request_device` returns a tuple. Rust destructures it
  directly, the way `auto [device, queue] = ...` would in C++17.
- `label` — a debug name. `None` is fine; labels show up in validation messages and
  profilers, so they are worth setting on objects you debug often.
- `required_features` — optional hardware capabilities: push constants, texture
  compression formats, timestamp queries, and so on. `Features::empty()` asks for none,
  which is why this tutorial runs nearly everywhere.
- `experimental_features` — features that are not stabilized yet.
  `ExperimentalFeatures::disabled()` keeps the build portable.
- `required_limits` — the resource ceilings you need: maximum texture size, buffer size,
  bind groups per pipeline, and hundreds of others. `Limits::default()` is the guaranteed
  baseline; asking for less would restrict what you can create, asking for more would fail
  on weaker hardware.
- `memory_hints` — a preference for how the driver should allocate (for example
  performance versus low memory). Defaults are fine.
- `trace` — GPU tracing for debugging tools. Off.
- `default_queue` — describes the single queue every device gets in `wgpu` 31. The
  default is what you want.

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

- `get_capabilities` — asks the pair (surface, adapter) what it supports: a list of
  `TextureFormat`s, a list of `PresentMode`s, and a list of `AlphaMode`s. The lists differ
  per platform, so the tutorial always takes something from them instead of hardcoding.
- `.iter()` — iterates over `&TextureFormat`. `.copied()` turns that into `TextureFormat`
  values (the type is `Copy`), so the closure takes `&TextureFormat` only because `find`
  passes a reference.
- `.find(|f| f.has_srgb_suffix())` — first format whose name ends in `Srgb`
  (`Bgra8UnormSrgb`, `Rgba8UnormSrgb`, …). This is the encoding discussed in 2.4.
- `.unwrap_or(surface_caps.formats[0])` — if no sRGB format exists, fall back to the first
  supported one rather than failing. The surface still works; colors are just handled
  differently.

> **Rust for C++ — iterator chains.** `iter().copied().find(...)` is a lazy pipeline that
> compiles to a loop. `find` returns `Option<TextureFormat>`; `unwrap_or` supplies the
> fallback. This is the idiomatic replacement for a `for` loop with a `break` and a
> "found" flag, and it is used constantly in `wgpu` code.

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

- `usage` — what the surface images will be used for. `RENDER_ATTACHMENT` means "draw into
  them". Later chapters add nothing here for the surface, but textures get
  `TEXTURE_BINDING`, `COPY_DST` and friends.
- `format` — the sRGB format chosen above.
- `width` / `height` — in physical pixels. Must be non-zero, and should be re-applied on
  every resize.
- `present_mode` — how presentation synchronizes with the display. `Fifo` is vsync and is
  always supported; `Immediate` and `Mailbox` (low latency, no tearing) are optional. The
  tutorial takes the first supported mode, which is usually `Fifo`.
- `alpha_mode` — how the compositor should interpret the alpha channel: opaque, or
  premultiplied/post-multiplied transparency. Taking the first supported mode keeps this
  simple; transparent windows need more thought.
- `desired_maximum_frame_latency` — the maximum number of frames the presentation engine
  may hold. `2` allows one frame to be in flight while another is displayed.
- `view_formats` — extra formats that views of these images may use. Empty means "only
  the configured format"; `view_formats: vec![surface_format.remove_srgb_suffix()]` is how
  you would later get a linear view of an sRGB surface.
- `color_space` — how the windowing system expects colors to be laid out. `Auto` lets
  `wgpu` match the platform default, which is right unless you are doing HDR.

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

- The fields are moved into the new `State`; the local names match the field names, so no
  `field: value` repetition is needed.
- `is_surface_configured: false` — deliberately not configured yet. The surface gets its
  first configuration from `resize`, which runs as soon as winit delivers the initial
  `Resized` event.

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

- The `if` guards the zero-size case from 2.3. Ignoring it is correct: there is nothing to
  draw into, and the next non-zero resize will configure the surface.
- Updating `config` before configuring matters: `configure` reads the struct, so a stale
  size would allocate images of the old dimensions.
- `configure` reallocates the image ring for the new size and present settings. It is
  cheap enough to call on every resize event; you should not call it every frame.
- Setting the flag here rather than in `new` is the whole reason the flag exists.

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

- `request_redraw()` first — this frame schedules the next one, so the loop keeps running
  even if this frame is skipped.
- The `is_surface_configured` guard — before the first resize there is no image ring, and
  acquiring would fail.
- `get_current_texture()` returns `CurrentSurfaceTexture`, an enum, not a `Result`. Each
  variant is a different answer to "can I have an image?".
- `Success(texture)` — normal case. `Suboptimal(texture)` — you get an image, but it does
  not match the surface perfectly (for example after a size change the swap chain has not
  caught up). The tutorial draws anyway.
- `Timeout | Occluded | Validation` — no image this frame. Timeout means the display
  system did not hand one over in time; occluded means the window is hidden; validation
  means the surface is in an invalid state. Skipping the frame and trying again is the
  right response for all three.
- `Outdated` — the swap chain no longer matches the window (usually a resize that arrived
  without a usable configuration). Reconfigure and skip this frame.
- `Lost` — the device is gone (driver reset, GPU removed). Recreating every resource is
  the only real recovery; for now the tutorial reports it with `anyhow::bail!` and lets the
  event loop shut down.
- `anyhow::bail!("Lost device")` — expands to `return Err(anyhow::anyhow!("Lost device"))`.
  A convenient way to produce an error in a function returning `anyhow::Result`.

> **Rust for C++ — or-patterns.** `Timeout | Occluded | Validation => ...` matches any of
> three variants in one arm, like `case A: case B: case C:` in C. Unlike `switch`, the arm
> bodies must still agree on a type, and there is no fallthrough.

### 2.17 The view

```rust
    let view = output
        .texture
        .create_view(&wgpu::TextureViewDescriptor::default());
```

- `output` is a `SurfaceTexture`: the acquired image plus the bookkeeping needed to present
  it later.
- `output.texture` is the image itself. You rarely bind a texture directly: a
  `TextureView` describes *how* to use it — which mip levels, which array layers, which
  format. `Default` means all mips, all layers, the texture's own format.
- The view borrows the texture, so it must not outlive `output`. Here it is created after
  the acquire and dropped at the end of the function, which is exactly right.

### 2.18 The encoder

```rust
    let mut encoder = self
        .device
        .create_command_encoder(&wgpu::CommandEncoderDescriptor {
            label: Some("Render Encoder"),
        });
```

- `create_command_encoder` — allocates an object that records commands.
- `mut` — recording mutates the encoder, so the binding must be mutable.
- `label` — shows up in validation errors and GPU captures. Cheap and worth having.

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

- The **braces** are load-bearing. `begin_render_pass` borrows `encoder` mutably; the
  borrow lasts as long as the pass object exists. `encoder.finish()` needs to consume the
  encoder, which is impossible while the borrow is alive. Ending the block drops the pass
  and releases the borrow. `drop(_render_pass);` would do the same.
- `let _render_pass`, not `let _ =`. A binding named `_` drops immediately; a binding
  named `_render_pass` (underscore prefix) lives until the end of the scope. This is a rare
  case where the distinction changes program behavior.
- `color_attachments` is a slice of `Option<RenderPassColorAttachment>`: a sparse array, so
  pipelines expecting several targets can be given only the ones that exist.
- `view: &view` — the attachment is the view from 2.17, which is the surface image. Anything
  drawn here ends up on screen.
- `resolve_target: None` — used when the attachment is multisampled; the resolve target
  receives the averaged result. Not yet.
- `depth_slice: None` — selects a layer when the view is a 3D texture; irrelevant for a
  surface image.
- `ops.load: LoadOp::Clear(color)` — discard the previous contents and fill with this
  color. `LoadOp::Load` would keep them, which you want when drawing over several passes.
- The clear color is in linear space, and the surface format encodes it on write (2.4).
- `ops.store: StoreOp::Store` — keep the rendered result in the texture, which is the point
  of drawing to a surface. `Discard` is an optimization for attachments you will not read
  or present.
- `depth_stencil_attachment: None` — this pass has no depth buffer. Chapter 8 adds one.
- `occlusion_query_set`, `timestamp_writes`, `multiview_mask` — optional GPU-side
  measurements and multi-view rendering. All off.

### 2.20 Submit and present

```rust
    self.queue.submit(std::iter::once(encoder.finish()));
    self.queue.present(output);

    Ok(())
}
```

- `encoder.finish()` consumes the encoder and produces a `CommandBuffer`. This is the point
  where the recorded commands become an immutable packet.
- `std::iter::once(...)` — `submit` takes anything iterable, so a single buffer is wrapped
  in a one-element iterator. A `Vec<CommandBuffer>` would work the same way.
- `submit` queues the buffer for execution, in order with everything submitted before it.
  It returns immediately; the GPU runs it when it can.
- `present(output)` hands the acquired image back to the display system. In `wgpu` 31
  presentation goes through the queue; older tutorials call `output.present()` instead.
- `Ok(())` — this frame is done. Errors from the acquire path have already returned.

> **Rust for C++ — destructors and scopes.** The brace block around the render pass is
> doing what a C++ scope does: it ends the lifetime of a local, which runs its destructor
> and releases the encoder borrow. Rust's drop order is deterministic (reverse declaration
> order), so this pattern is reliable, not a hack.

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

- `state.update()` — reserved for animation and input state. It is empty today, and the
  call site is here so later chapters do not have to restructure the event handler.
- `render()` now returns a `Result`, so the event handler must handle it; a winit callback
  still cannot return an error.
- On `Err`, the message is logged (with `RUST_LOG` set, the real diagnostic appears) and the
  loop exits. Continuing after a lost device would just produce more errors.
- `log::error!("{e}")` — inline format capture: `{e}` expands to `e`, no
  `, e` argument needed.

### 2.22 Escape, moved out

```rust
fn handle_key(&mut self, event_loop: &ActiveEventLoop, code: KeyCode, is_pressed: bool) {
    match (code, is_pressed) {
        (KeyCode::Escape, true) => event_loop.exit(),
        _ => {}
    }
}
```

- This is the match from chapter 1, moved into `State` so input handling does not grow
  inside `App`.
- `&mut self` even though nothing is mutated yet: later chapters add camera state that keys
  will modify.
- `event_loop` is passed in because `State` does not own the loop and must not store it.

### 2.23 A typed event loop

```rust
let event_loop = EventLoop::with_user_event().build()?;
```

- `with_user_event()` builds a loop with a user-event type; `build()` finalizes it. The
  type is `State`, which is why the impl is `ApplicationHandler<State> for App`.
- On native, nothing sends user events; on the web, the finished `State` arrives through
  them (see Web notes). Using the typed loop in both builds keeps one signature.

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

Every frame after that:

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

Two things are worth noticing. The surface is configured by a *window event*, not by
`new`, so the first frame or two can legitimately be skipped. And `render` ends by
requesting another redraw, so the loop is self-sustaining: the program redraws as fast as
the presentation mode allows.

## Run it

```sh
RUST_LOG=info cargo run
```

You should get a window filled with a dark blue that stays blue as you resize it. Moving
the window between monitors should keep the color identical; resizing should not stretch
or leave garbage at the edges, because `resize` reconfigures the image ring. `Esc` or the
close button quits.

If it does not work:

| Symptom | Likely cause |
|---|---|
| Window stays empty or unstyled | No `Resized` event yet, so the surface was never configured — resize the window by hand to force one. |
| Panic at `request_adapter` | No compatible adapter: no GPU, a headless session, or a backend disabled by the build. |
| `Surface error: Outdated` repeatedly | The window is minimized or the swap chain is out of date; restore the window. |
| Clear color looks wrong / too dark | A non-sRGB format was chosen (2.4). |
| Validation error mentioning Vulkan SDK | An old Vulkan SDK can produce false positives; update it. |
| `Lost device` immediately | The driver reset or the GPU disappeared; restart, and check driver logs with `RUST_LOG=wgpu_hal=trace`. |

## Web notes

The native path omits the upstream `#[cfg(target_arch = "wasm32")]` branches. If you
build for the browser:

- The instance uses `wgpu::Backends::GL` and the `webgl` feature, because WebGPU is not
  available everywhere.
- `required_limits` becomes `wgpu::Limits::downlevel_webgl2_defaults()`, which is lower
  than the native baseline.
- WebGL caps surface dimensions at 2048 pixels; you must clamp `config.width` and
  `config.height` with `.min(2048)`.
- `resumed` cannot block, so the future is spawned with
  `wasm_bindgen_futures::spawn_local` and the resulting `State` is sent back through an
  `EventLoopProxy` as a user event. That is what `ApplicationHandler<State>` and
  `with_user_event()` are for.
- The window is an existing `<canvas>` element selected with
  `WindowAttributesExtWebSys::with_canvas`, not an OS window.

## Exercises

1. **Change the clear color.** Try `(0.0, 1.0, 0.0, 1.0)`, then an alpha below `1.0` with
   the surface's first supported alpha mode. What does the window show?
2. **Print the adapter.** After `request_adapter`, log `adapter.get_info()`; it reports the
   backend, device name and device type. Run on a laptop and see whether you got the
   integrated or discrete GPU.
3. **Mouse-driven clear color** (the upstream challenge). Handle
   `WindowEvent::CursorMoved`, store a color in `State`, and use it in the clear. Remember
   that cursor positions are in physical pixels by default.
4. **Choose Fifo explicitly.** Replace `present_modes[0]` with `wgpu::PresentMode::Fifo`
   and compare frame pacing with `RUST_LOG=wgpu_hal=info`. Why is Fifo the safe default?

## What's next

Right now the render pass is empty: it clears and ends. Chapter 3 gives it something to
draw. You will write a WGSL shader with a vertex and a fragment stage, wrap it in a
`RenderPipeline` with a layout, a vertex format and a primitive topology, and call `draw`
inside the pass. Everything here — acquire, encode, submit, present — stays; only
the inside of the pass changes.

---

[← Previous: Dependencies and the window](01-window.md) · [Next: The Pipeline →](03-pipeline.md)
