# The Pipeline

**Chapter 3** · **Code:** [upstream crate](https://github.com/sotrh/learn-wgpu/tree/master/code/beginner/tutorial3-pipeline) · **Upstream chapter:** [The Pipeline](https://sotrh.github.io/learn-wgpu/beginner/tutorial3-pipeline/)

## What this chapter adds

Chapter 2 ends with a window that is cleared to a flat color every frame. This chapter
puts a brown triangle in it. Between those two states sits the object that describes
*how* the GPU turns data into pixels: the **render pipeline**.

You will write your first shader (in WGSL, a language that is not Rust), load it into a
`ShaderModule`, describe the two shader stages and the fixed-function state around them,
create a `RenderPipeline`, and record your first `draw` call inside the render pass. The
pipeline is built once at startup; the per-frame code grows by two lines.

## Before you start

- `State` from chapter 2: `surface`, `device`, `queue`, `config`, `is_surface_configured`,
  and `window`.
- `render()` already acquires the next surface texture, creates a view, opens a render
  pass with `LoadOp::Clear`, submits the encoder and presents the image.
- `resize()` reconfigures the surface and sets `is_surface_configured`.
- `Cargo.toml` already has `wgpu = "31.0"`, `winit = "0.30"`, `anyhow`, `pollster`,
  `env_logger`.

Nothing from the GPU object model changes here. You are adding a new resource on the same
`device`, and submitting work through the same `queue`.

---

## 3. Theory

### 3.1 A pipeline is a frozen description of one draw

In OpenGL you set state as you go: bind a program, enable culling, set the depth test,
then draw. The state is global and mutable, and a draw call depends on everything that
happened before it.

WebGPU, Vulkan and Metal invert that. You describe **all** the state a draw needs in one
immutable object, create it up front, and then bind that object with a single call. That
object is the pipeline. For rasterization it is a `RenderPipeline`; compute has
`ComputePipeline`.

A render pipeline contains, at minimum:

| Part | Question it answers |
|---|---|
| Vertex stage | Which shader function runs per vertex? What vertex data arrives? |
| Primitive state | How are vertices assembled into triangles? Which side is front? |
| Rasterization state | Fill, line or point? Clip or not? Conservative or not? |
| Fragment stage | Which shader function runs per fragment? |
| Color targets | How many outputs, in what format, blended how? |
| Depth/stencil | Is there a depth buffer, and what does it do? |
| Multisample | How many samples per pixel? |

Because it is immutable, the driver can compile and validate it once, and binding it per
draw is cheap. The cost moves from "every draw depends on prior state" to "every draw
names its state explicitly".

> **Rust for C++ devs — the descriptor pattern.** Every wgpu object is created by passing
> a struct full of options: `device.create_render_pipeline(&RenderPipelineDescriptor { ... })`.
> There are no builder chains and no optional arguments. Fields you do not need are `None`
> or `Default::default()`, and the struct literal must list every field — the compiler
> refuses a missing one. That is why these descriptors look long compared with a C++ call
> with defaulted parameters.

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

Two coordinate facts matter now:

- The vertex shader outputs **clip space**, a `vec4<f32>`. The hardware divides by `w`
  to get normalized device coordinates: `x` and `y` in `[-1, 1]`, with `-1` at the left and
  bottom, `+1` at the right and top. `z` is in `[0, 1]` in WebGPU, `0` at the near plane.
- A **fragment** is not a pixel. It is a candidate contribution to a pixel. With one
  sample per pixel (this chapter), they coincide. With multisampling, several fragments
  can land in one pixel.

The vertex shader in this chapter receives no vertex buffer. Instead it reads
`@builtin(vertex_index)`: the number the rasterizer assigns to each vertex of the draw.
Drawing `0..3` gives indices `0`, `1`, `2`, which the shader turns into three positions.
That is enough to draw a triangle without uploading any geometry.

![Pipeline stages: vertex shader per vertex, primitive assembly, rasterization, fragment shader per fragment, then blend into the attachment.](../assets/diagrams/ch3-pipeline.svg){ .diagram }

<span class="figure-caption">The stages between the two shaders are configured by the pipeline descriptor, not by code you write.</span>

### 3.3 Shaders are programs in another language

A shader is not Rust compiled for the CPU. It is source text in a shading language that
the GPU API compiles for the actual backend:

```
shader.wgsl ──naga──▶ SPIR-V (Vulkan) │ MSL (Metal) │ HLSL (DX12) │ GLSL (OpenGL/WebGL)
```

`wgpu` uses [naga](https://github.com/gfx-rs/wgpu/tree/trunk/naga) for that translation.
The language is **WGSL**, the WebGPU Shading Language. It looks like a small Rust, and
that resemblance is a trap: it has its own type rules, its own standard library, and its
own execution model (one invocation per vertex or per fragment, thousands in parallel).

A `ShaderModule` is the compiled shader source. It can contain several functions, and a
pipeline picks one per stage by name: those are the **entry points**, marked `@vertex` and
`@fragment`. The names must differ between stages in current WGSL, which is why the
convention in this tutorial is `vs_main` and `fs_main`.

### 3.4 The pipeline layout is the shader's resource contract

A shader can read resources: uniform buffers, textures, samplers. Which ones, and at which
binding numbers, is declared by **bind group layouts**. The pipeline layout collects
those layouts and tells the pipeline what it is allowed to bind:

```
PipelineLayout
 ├── bind group 0 layout  (buffers/textures at @group(0) @binding(n))
 ├── bind group 1 layout
 └── immediate data size   (push constants, if any)
```

This chapter's shaders read nothing but builtins, so the layout is empty. It still has to
exist: the pipeline needs an explicit contract, even an empty one. The layout will grow in
chapter 5, when the shader starts sampling a texture.

`immediate_size` is the size in bytes of push-constant-style data passed directly with a
draw. It is `0` here because nothing is passed.

### 3.5 Recording, submitting, presenting

The render pass does not execute anything. It records commands:

```
encoder ──begin_render_pass──▶ RenderPass ──set_pipeline──▶ (state)
                                        └──draw──────────▶ (command)
encoder.finish() ──▶ CommandBuffer ──queue.submit()──▶ GPU executes later
surface image ────queue.present()──▶ compositor shows it
```

This is the content timeline / queue timeline split from chapter 1 in practice. Your CPU
code builds a buffer of commands; the GPU consumes it when it gets to it. Nothing you do
inside the pass waits for the GPU.

That also explains the extra braces around the pass in `render()`. `begin_render_pass`
borrows the encoder mutably. The borrow lasts as long as the pass exists, and
`encoder.finish()` needs the encoder back. Dropping the pass at the end of a block ends
the borrow, and the borrow checker enforces it: calling `finish()` inside the block does
not compile.

### 3.6 What the pipeline deliberately does not decide

- **Vertex data.** There is none yet; positions come from the vertex index. Chapter 4 adds
  a vertex buffer and fills in `VertexState::buffers`.
- **Depth.** `depth_stencil` is `None`. Without it, the last triangle drawn wins, no matter
  where it is in space. Chapter 8 adds a depth buffer.
- **Per-frame values.** A pipeline is static. Anything that changes per frame (camera
  matrices, colors, light positions) goes through buffers, not through pipeline state.

---

## The code, in order

The work happens in `State::new`, in `State::render`, and in a new file next to `lib.rs`.
The snippets below are in the order you would add them.

### 3.7 The shader file

Create `src/shader.wgsl` next to `lib.rs`. It contains two entry points. First, the data
the vertex stage hands to the rasterizer:

```wgsl
struct VertexOutput {
    @builtin(position) clip_position: vec4<f32>,
};
```

- `struct VertexOutput { ... };` — a WGSL structure. Fields are separated by commas (the
  trailing comma is allowed, as in Rust), and the declaration ends with a semicolon.
- `@builtin(position)` — an **attribute**: metadata on a field or function. `position` is
  a builtin, meaning its value is defined by the pipeline rather than passed by your code.
  On a vertex output, it is the clip-space position the rasterizer must use. It is the
  equivalent of `gl_Position` in GLSL.
- `clip_position` — the field name. Any name works; the attribute is what gives it meaning.
- `vec4<f32>` — a 4-component vector of 32-bit floats. WGSL vector types are generic over
  the component type; `vec2<f32>`, `vec3<u32>` and so on are separate types. A bare
  `vec4` is not valid.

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

- `@vertex` — marks this function as a vertex entry point. A pipeline's
  `entry_point: Some("vs_main")` refers to this name.
- `fn vs_main(...) -> VertexOutput` — a function returning the struct. WGSL spells the
  return type with `->`, like Rust.
- `@builtin(vertex_index) in_vertex_index: u32` — the parameter is fed by the builtin
  `vertex_index`: the index of the vertex within the draw call. Drawing `0..3` gives
  `0`, `1`, `2`. Parameters are annotated the same way struct fields are.
- `var out: VertexOutput;` — a mutable local. WGSL requires an explicit type on `var`,
  and `var` without an initializer is zero-initialized.
- `let x = ...;` — an immutable local with an inferred type. `let` cannot be reassigned;
  `var` can. This is the same split as Rust's `let` / `let mut`, spelled differently.
- `i32(in_vertex_index)` — a cast from unsigned to signed 32-bit. WGSL has no implicit
  numeric conversions, so the subtraction needs signed integers.
- `1u` — an unsigned literal. `1` would be an abstract integer that infers from context;
  `1u` is explicitly `u32`, which the bitwise `&` with `in_vertex_index` requires.
- `in_vertex_index & 1u` — bitwise AND, giving the low bit: `0` for even indices, `1` for
  odd ones.
- `f32(...) * 0.5` — cast the integer result to float, then scale into clip space.
- `vec4<f32>(x, y, 0.0, 1.0)` — a vector constructor from four scalars. `w = 1.0` means
  no perspective division will move the point; `z = 0.0` is the near plane, which is fine
  because there is no depth test yet.
- `return out;` — the only exit. Every field of `VertexOutput` must be assigned before
  return; the compiler enforces it.

The arithmetic looks cryptic, so evaluate it:

| `vertex_index` | `x` | `y` | clip-space point |
|---|---|---|---|
| 0 | `0.5` | `-0.5` | bottom right |
| 1 | `0.0` | `0.5` | top center |
| 2 | `-0.5` | `-0.5` | bottom left |

Those three points form a triangle covering the middle of the screen, with the top vertex
pointing up. They are also ordered counter-clockwise, which matters in 3.14.

### 3.9 The fragment entry point

```wgsl
@fragment
fn fs_main(in: VertexOutput) -> @location(0) vec4<f32> {
    return vec4<f32>(0.3, 0.2, 0.1, 1.0);
}
```

- `@fragment` — marks the fragment entry point. The pipeline refers to it as `"fs_main"`.
- `in: VertexOutput` — the values interpolated from the three vertices, per fragment.
  The parameter is unused here; the color is constant. (The compiler may warn about the
  unused parameter in some toolchains; it is part of the interface regardless.)
- `-> @location(0) vec4<f32>` — the return value is written to color attachment index
  `0`. "Location" means "which color target", and it must line up with the `targets`
  array in the pipeline's fragment state.
- `vec4<f32>(0.3, 0.2, 0.1, 1.0)` — a brown, fully opaque. These components are **linear**
  values. Because the surface format is sRGB (chapter 2 picks an sRGB format when the
  surface offers one), the GPU encodes them to sRGB on write, which is why the result
  looks lighter than `0.3` suggests.

### 3.10 Loading the shader

Back in `lib.rs`, inside `State::new`, after the surface configuration:

```rust
let shader = device.create_shader_module(wgpu::ShaderModuleDescriptor {
    label: Some("Shader"),
    source: wgpu::ShaderSource::Wgsl(include_str!("shader.wgsl").into()),
});
```

- `device.create_shader_module(...)` — compiles the WGSL through naga for the active
  backend and returns a `ShaderModule` handle. The pipeline creation later consumes it.
- `label: Some("Shader")` — an optional debug name. `wgpu` shows labels in validation
  errors, so label every object you create; it is the difference between "bind group 0 is
  invalid" and "the material bind group is invalid".
- `source:` — where the text comes from. `ShaderSource::Wgsl` wraps the source string.
  Other variants exist for SPIR-V (behind a feature) and for naga IR.
- `include_str!("shader.wgsl")` — a macro that embeds the file's contents into the binary
  at compile time. The path is relative to the file containing the macro, so no runtime
  file IO, no working-directory surprises, and the shader ships inside the executable.
- `.into()` — converts `&'static str` into the `Cow<str>` the variant stores. A `Cow` is
  "borrowed or owned"; here it borrows the embedded string, so no allocation.

There is a shorthand for exactly this call (`wgpu::include_wgsl!("shader.wgsl")`); the
long form is shown because it makes the two pieces — label and source — visible.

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
- `bind_group_layouts: &[]` — an empty slice: the shaders bind no resources. When you add
  a texture in chapter 5, this becomes `&[&texture_bind_group_layout]`.
- `immediate_size: 0` — no push-constant data. This field is the size in bytes you may pass
  directly with a draw; it must match what the shaders declare.
- The layout is a separate object from the pipeline because several pipelines can share
  one layout, and bind groups are created against the layout, not the pipeline.

### 3.12 The vertex state

Everything from here to 3.15 is one expression: fields of the
`RenderPipelineDescriptor` passed to `create_render_pipeline`. They are shown one group at
a time.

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

- `label` — debug name, as before.
- `layout: Some(&render_pipeline_layout)` — `Option` because `None` is allowed: it asks
  wgpu to derive a layout from the shaders. Explicit is better here; it makes the contract
  visible and catches mismatches at pipeline creation instead of first draw.
- `vertex.module: &shader` — the module containing the entry point. The pipeline holds on
  to what it needs; the module can be dropped afterwards, though this code keeps it alive
  until the end of `new`.
- `entry_point: Some("vs_main")` — the function name. It is an `Option<&str>` in wgpu 31;
  `None` would mean "the shader has exactly one vertex entry point, use it". Naming it
  explicitly survives adding more entry points later.
- `buffers: &[]` — the vertex buffer layouts. Empty because the shader generates positions
  from the vertex index. Chapter 4 fills this in, and the count must match what the shader
  declares as inputs.
- `compilation_options: Default::default()` — naga compilation flags, notably
  pipeline-overridable constants. Defaults are fine until you need to specialize a shader
  without rewriting it.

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

- `fragment: Some(...)` — optional because a pipeline can be depth-only (shadow maps, for
  example). A pipeline that draws color must have it.
- `targets: &[...]` — one entry per color attachment the pass will have. The index in this
  array corresponds to `@location(n)` in the fragment shader, so this single entry is what
  `@location(0)` writes to.
- `Some(wgpu::ColorTargetState { ... })` — the outer `Option` allows a target slot to be
  unused (`None`) while keeping the indices stable.
- `format: config.format` — must match the format of the texture the pass attaches. The
  surface was configured with this format in chapter 2, and using anything else is a
  validation error at draw time. This is also why the fragment shader can return linear
  values: the sRGB format performs the encoding.
- `blend: Some(BlendState { color: REPLACE, alpha: REPLACE })` — the new fragment replaces
  the old pixel value. The alternative is arithmetic combination (alpha blending), which
  you will use for transparency much later.
- `write_mask: ColorWrites::ALL` — write red, green, blue and alpha. Masks are a bitflag;
  writing only color channels (no alpha) is legal and occasionally useful.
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

- `topology: TriangleList` — every three vertices form one triangle: 0-1-2, 3-4-5, and so
  on. Other topologies are `TriangleStrip`, `LineList`, `PointList` and friends.
- `strip_index_format: None` — only meaningful for strip topologies, where it says whether
  strip indices are 16- or 32-bit. Irrelevant for a list, so `None`.
- `front_face: Ccw` — a triangle is front-facing when its vertices wind counter-clockwise.
  The triangle from 3.8 is wound that way, so it passes.
- `cull_mode: Some(Face::Back)` — discard back-facing triangles before rasterization. This
  is free performance for closed meshes and, right now, the difference between seeing the
  triangle and seeing the clear color: flip this to `Front` and it disappears.
- `polygon_mode: Fill` — rasterize filled triangles. `Line` and `Point` require the
  `POLYGON_MODE_LINE` / `POLYGON_MODE_POINT` features, which are not enabled.
- `unclipped_depth: false` — clip fragments outside the depth range. Disabling it requires
  `DEPTH_CLIP_CONTROL` and is for techniques like shadow volume capping.
- `conservative: false` — conservative rasterization, which touches every pixel a triangle
  partially covers. Requires the `CONSERVATIVE_RASTERIZATION` feature.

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

- `depth_stencil: None` — no depth attachment and no depth test. Triangles are drawn in
  submission order and the last write wins. Chapter 8 replaces this with a real depth
  state.
- `multisample.count: 1` — one sample per pixel, so no MSAA. The count must match the
  attachments.
- `mask: !0` — all samples enabled. `!0` is the bitwise NOT of zero: every bit set, the
  idiomatic "all" for a mask.
- `alpha_to_coverage_enabled: false` — an anti-aliasing technique that turns fragment
  alpha into sample coverage. Leave it off unless you are using it deliberately.
- `multiview_mask: None` — for rendering to several layers of an array texture from one
  draw. Not used here.
- `cache: None` — an optional pipeline cache. It matters on Android, where shader
  compilation is slow and can be persisted.
- `});` — closes both the descriptor and the call. The result is a `RenderPipeline`.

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

- The new field must be added to `State` and initialized here; Rust has no partially
  initialized structs.
- Field init shorthand again: `render_pipeline,` means `render_pipeline: render_pipeline`.
- `is_surface_configured` starts `false`: `resize()` will configure the surface and set it
  to `true` before the first frame.

### 3.17 Binding the pipeline in `render`

Inside the braces that hold the render pass, after the pass is created and before it is
dropped:

```rust
render_pass.set_pipeline(&self.render_pipeline);
```

- `set_pipeline` — makes this pipeline the active state for subsequent draws in this pass.
  It is cheap; the expensive work happened at creation.
- `&self.render_pipeline` — a borrow; the pass records the handle, it does not take
  ownership.
- Setting a pipeline validates it against the pass: attachment formats, sample count and
  layout must all agree. A mismatch produces a validation error naming the pipeline, not a
  silent wrong image.
- You can switch pipelines between draws inside one pass. That is how a frame draws opaque
  geometry, then a different pipeline for transparent geometry, all in one pass.

### 3.18 Drawing three vertices

```rust
render_pass.draw(0..3, 0..1);
```

- `0..3` — a `Range<u32>`: vertices `0`, `1`, `2`. These are the values the vertex shader
  sees as `@builtin(vertex_index)`.
- `0..1` — the instance range: one instance. Instancing repeats the same vertex range with
  per-instance data, which chapter 7 uses.
- `draw` records the command. No GPU work happens here; the work is submitted when the
  encoder is finished and the queue is given the command buffer.
- The pipeline must have been set before this call, or validation fails.

### 3.19 The rest of `render` in wgpu 31

Two parts of `render` changed shape since older tutorials, and both are easy to misread.

First, the pass is only worth building once the surface has a configuration:

```rust
fn render(&mut self) -> anyhow::Result<()> {
    self.window.request_redraw();

    // We can't render unless the surface is configured
    if !self.is_surface_configured {
        return Ok(());
    }
```

- The early return handles the first redraw, which can arrive before the first resize
  event has configured the surface. Without it, acquiring a texture from an unconfigured
  surface is a validation error.
- `return Ok(())` rather than `return`: the function now returns `Result`, because
  acquiring a texture can fail.

Second, acquiring the next image returns an enum rather than a `Result`:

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

- `Success` — the normal case: you get a `SurfaceTexture` to render into.
- `Suboptimal` — the swap chain still works but no longer matches the surface (a resize
  that has not been handled yet). Rendering this frame is fine; the next resize fixes it.
- `Timeout`, `Occluded`, `Validation` — skip the frame. An occluded window is not visible,
  so there is nothing to draw; a timeout means the compositor did not hand over an image
  in time. The `|` between patterns is an or-pattern: all three share one arm.
- `Outdated` — the configuration no longer matches the surface. Reconfigure and skip the
  frame; the next redraw uses the new configuration.
- `Lost` — the device or swap chain is gone. Recovering means recreating every GPU
  resource, which this tutorial does not attempt; `anyhow::bail!` returns an error instead.
  `bail!` is `return Err(anyhow::anyhow!(...))` in one macro.
- The match is exhaustive: wgpu 31's enum has exactly these variants, and a new one would
  be a compile error rather than a silent fallthrough.

At the end of `render`, submission and presentation:

```rust
self.queue.submit(iter::once(encoder.finish()));
self.queue.present(output);
```

- `encoder.finish()` — closes the encoder and produces a `CommandBuffer`. This consumes the
  encoder, which is why the render pass had to be dropped first.
- `iter::once(...)` — an iterator yielding one command buffer, from `std::iter`, which
  the file imports as `use std::{iter, sync::Arc};`. `submit` takes anything iterable, so
  `[cmd]` or `vec![cmd]` would also work; `once` avoids allocating.
- `queue.submit` — hands the buffer to the GPU. It returns immediately; the GPU executes
  the commands asynchronously.
- `queue.present(output)` — in wgpu 31, presentation is a queue operation. Older versions
  called `output.present()` on the texture; the effect is the same: the image is handed to
  the compositor for display.

### 3.20 Handling the error in the event loop

`render` now returns a `Result`, but the winit callback returns `()`. The conversion
happens in `window_event`:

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

- `state.update()` — a new empty method, called once per frame before rendering. It is
  where per-frame logic that is not drawing (animation, input-driven movement) will go.
- `match state.render()` — handles both outcomes. There is no `?` available because the
  callback's return type is fixed by the trait.
- `log::error!("{e}")` — inline format arguments: `{e}` prints the value of `e` using its
  `Display` implementation. The old form was `log::error!("{}", e)`.
- `event_loop.exit()` — a lost device is not recoverable here, so the application closes
  instead of spinning on a dead surface. A real application would recreate the device and
  all resources that depend on it.

The keyboard handling moved into its own method for the same reason: `window_event` stays
a dispatcher, and `handle_key` holds the mapping from keys to actions.

---

## Putting it together

Construction, once, during `State::new`:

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

The clear and the draw are recorded into the same pass, in that order. The clear fills the
attachment, then the triangle is rasterized over it. Both are on the GPU timeline; nothing
in `render` waits for either.

---

## Run it

```sh
cargo run
```

You should see the dark background from chapter 2 with a brown triangle in the middle,
pointing up. The triangle covers the center and reaches halfway to the edges of the
window.

The colors look lighter than the raw numbers because the surface format is sRGB: `0.1,
0.2, 0.3` in linear space becomes roughly `0.37, 0.50, 0.59` after sRGB encoding, a pale
blue-gray. The triangle's `0.3, 0.2, 0.1` becomes a light brown.

If the window stays at the clear color:

| Symptom | Likely cause |
|---|---|
| Clear color only, no triangle | `cull_mode` and winding disagree: with `Ccw` and the vertices in 3.8, switching `front_face` to `Cw` culls it. |
| Clear color only, no validation error | `set_pipeline` or `draw` is missing, or the pass has no color attachment. |
| Validation error about pipeline/pass compatibility | `ColorTargetState::format` does not match the attachment's format (usually `config.format`). |
| Validation error about the vertex stage | `entry_point` names a function that is not marked `@vertex`, or the name is misspelled. |
| Panic at startup, no shader error | The shader failed to compile; run with `RUST_LOG=info` to see naga's message with the line number. |
| Triangle but wrong colors | The surface is not sRGB, so linear values are written directly and appear darker. |

Shader compile errors are reported when the pipeline is created, not when the module is
created. The validation message includes the WGSL line and column.

---

## Web notes

The chapter's crate also builds for WebAssembly. The differences are entirely in setup:

- The instance uses `Backends::GL` and `Limits::downlevel_webgl2_defaults()`, because
  WebGL2 does not expose the full feature set. The `webgl` feature on `wgpu` is enabled
  only for `wasm32`.
- The window is an existing `<canvas>`: `WindowAttributesExtWebSys::with_canvas` attaches
  winit to the element instead of creating an OS window.
- `resumed` cannot block on the web, so `State::new` runs in a spawned future and sends the
  finished `State` back through an `EventLoopProxy`. That is why the trait is
  `ApplicationHandler<State>` and the loop is built with `EventLoop::with_user_event()`.
  Native-only code can write `ApplicationHandler` and `EventLoop::new()`.
- Logging goes to the browser console through `console_log`, and panics through
  `console_error_panic_hook`.

The shader and the pipeline description are identical on both targets.

---

## Exercises

1. **Change the color.** Make the fragment shader output `vec4<f32>(0.0, 0.8, 0.4, 1.0)`.
   Predict how it looks with sRGB encoding before you run it.
2. **Break the winding.** Set `front_face: wgpu::FrontFace::Cw` and run. The triangle
   disappears. Then set `cull_mode: None` and explain why it comes back with `Cw` still
   set. This is the fastest way to build intuition for winding and culling.
3. **Move the triangle.** Add `0.25` to `x` in the vertex shader. Where does the triangle
   go, and what happens at the right edge? Then multiply by `2.0` and describe the result
   in clip-space terms.
4. **Draw six vertices.** Change the call to `draw(0..6, 0..1)`. Two triangles are drawn
   with the same three positions, because the vertex shader's math repeats for indices 3,
   4 and 5. What does the second triangle cover, and why is the result identical on
   screen?

---

## What's next

The pipeline describes how to draw, but not *what* to draw: the positions are computed
from an index, and every vertex is identical in shape. Chapter 4 adds real vertex data —
a `VertexBufferLayout` describing the memory layout, a `Buffer` uploaded with
`create_buffer_init`, an index buffer for reusing vertices, and a `buffers: &[...]` field
in the vertex state. That is also where the pipeline starts to depend on data rather than
only on shader code.

---

[← Previous: The Surface](02-surface.md) · [Next: Buffers and Indices →](04-buffer.md)
