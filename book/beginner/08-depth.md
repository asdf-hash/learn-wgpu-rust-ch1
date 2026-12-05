# The Depth Buffer

**Code:** [upstream crate](https://github.com/sotrh/learn-wgpu/tree/master/code/beginner/tutorial8-depth) · **Upstream chapter:** [The Depth Buffer](https://sotrh.github.io/learn-wgpu/beginner/tutorial8-depth/)

## What this chapter adds

In chapter 7 the instanced forest looked fine from the starting camera, but walk around
it and objects in the back draw over objects in the front. The fix is one extra texture
and two descriptor changes: a **depth buffer** that stores one depth value per pixel, a
`depth_stencil` state on the render pipeline, and a depth attachment on the render pass.
No shader code changes at all. When you are done, the trees occlude each other correctly
from every angle, in any draw order.

## Before you start

- **The surface configuration.** `State` stores a `wgpu::SurfaceConfiguration` with the
  current `width`, `height` and `format`. The depth texture has to match the surface
  texture's size, so this config is the source of truth for both.
- **The render pipeline.** Chapter 3 built `RenderPipelineDescriptor`, including
  `primitive` and `multisample`. It has a `depth_stencil` field that has been `None` so
  far.
- **The `Texture` helper.** Chapter 5 introduced `texture::Texture`, a struct holding a
  `wgpu::Texture`, a `TextureView` and a `Sampler`, plus constructors such as
  `from_bytes`. This chapter adds another constructor to the same `impl`.
- **The render pass.** Chapter 2 set up `begin_render_pass` with a single color
  attachment. It also has a `depth_stencil_attachment` field, also `None` so far.
- **`resize`.** The surface is reconfigured when the window changes size, and the camera
  aspect ratio is updated in the same place.

## Theory

### 8.1 The problem: the last draw wins

Without a depth test, the color attachment works like a plain 2D canvas. The GPU
rasterizes each triangle to pixels, runs the fragment shader, and writes the result. If a
later triangle covers the same pixel, it overwrites the earlier value. Draw order alone
decides what you see.

That is fine for 2D, where you can sort sprites by a z-order you control. In 3D it breaks
down quickly:

```
   camera ──▶        draw far tree first        draw near tree first
                     ┌──────────────┐           ┌──────────────┐
                     │   ████       │           │   ████       │
                     │  ██████      │           │  ██████      │
                     │   ████       │           │   ████       │
                     └──────────────┘           └──────────────┘
                     near tree drawn last       far tree drawn last
                     = correct                  = far tree paints over near tree
```

You could sort objects back to front, but:

- A large object partly behind a small one cannot be ordered correctly as a whole.
- Objects that overlap *themselves* (a tree's own branches, any concave mesh) have no
  single correct order.
- The correct order changes with the camera, so it has to be recomputed every frame.

What you actually need is per-pixel ordering, decided at the moment each fragment is
written. That is what the depth buffer does.

### 8.2 One depth value per pixel

A depth buffer is a second attachment with exactly the same dimensions as the color
attachment, but one depth value per pixel instead of four color channels:

```
 color attachment (rgba)                depth attachment (one float)
 ┌────┬────┬────┬────┐                 ┌──────┬──────┬──────┬──────┐
 │    │    │    │    │                 │ 1.0  │ 1.0  │ 1.0  │ 1.0  │
 ├────┼────┼────┼────┤                 ├──────┼──────┼──────┼──────┤
 │    │    │    │    │                 │ 1.0  │ 0.42 │ 1.0  │ 1.0  │  ← near tree stored 0.42
 ├────┼────┼────┼────┤                 ├──────┼──────┼──────┼──────┤
 │    │    │    │    │                 │ 1.0  │ 1.0  │ 1.0  │ 1.0  │
 └────┴────┴────┴────┘                 └──────┴──────┴──────┴──────┘
```

For every fragment the GPU is about to write, the depth test does three things:

1. Read the stored depth for that pixel.
2. Compare it with the fragment's own depth using the configured **compare function**.
3. If the fragment passes, write its color **and** its depth. If it fails, discard the
   fragment: no color write, no depth write.

Smaller depth means closer to the camera, so a "less than" comparison keeps whichever
surface is nearest. With a buffer cleared to `1.0` (the far plane), the first fragment to
reach any pixel always passes, and later fragments only pass if they are closer.

This is a fixed-function stage of the pipeline. You do not write it in WGSL, and you do
not output depth from the fragment shader. The rasterizer already knows each fragment's
depth from the vertex positions.

### 8.3 Which depth value is compared

The vertex shader outputs a clip-space position. The hardware divides it by its `w`
component, producing normalized device coordinates (NDC), and interpolates the result
across the triangle. wgpu's NDC depth range is **0.0 to 1.0**:

| API | NDC z range |
|---|---|
| wgpu / WebGPU / D3D | 0.0 (near) … 1.0 (far) |
| OpenGL | −1.0 (near) … 1.0 (far) |

That difference is why chapter 6 multiplied the projection matrix by
`OPENGL_TO_WGPU_MATRIX`: `cgmath::perspective` produces OpenGL-style clip space, and the
correction maps it into wgpu's range. If you skip it, your depth values are half wrong and
objects disappear into the near plane.

Depth is also nonlinear in a perspective projection. Most of the precision sits close to
the camera, so a `znear` that is tiny compared to `zfar` (say `0.0001` and `1000`) spends
almost all depth bits on the first centimeter and produces z-fighting far away. The
camera in this chapter uses `znear = 0.1`, `zfar = 100.0`.

### 8.4 The depth texture is an attachment, not a sampled texture

A depth buffer is a texture with a depth format. Two facts decide how it is used:

- It is *rendered into*, so the texture needs the `RENDER_ATTACHMENT` usage.
- It may be *read later* by a shader (the exercise at the end does this), so it also gets
  `TEXTURE_BINDING`.

The pipeline and the attachment must agree on the format, and the attachment must match
the color attachment's dimensions. Those are validation rules, not conventions: a
mismatch is a `wgpu` validation error at draw time, not a wrong-looking image.

| Piece | Where it is declared |
|---|---|
| Texture format, size, usage | `wgpu::TextureDescriptor` |
| Which format the pipeline expects | `DepthStencilState::format` |
| Which texture the pass writes | `RenderPassDepthStencilAttachment::view` |

Keeping the format in one associated constant, `Texture::DEPTH_FORMAT`, is what stops
those three from drifting apart.

### 8.5 Clearing and storing

Each frame starts with stale depth values from the previous frame, so the attachment's
`load` operation clears it. Clearing to `1.0` means "infinitely far", which no fragment
can fail to beat.

`store` decides what happens to the depth values when the render pass ends:
`StoreOp::Store` keeps them (needed if you sample the texture later),
`StoreOp::Discard` throws them away and can be faster. This chapter stores, because the
texture is also created with `TEXTURE_BINDING` for later use.

There is no stencil buffer here. Depth and stencil are often packed into one texture, and
the API has fields for both; `stencil: wgpu::StencilState::default()` and
`stencil_ops: None` are the "stencil disabled" settings.

### 8.6 Compare functions

The compare function decides when a new fragment replaces the stored one. wgpu exposes
the full set:

| Variant | New fragment passes when |
|---|---|
| `Never` | never |
| `Less` | new depth < stored depth |
| `Equal` | new depth == stored depth |
| `LessEqual` | new depth <= stored depth |
| `Greater` | new depth > stored depth |
| `NotEqual` | new depth != stored depth |
| `GreaterEqual` | new depth >= stored depth |
| `Always` | always (depth testing effectively off) |

`Less` is what you want for a standard camera looking down −z with the near plane at 0:
nearer fragments have smaller depth. `LessEqual` is the common choice when you also want
coplanar surfaces (decals, shadow maps) to pass.

## The code, in order

Only five places change: one new constant and constructor in `texture.rs`, one field on
`State`, one line in `State::new`, one state in the pipeline descriptor, one line in
`resize`, and one attachment in `render`. `// ...` marks code from the previous chapter
that is unchanged.

### 8.7 One format, defined once

`texture.rs`:

```rust
impl Texture {
    pub const DEPTH_FORMAT: wgpu::TextureFormat = wgpu::TextureFormat::Depth32Float;
```

- `impl Texture { ... }` — the same `impl` block that holds `from_bytes`; associated items
  can be spread across as many `impl` blocks as you like.
- `pub const DEPTH_FORMAT` — an associated constant: `Texture::DEPTH_FORMAT`, no instance
  needed. This is the Rust form of a `static constexpr` member.
- `wgpu::TextureFormat::Depth32Float` — 32 bits of floating-point depth per pixel, the
  format upstream uses throughout. It is not a color format and it is not filterable:
  depth is read as a depth texture, either directly or through a comparison sampler. It has
  no sRGB variant; depth is not a color.
- The constant is used in two places that must agree: the texture descriptor and the
  pipeline's `DepthStencilState`. Naming it once makes them agree by construction.

> **Rust for C++ — associated constants.** `Type::CONST` is resolved at compile time and
> has no `self`. It is not a global: it belongs to the type, so several types can each have
> a `DEPTH_FORMAT` without colliding.

### 8.8 The texture, sized to the surface

The constructor takes the device, the current surface configuration and a label. First
the extent:

```rust
pub fn create_depth_texture(
    device: &wgpu::Device,
    config: &wgpu::SurfaceConfiguration,
    label: &str,
) -> Self {
    let size = wgpu::Extent3d {
        width: config.width.max(1),
        height: config.height.max(1),
        depth_or_array_layers: 1,
    };
```

- `device: &wgpu::Device` — creating a texture only needs the device; uploading pixels
  would need the queue, but a depth texture starts empty.
- `config: &wgpu::SurfaceConfiguration` — borrowed, not copied: the function only reads
  `width` and `height`. `&T` is the C++ `const T&`.
- `label: &str` — a borrowed string for debug tooling. `&str` is roughly
  `std::string_view`.
- `-> Self` — returns a `Texture`; inside `impl Texture`, `Self` means `Texture`.
- `config.width.max(1)` — `u32::max` is an ordinary method (`std::max(a, b)` in C++).
  A minimized window can report a width of `0`, and a zero-sized texture is invalid, so
  the size is clamped to at least one pixel.
- `depth_or_array_layers: 1` — one layer: a plain 2D texture, not a texture array.
- `width`/`height` must match the surface texture, because the depth attachment is paired
  with the color attachment in the same render pass.

Next the descriptor and the allocation:

```rust
    let desc = wgpu::TextureDescriptor {
        label: Some(label),
        size,
        mip_level_count: 1,
        sample_count: 1,
        dimension: wgpu::TextureDimension::D2,
        format: Self::DEPTH_FORMAT,
        usage: wgpu::TextureUsages::RENDER_ATTACHMENT
            | wgpu::TextureUsages::TEXTURE_BINDING,
        view_formats: &[Self::DEPTH_FORMAT],
        texture_binding_view_dimension: None,
    };
    let texture = device.create_texture(&desc);
```

- `label: Some(label)` — labels are `Option<&str>`; `None` is allowed, but a label shows up
  in validation messages and GPU captures, and this one is cheap.
- `size` — field-init shorthand for `size: size`, the `Extent3d` built above.
- `mip_level_count: 1` — depth does not need mipmaps here. One level is enough for testing.
- `sample_count: 1` — must match the pipeline's `multisample.count` (chapter 3 set it to
  `1`; MSAA comes later).
- `dimension: D2` — a 2D texture.
- `format: Self::DEPTH_FORMAT` — the same constant the pipeline will use.
- `usage: RENDER_ATTACHMENT | TEXTURE_BINDING` — `TextureUsages` is a bitflags type, so
  `|` combines flags (the `|` operator is overloaded for it, not bit arithmetic in your
  code). `RENDER_ATTACHMENT` is required to attach it to a pass; `TEXTURE_BINDING` is only
  needed if a shader samples it later.
- `view_formats: &[Self::DEPTH_FORMAT]` — formats that views of this texture are allowed
  to use. Repeating the texture's own format is allowed and is what upstream does; more
  interesting values appear when you reinterpret formats, which is not happening here.
- `texture_binding_view_dimension: None` — use the default view dimension for bindings.
- `device.create_texture(&desc)` — allocates GPU memory. This is the actual resource
  creation; everything above was a plain struct.

Then the view and sampler that the `Texture` struct expects (the sampler is abridged: the
address modes and filters are the same ones chapter 5 used for image textures):

```rust
    let view = texture.create_view(&wgpu::TextureViewDescriptor::default());
    let sampler = device.create_sampler(&wgpu::SamplerDescriptor {
        // address modes and filters ...
        compare: Some(wgpu::CompareFunction::LessEqual),
        lod_min_clamp: 0.0,
        lod_max_clamp: 100.0,
        ..Default::default()
    });

    Self { texture, view, sampler }
```

- `create_view` — a view is what attachments and bind groups actually reference; you
  almost never pass the `Texture` itself. The default descriptor means "all mips, all
  layers, same format".
- `create_sampler` — depth *testing* does not need a sampler. It exists because `Texture`
  holds one and because sampling the depth texture later needs it.
- `compare: Some(CompareFunction::LessEqual)` — creates a **comparison sampler**, the kind
  `textureSampleCompare` requires for shadow-map-style lookups. It is not bound to
  anything yet, so it has no effect on this chapter's output.
- `lod_min_clamp` / `lod_max_clamp` — the mip range the sampler may read. `0.0..100.0` is
  effectively "no clamping".
- `..Default::default()` — struct update syntax: take every field not listed from
  `SamplerDescriptor::default()`. It is how Rust spells "default arguments" for a struct
  (C++ designated initializers do not fill the rest automatically).
- `Self { texture, view, sampler }` — builds the `Texture`; the field names and the local
  variables match, so the shorthand applies.

### 8.9 Keep the texture alive in `State`

```rust
pub struct State {
    // ...
    depth_texture: texture::Texture,
    window: Arc<Window>,
}
```

- `depth_texture: texture::Texture` — owns the GPU texture, its view and its sampler.
  Because it lives in `State`, it lives exactly as long as the application.
- It must outlive every render pass that references `&self.depth_texture.view`. Storing it
  in a local in `render` would drop it at the end of the function, and the borrow checker
  would reject the pass that still points at it.
- The field is private: only this module touches it. Visibility is per field in Rust.

### 8.10 Create it once, before the pipeline

In `State::new`, after the surface configuration exists and next to the other textures:

```rust
let depth_texture =
    texture::Texture::create_depth_texture(&device, &config, "depth_texture");
```

- `&device`, `&config` — borrows; both outlive the call.
- `"depth_texture"` — the debug label.
- The order relative to the pipeline is flexible, but both must happen after `config`,
  since the texture is sized from it.
- The result is moved into `State` at the end of `new`, alongside `diffuse_texture`.

### 8.11 Tell the pipeline to test depth

`RenderPipelineDescriptor` gains a `depth_stencil`. It has been `None` up to now:

```rust
depth_stencil: Some(wgpu::DepthStencilState {
    format: texture::Texture::DEPTH_FORMAT,
    depth_write_enabled: Some(true),
    depth_compare: Some(wgpu::CompareFunction::Less),
    stencil: wgpu::StencilState::default(),
    bias: wgpu::DepthBiasState::default(),
}),
```

- `Some(...)` — the field is `Option<DepthStencilState>`; `Some` means "this pipeline uses
  depth".
- `format` — must equal the depth attachment's format. Using the shared constant makes
  that automatic.
- `depth_write_enabled: Some(true)` — passing fragments store their depth. Turn this off
  and the buffer keeps the first value written, which breaks later occluders. (It is an
  `Option` so that the state can also be "not specified", not because `false` is special.)
- `depth_compare: Some(CompareFunction::Less)` — a fragment passes if it is nearer than
  what is stored. `Some(...)` needed for the same reason: the field is optional.
- `stencil: StencilState::default()` — stencil testing disabled: no operations, all masks
  wide open.
- `bias: DepthBiasState::default()` — zero bias. Depth bias exists to stop shadow acne
  when rendering shadow maps; you do not need it yet.

> **Rust for C++ — `Option` fields.** `Option<bool>` and `Option<CompareFunction>` are
> `std::optional` members. wgpu uses them where the API has a meaningful "unspecified"
> state. In practice you write `Some(value)` whenever you set the field.

> **Rust for C++ — bitflags.** `TextureUsages` is a newtype over a bit mask with `|`, `&`
> and `contains` defined. It behaves like a scoped enum with flag operators; you never do
> the shifting yourself.

### 8.12 Recreate it when the window resizes

The depth texture is sized to the surface, so `resize` must rebuild it:

```rust
self.config.width = width;
self.config.height = height;
self.surface.configure(&self.device, &self.config);
self.camera.aspect = self.config.width as f32 / self.config.height as f32;
self.depth_texture =
    texture::Texture::create_depth_texture(&self.device, &self.config, "depth_texture");
```

- The `config` assignments come first: the depth texture is built from `config.width` and
  `config.height`, so recreating it earlier would produce a texture of the old size.
- `self.surface.configure` reconfigures the swap chain to the new size. Color and depth
  attachments must match, so the two go together.
- The camera aspect update is unrelated to depth but lives in the same block from chapter 6.
- Assigning to `self.depth_texture` drops the old `Texture`. Its `wgpu::Texture` handle is
  released once the GPU is done with it; there is no manual delete.
- The whole block is inside `if width > 0 && height > 0`, so a minimized window does not
  try to create zero-sized resources.

> **Rust for C++ — reassignment drops.** Overwriting a field drops the previous value,
> like `operator=` on a `std::unique_ptr` member. You do not call a destructor or free the
> old texture yourself.

### 8.13 Attach it to the render pass

The last change is in `render`, where the pass is created:

```rust
let mut render_pass = encoder.begin_render_pass(&wgpu::RenderPassDescriptor {
    label: Some("Render Pass"),
    color_attachments: &[Some(/* ... */)],
    depth_stencil_attachment: Some(wgpu::RenderPassDepthStencilAttachment {
        view: &self.depth_texture.view,
        depth_ops: Some(wgpu::Operations {
            load: wgpu::LoadOp::Clear(1.0),
            store: wgpu::StoreOp::Store,
        }),
        stencil_ops: None,
    }),
    // ...
});
```

- `view: &self.depth_texture.view` — attachments reference views, and the borrow must live
  until the pass ends. `self.depth_texture` is borrowed for the duration of the pass, which
  is why the texture is a field rather than a local.
- `depth_ops: Some(Operations { ... })` — both load and store are required once you attach
  a depth texture.
- `load: LoadOp::Clear(1.0)` — start every frame with all depths at the far plane.
  `Load` would keep the previous frame's values, which is what you want only when
  continuing a previous pass in the same frame.
- `store: StoreOp::Store` — keep the results after the pass. `Discard` is valid and
  slightly cheaper if nothing will read the texture.
- `stencil_ops: None` — no stencil attachment content, matching the disabled stencil state
  in the pipeline.
- The attachment must have the same dimensions and sample count as the color attachment,
  or the pass fails validation.

Nothing else changes. The draw calls, bind groups, vertex and instance buffers, and
`shader.wgsl` are exactly as they were in chapter 7.

### 8.14 Why the shader does not change

Depth testing reads `@builtin(position)` — the clip-space position the vertex shader
already writes — and interpolates its z across the triangle in the rasterizer. The
fragment shader's output is color only; the depth value written is not something you
compute in WGSL.

The only way shader code would change is if you wanted to override the interpolated depth,
using `@builtin(frag_depth)` as a fragment output. That is for special effects, not for
ordinary occlusion.

## Putting it together

The frame now has two attachments that must agree, and the pipeline now declares one of
them:

```
 State
 ├── config ──────────────┬──▶ surface.configure()  → color attachment (size A)
 ├── depth_texture ───────┴──▶ depth attachment     (size A, Depth32Float)
 │
 └── render_pipeline
        depth_stencil.format == Depth32Float   ← must match the attachment
        depth_compare: Less, write: true
```

Per frame:

```
RedrawRequested
  └─ update()                       camera matrices
  └─ render()
       ├─ surface.get_current_texture()        color image
       ├─ begin_render_pass
       │     color:  Clear(0.1, 0.2, 0.3)      every frame
       │     depth:  Clear(1.0)                every frame
       ├─ draw_indexed(0..num_indices, 0, 0..instances)
       │     per fragment: compare depth → write color + depth, or discard
       ├─ end pass
       └─ queue.submit + present
```

The depth buffer does not change *which* fragments are generated, only which ones survive
to write color. Draw order still matters for blending and for equal-depth ties; for opaque
geometry it no longer changes the visible result.

## Run it

In the upstream checkout:

```sh
cd code/beginner/tutorial8-depth
cargo run
```

The crate is not copied into this repository; the link at the top of the page points at it.

You should see the same 10×10 field of textured quads as chapter 7, but now the ones
behind are hidden by the ones in front, at every camera angle. Move with `WASD`/arrows,
`Space`/`Shift` for up and down, and orbit around the field: the overlap stays correct.

To convince yourself the depth buffer is doing the work, temporarily change
`depth_compare` to `CompareFunction::Always`. The old draw-order artifacts come back
immediately. Change it back.

Common failures:

| Symptom | Cause |
|---|---|
| Validation error: attachment size mismatch | Depth texture not recreated in `resize`, or recreated before `config` was updated |
| Validation error: format mismatch | Pipeline `format` and texture format differ |
| Errors only after resizing | `resize` updated `config` but not `depth_texture` |
| Nothing renders / black screen | `load` set to `Load` with a texture that was never cleared, or depth cleared to `0.0` with `Less` |
| Depth works, but edges flicker far away | `znear`/`zfar` ratio too extreme for 32-bit depth |

## Web notes

- The depth code is identical on the web; `create_depth_texture`, the pipeline state and
  the attachment are not behind `cfg` in upstream.
- The differences are the ones from earlier chapters: the `wasm32` path selects the GL
  backend, uses `Limits::downlevel_webgl2_defaults()` and disables some features. Depth
  testing itself is core WebGL2.
- If you later sample the depth texture on the web, remember that depth formats are not
  filterable: bind it as a depth texture and use the comparison sampler (as created here)
  with `textureSampleCompare`, not a plain `texture_2d<f32>` with a filtering sampler.
- The wasm build also routes `State::new` through the event-loop proxy; `resize` and
  `render` are unchanged.

## Exercises

1. **Render the depth buffer.** Since the texture already has `TEXTURE_BINDING`, create a
   bind group for it and draw a full-screen triangle that samples it, so the screen shows
   depth as grayscale. Upstream's `texture.rs` also contains
   `create_depth_texture_non_comparison_sampler` for this case; a comparison sampler
   cannot be used with a plain `texture_2d<f32>` binding.
2. **Reverse the test.** Clear depth to `0.0` and set `depth_compare` to `Greater`. Does
   the scene still render correctly? Which surfaces fight for the same pixels?
3. **Drop the store.** Change `StoreOp::Store` to `StoreOp::Discard` and run. Nothing
   visible should change. Explain when it would.
4. **Break the write.** Set `depth_write_enabled` to `Some(false)`. Predict the result
   before running: which object wins each pixel now?

## What's next

Chapter 9 loads a real model instead of five textured triangles. A loaded mesh has
thousands of triangles that overlap each other in screen space, so the depth buffer stops
being a nice-to-have and becomes mandatory: without it, the model's own back faces and
front faces would paint over each other in index order.

[← Previous: Instancing](07-instancing.md) · [Next: Model Loading →](09-models.md)
