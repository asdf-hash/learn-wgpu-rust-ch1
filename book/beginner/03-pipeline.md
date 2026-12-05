# The Pipeline

**Chapter 3** · **Code:** [upstream crate](https://github.com/sotrh/learn-wgpu/tree/master/code/beginner/tutorial3-pipeline) · **Upstream chapter:** [The Pipeline](https://sotrh.github.io/learn-wgpu/beginner/tutorial3-pipeline/)

## What this chapter adds

Chapter 2 clears a window every frame. This chapter draws a brown triangle in it with a **render pipeline**: all the state for a draw described in one immutable object, built once, bound per frame.

You write WGSL, load it into a `ShaderModule`, describe both shader stages, create the pipeline, and record a `draw`.

## Before you start

- `State` from chapter 2: `surface`, `device`, `queue`, `config`, `is_surface_configured`, `window`.
- `render()` already acquires, views, clears, submits and presents.
- `resize()` reconfigures the surface.
- `wgpu 31.0` and `winit 0.30` already in `Cargo.toml`.

---

## 3. Theory

### 3.1 A pipeline is a frozen description of one draw

OpenGL sets global, mutable state: a draw depends on everything bound before it. WebGPU, Vulkan and Metal bake everything a draw needs into an immutable pipeline and bind it with one call.

A `RenderPipeline` contains at least:

| Part | Question it answers |
|---|---|
| Vertex stage | which function runs per vertex, and what data arrives? |
| Primitive state | how vertices become triangles, and which side is front? |
| Rasterization | fill, line or point? clip or not? |
| Fragment stage | which function runs per fragment? |
| Color targets | how many outputs, which format, blended how? |
| Depth/stencil | is there a depth buffer, and what does it do? |
| Multisample | how many samples per pixel? |

Immutability lets the driver compile and validate once; binding per draw stays cheap.

> **Rust for C++ devs — descriptors.** wgpu objects take a struct of options, not builders or default arguments. Every field must be listed, including `None` and `Default::default()`. That is why the descriptors are long.

### 3.2 The life of a triangle

A draw of three vertices travels through fixed stages:

```
        one draw(0..3, 0..1)
                │
                ▼
   ┌─────────────────────────┐
   │ vertex shader           │   runs once per vertex
   │ vs_main(vertex_index)   │   outputs clip-space position
   └────────────┬────────────┘
                ▼
   ┌─────────────────────────┐
   │ primitive assembly      │   3 vertices → 1 triangle
   └────────────┬────────────┘
                ▼
   ┌─────────────────────────┐
   │ clipping, culling       │   outside the frustum or back-facing → discarded
   └────────────┬────────────┘
                ▼
   ┌─────────────────────────┐
   │ rasterization           │   triangle → fragments (one per covered sample)
   └────────────┬────────────┘
                ▼
   ┌─────────────────────────┐
   │ fragment shader         │   runs once per fragment
   │ fs_main(interpolated)   │   outputs a color
   └────────────┬────────────┘
                ▼
        blending → framebuffer (the surface image)
```

- The vertex shader outputs **clip space**, a `vec4<f32>`. The hardware divides by `w` to get NDC: `x` and `y` in `[-1, 1]`, `z` in `[0, 1]` in WebGPU.
- A **fragment** is a candidate contribution to a pixel, not a pixel. With one sample per pixel they coincide.

No geometry is uploaded: `draw(0..3, 0..1)` numbers the vertices `0`, `1`, `2`, and the shader turns each index into a position.

![Pipeline stages: vertex shader per vertex, primitive assembly, rasterization, fragment shader per fragment, then blend into the attachment.](../assets/diagrams/ch3-pipeline.svg){ .diagram }

<span class="figure-caption">The stages between the two shaders are configured by the pipeline descriptor, not by code you write.</span>

### 3.3 Shaders are programs in another language

```
shader.wgsl ──naga──▶ SPIR-V (Vulkan) │ MSL (Metal) │ HLSL (DX12) │ GLSL (OpenGL/WebGL)
```

`wgpu` translates WGSL through [naga](https://github.com/gfx-rs/wgpu/tree/trunk/naga). WGSL resembles small Rust but has its own types, standard library, and execution model: thousands of invocations in parallel.

A `ShaderModule` holds the compiled source. The pipeline selects functions by name: **entry points**, marked `@vertex` and `@fragment`. Names must differ between stages, hence `vs_main` and `fs_main`.

### 3.4 The pipeline layout is the shader's resource contract

Bind group layouts declare which resources a shader may read, at which binding numbers. The pipeline layout collects them:

```
PipelineLayout
 ├── bind group 0 layout  (buffers/textures at @group(0) @binding(n))
 ├── bind group 1 layout
 └── immediate data size   (push constants, if any)
```

This chapter's shaders read only builtins, so the layout is empty — but it must exist. `immediate_size` (push-constant bytes passed with a draw) is `0`.

### 3.5 Recording, submitting, presenting

```
encoder ──begin_render_pass──▶ RenderPass ──set_pipeline──▶ (state)
                                        └──draw──────────▶ (command)
encoder.finish() ──▶ CommandBuffer ──queue.submit()──▶ GPU executes later
surface image ────queue.present()──▶ compositor shows it
```

The pass records commands; the GPU executes them later. This is the content/queue timeline split from chapter 1.

The braces around the pass in `render()` are a borrow: `begin_render_pass` borrows the encoder mutably, `finish()` needs it back, and dropping the pass ends the borrow. Calling `finish()` inside the block does not compile.

### 3.6 What the pipeline deliberately does not decide

- **Vertex data** — positions come from the vertex index; chapter 4 fills `VertexState::buffers`.
- **Depth** — `depth_stencil: None`, so the last triangle drawn wins; chapter 8 adds it.
- **Per-frame values** — cameras, colors and lights go through buffers, never pipeline state.

---

## The code, in order

The work happens in `State::new`, in `State::render`, and in a new file next to `lib.rs`.

### 3.7 The shader file

Create `src/shader.wgsl`. First, what the vertex stage hands to the rasterizer:

```wgsl
struct VertexOutput {
    @builtin(position) clip_position: vec4<f32>,
};
```

- `struct VertexOutput { ... };` — a WGSL struct: comma-separated fields, optional trailing comma, semicolon to end.
- `@builtin(position)` — an attribute; `position` is supplied by the pipeline. On a vertex output it is the clip-space position (GLSL's `gl_Position`).
- `clip_position` — field name; any name works, the attribute gives it meaning.
- `vec4<f32>` — four 32-bit floats. WGSL vectors are generic; a bare `vec4` is invalid.

### 3.8 The vertex entry point

```wgsl
@vertex
fn vs_main(
    @builtin(vertex_index) in_vertex_index: u32,
) -> VertexOutput {
    var out: VertexOutput;
    let x = f32(1 - i32(in_vertex_index)) * 0.5;
    let y = f32(i32(in_vertex_index & 1u) * 2 - 1) * 0.5;
    out.clip_position = vec4<f32>(x, y, 0.0, 1.0);
    return out;
}
```

- `@vertex` — marks the entry point that `entry_point: Some("vs_main")` names.
- `fn vs_main(...) -> VertexOutput` — a function returning the struct; WGSL spells the return type with `->`.
- `@builtin(vertex_index) in_vertex_index: u32` — the parameter is fed by the builtin vertex index. Parameters are annotated like fields.
- `var out: VertexOutput;` — a mutable local. `var` requires a type and is zero-initialized without one.
- `let x = ...;` — an immutable local with inferred type. `let` cannot be reassigned; `var` can.
- `i32(in_vertex_index)` — cast to signed; WGSL has no implicit numeric conversions, so the subtraction needs signed integers.
- `1u` — an unsigned literal. A bare `1` is an abstract integer; `1u` is `u32`, which `&` with `in_vertex_index` requires.
- `in_vertex_index & 1u` — bitwise AND, giving the low bit: `0` for even indices, `1` for odd.
- `f32(...) * 0.5` — cast to float, then scale into clip space.
- `vec4<f32>(x, y, 0.0, 1.0)` — a vector constructor. `w = 1.0` avoids perspective division; `z = 0.0` is the near plane, fine without a depth test.
- `return out;` — the only exit; every field must be assigned first.

The arithmetic evaluates to:

| `vertex_index` | `x` | `y` | clip-space point |
|---|---|---|---|
| 0 | `0.5` | `-0.5` | bottom right |
| 1 | `0.0` | `0.5` | top center |
| 2 | `-0.5` | `-0.5` | bottom left |

Those points form an upward triangle covering the middle of the screen, wound counter-clockwise — which matters in 3.14.

### 3.9 The fragment entry point

```wgsl
@fragment
fn fs_main(in: VertexOutput) -> @location(0) vec4<f32> {
    return vec4<f32>(0.3, 0.2, 0.1, 1.0);
}
```

- `@fragment` — marks the entry point the pipeline calls `"fs_main"`.
- `in: VertexOutput` — values interpolated from the three vertices, per fragment. Unused here.
- `-> @location(0) vec4<f32>` — writes to color attachment `0`, matching `targets[0]`.
- `vec4<f32>(0.3, 0.2, 0.1, 1.0)` — brown, fully opaque. These are **linear** values; the sRGB surface format encodes them on write, so the result looks lighter.

### 3.10 Loading the shader

In `State::new`, after the surface configuration:

```rust
let shader = device.create_shader_module(wgpu::ShaderModuleDescriptor {
    label: Some("Shader"),
    source: wgpu::ShaderSource::Wgsl(include_str!("shader.wgsl").into()),
});
```

- `device.create_shader_module(...)` — compiles the WGSL through naga for the active backend.
- `label: Some("Shader")` — debug name, shown in validation errors. Label every object.
- `source:` — the shader text; `ShaderSource::Wgsl` wraps it.
- `include_str!("shader.wgsl")` — embeds the file at compile time, relative to the current file. No runtime IO.
- `.into()` — converts `&'static str` into the `Cow<str>` the variant stores; here it borrows, so no allocation.

`wgpu::include_wgsl!("shader.wgsl")` is the shorthand; the long form shows label and source separately.

### 3.11 The pipeline layout

```rust
let render_pipeline_layout =
    device.create_pipeline_layout(&wgpu::PipelineLayoutDescriptor {
        label: Some("Render Pipeline Layout"),
        bind_group_layouts: &[],
        immediate_size: 0,
    });
```

- `create_pipeline_layout(...)` — builds the resource contract from 3.4.
- `bind_group_layouts: &[]` — empty: no resources. Chapter 5 makes it `&[&texture_bind_group_layout]`.
- `immediate_size: 0` — no push-constant data; must match the shaders.
- The layout is separate from the pipeline so several pipelines can share it, and bind groups are created against it.

### 3.12 The vertex state

Everything up to 3.15 is one `RenderPipelineDescriptor`, shown a field group at a time.

```rust
let render_pipeline = device.create_render_pipeline(&wgpu::RenderPipelineDescriptor {
    label: Some("Render Pipeline"),
    layout: Some(&render_pipeline_layout),
    vertex: wgpu::VertexState {
        module: &shader,
        entry_point: Some("vs_main"),
        buffers: &[],
        compilation_options: Default::default(),
    },
```

- `label` — debug name.
- `layout: Some(&render_pipeline_layout)` — `None` would derive a layout from the shaders; explicit catches mismatches at creation.
- `vertex.module: &shader` — the module containing the entry point.
- `entry_point: Some("vs_main")` — the function name. `None` means "the only vertex entry point".
- `buffers: &[]` — no vertex buffers; chapter 4 fills this, and the count must match the shader inputs.
- `compilation_options: Default::default()` — naga flags such as pipeline-overridable constants.

### 3.13 The fragment state and its color target

```rust
    fragment: Some(wgpu::FragmentState {
        module: &shader,
        entry_point: Some("fs_main"),
        targets: &[Some(wgpu::ColorTargetState {
            format: config.format,
            blend: Some(wgpu::BlendState {
                color: wgpu::BlendComponent::REPLACE,
                alpha: wgpu::BlendComponent::REPLACE,
            }),
            write_mask: wgpu::ColorWrites::ALL,
        })],
        compilation_options: Default::default(),
    }),
```

- `fragment: Some(...)` — optional because a pipeline can be depth-only.
- `targets: &[...]` — one entry per color attachment; index matches `@location(n)`.
- `Some(ColorTargetState { ... })` — the outer `Option` lets a slot stay unused while indices stay stable.
- `format: config.format` — must match the attachment's format, or validation fails at draw time. It is also what performs sRGB encoding.
- `blend: Some(BlendState { color: REPLACE, alpha: REPLACE })` — the fragment replaces the pixel; alpha blending comes later.
- `write_mask: ColorWrites::ALL` — write red, green, blue and alpha.
- `compilation_options` — same as the vertex stage.

### 3.14 Primitive state: topology and culling

```rust
    primitive: wgpu::PrimitiveState {
        topology: wgpu::PrimitiveTopology::TriangleList,
        strip_index_format: None,
        front_face: wgpu::FrontFace::Ccw,
        cull_mode: Some(wgpu::Face::Back),
        polygon_mode: wgpu::PolygonMode::Fill,
        unclipped_depth: false,
        conservative: false,
    },
```

- `topology: TriangleList` — every three vertices form one triangle: 0-1-2, 3-4-5.
- `strip_index_format: None` — only meaningful for strip topologies.
- `front_face: Ccw` — the triangle from 3.8 is counter-clockwise, so it is front-facing.
- `cull_mode: Some(Face::Back)` — discard back faces before rasterization. Flip to `Front` and the triangle disappears.
- `polygon_mode: Fill` — `Line` and `Point` need features that are not enabled.
- `unclipped_depth: false` — clip outside the depth range; disabling needs `DEPTH_CLIP_CONTROL`.
- `conservative: false` — conservative rasterization needs `CONSERVATIVE_RASTERIZATION`.

### 3.15 The remaining pipeline state

```rust
    depth_stencil: None,
    multisample: wgpu::MultisampleState {
        count: 1,
        mask: !0,
        alpha_to_coverage_enabled: false,
    },
    multiview_mask: None,
    cache: None,
});
```

- `depth_stencil: None` — no depth attachment or test; last write wins. Chapter 8 replaces this.
- `multisample.count: 1` — one sample per pixel, no MSAA; must match the attachments.
- `mask: !0` — every sample enabled.
- `alpha_to_coverage_enabled: false` — turns fragment alpha into coverage; off unless used deliberately.
- `multiview_mask: None` — for rendering to array layers from one draw.
- `cache: None` — optional pipeline cache, useful on Android.
- `});` — closes the descriptor and the call, returning a `RenderPipeline`.

### 3.16 Storing the pipeline

```rust
Ok(Self {
    surface,
    device,
    queue,
    config,
    is_surface_configured: false,
    render_pipeline,
    window,
})
```

- Add the field to `State`; Rust has no partially initialized structs.
- `render_pipeline,` is field-init shorthand for `render_pipeline: render_pipeline`.
- `is_surface_configured` starts `false`; `resize()` sets it before the first frame.

### 3.17 Binding the pipeline in `render`

Inside the braces holding the render pass:

```rust
render_pass.set_pipeline(&self.render_pipeline);
```

- `set_pipeline` — makes this pipeline the state for later draws in the pass; cheap, since creation did the work.
- `&self.render_pipeline` — a borrow; the pass records the handle.
- Validation checks attachment formats, sample count and layout, and names the pipeline on failure.
- Pipelines can be switched between draws in one pass.

### 3.18 Drawing three vertices

```rust
render_pass.draw(0..3, 0..1);
```

- `0..3` — a `Range<u32>`: vertices `0`, `1`, `2`, the values `@builtin(vertex_index)` sees.
- `0..1` — the instance range; instancing repeats the vertex range with per-instance data (chapter 7).
- `draw` records the command; no GPU work happens until the command buffer is submitted.
- The pipeline must be set first, or validation fails.

### 3.19 The rest of `render` in wgpu 31

The pass is only built once the surface is configured:

```rust
fn render(&mut self) -> anyhow::Result<()> {
    self.window.request_redraw();

    // We can't render unless the surface is configured
    if !self.is_surface_configured {
        return Ok(());
    }
```

- The early return covers the first redraw, which can arrive before the first resize configures the surface.
- `return Ok(())` because the function now returns `Result`; acquiring a texture can fail.

Acquiring returns an enum, not a `Result`:

```rust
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

- `Success` — the normal case: a `SurfaceTexture` to draw into.
- `Suboptimal` — still usable but out of date with the surface; the next resize fixes it.
- `Timeout`, `Occluded`, `Validation` — skip the frame. `|` is an or-pattern: one arm, three variants.
- `Outdated` — reconfigure and skip the frame; the next redraw uses the new configuration.
- `Lost` — the device or swap chain is gone; recovery means recreating every resource, so `anyhow::bail!` returns an error instead.
- The match is exhaustive: a new variant would be a compile error.

Submission and presentation:

```rust
self.queue.submit(iter::once(encoder.finish()));
self.queue.present(output);
```

- `encoder.finish()` — consumes the encoder and produces a `CommandBuffer`; the pass had to be dropped first.
- `iter::once(...)` — yields one command buffer without allocating; `submit` takes anything iterable.
- `queue.submit` — hands the buffer to the GPU and returns immediately.
- `queue.present(output)` — wgpu 31 presents on the queue; older versions called `output.present()`.

### 3.20 Handling the error in the event loop

`render` returns `Result`, but the winit callback returns `()`:

```rust
WindowEvent::RedrawRequested => {
    state.update();
    match state.render() {
        Ok(_) => {}
        Err(e) => {
            // Log the error and exit gracefully
            log::error!("{e}");
            event_loop.exit();
        }
    }
}
```

- `state.update()` — new, empty, called once per frame before rendering.
- `match state.render()` — no `?` available; the callback's return type is fixed by the trait.
- `log::error!("{e}")` — inline format arguments print `e` with `Display`.
- `event_loop.exit()` — a lost device is not recoverable here, so the app closes.

---

## Putting it together

Once, in `State::new`:

```
shader.wgsl ──include_str!──▶ ShaderModule
                                   │  vs_main, fs_main
PipelineLayout (no bind groups) ───┤
VertexState   (no vertex buffers) ─┼──▶ RenderPipeline
FragmentState (surface format) ────┤
PrimitiveState (TriangleList, CCW, cull back)
```

Per frame:

```
RedrawRequested
 ├── update()                      (empty for now)
 └── render()
      ├── get_current_texture()    → image from the swap chain
      ├── create_view()            → view of that image
      ├── begin_render_pass()      → clear to (0.1, 0.2, 0.3)
      │     ├── set_pipeline()
      │     └── draw(0..3, 0..1)
      ├── finish()                 → command buffer
      ├── submit()                 → GPU runs the pass
      └── present()                → compositor shows the image
```

The clear fills the attachment; the triangle is rasterized over it. Nothing in `render` waits.

---

## Run it

```sh
cargo run
```

A brown triangle pointing up, centered, reaching halfway to the edges.

Colors look lighter than the numbers because the surface is sRGB: linear `0.1, 0.2, 0.3` becomes roughly `0.37, 0.50, 0.59`, a pale blue-gray; `0.3, 0.2, 0.1` becomes light brown.

| Symptom | Likely cause |
|---|---|
| Clear color only, no triangle | `cull_mode` and winding disagree; `Cw` culls the 3.8 triangle. |
| Clear color, no validation error | `set_pipeline` or `draw` missing, or no color attachment. |
| Validation error, pipeline/pass | `ColorTargetState::format` differs from the attachment (usually `config.format`). |
| Validation error, vertex stage | `entry_point` is not `@vertex`, or misspelled. |
| Panic at startup | Shader failed to compile; `RUST_LOG=info` shows naga's message and line. |
| Triangle, wrong colors | Surface is not sRGB, so linear values are written directly. |

Shader errors surface at pipeline creation, not module creation, with the WGSL line and column.

---

## Web notes

- The instance uses `Backends::GL` and `Limits::downlevel_webgl2_defaults()`; the `webgl` feature is wasm-only.
- The window is an existing `<canvas>`, attached with `WindowAttributesExtWebSys::with_canvas`.
- `resumed` cannot block, so `State::new` runs in a spawned future and returns through an `EventLoopProxy`: hence `ApplicationHandler<State>` and `EventLoop::with_user_event()`.
- Logging and panics go to the console via `console_log` and `console_error_panic_hook`.

Shader and pipeline are identical on both targets.

---

## Exercises

1. **Change the color.** Output `vec4<f32>(0.0, 0.8, 0.4, 1.0)`; predict the sRGB result first.
2. **Break the winding.** Set `front_face: Cw` and run; the triangle vanishes. Then set `cull_mode: None` and explain why it returns.
3. **Move the triangle.** Add `0.25` to `x` in the shader; then multiply by `2.0`. Describe both in clip space.
4. **Draw six vertices.** Use `draw(0..6, 0..1)`. Two triangles, same three positions, because the math repeats for indices 3–5. Why is the result unchanged?

---

## What's next

The pipeline says how to draw, not what: every vertex is identical. Chapter 4 adds real geometry — a `VertexBufferLayout`, a buffer uploaded with `create_buffer_init`, an index buffer, and a `buffers: &[...]` field.

---

[← Previous: The Surface](02-surface.md) · [Next: Buffers and Indices →](04-buffer.md)
