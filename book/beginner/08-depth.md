# The Depth Buffer

**Code:** [upstream crate](https://github.com/sotrh/learn-wgpu/tree/master/code/beginner/tutorial8-depth) · **Upstream chapter:** [The Depth Buffer](https://sotrh.github.io/learn-wgpu/beginner/tutorial8-depth/)

## What this chapter adds

The 10×10 grid from chapter 7 renders its trees in the wrong order: trees at the back cover
trees in front. You add a depth texture the same size as the surface, attach it to the
render pass, and turn on depth testing in the pipeline. No shader changes.

## Before you start

- `State` owns the surface, device, queue, `config`, pipeline, buffers and bind groups.
- `render()` builds one color attachment: the surface view, cleared to a fixed color.
- `resize()` updates `config` and calls `surface.configure`.
- The pipeline descriptor has `depth_stencil: None`.

## 8. Theory

### 8.1 Draw order is not depth

There is no depth ordering yet. Each fragment either writes its color over whatever is in
the attachment or is discarded by blending; with `BlendComponent::REPLACE`, later draws
always win. A tree drawn last covers a tree drawn first regardless of position.

Sorting draws back to front works for objects but not for pixels: a large object behind a
small one can still be drawn after it, and a mesh can overlap itself. Ordering has to happen
per pixel, at the moment a fragment is written.

### 8.2 One depth per pixel

A depth buffer is a second attachment, one value per pixel, storing the depth of the
closest fragment written so far. Each new fragment compares its depth against the stored
one and is either written (and replaces the stored depth) or discarded.

```text
depth buffer            color buffer
 0.94  ─  far tree        blue   ← kept: nothing closer yet
 0.31  ─  near tree       green  ← kept: 0.31 < 0.94
 0.72  ─  middle tree     blue   ← rejected: 0.72 > 0.31
```

Fragment positions come from the vertex shader's clip-space `z`, so this needs no per-object
data and no CPU involvement.

![Color and depth attachments, and the per-fragment depth test.](../assets/diagrams/ch8-depth.svg){ .diagram }

<span class="figure-caption">Two attachments, one value per pixel; the nearer fragment wins and the farther one is discarded.</span>

### 8.3 The depth test and the compare function

`depth_compare` decides when a new fragment replaces the stored one. `Less` means "replace
only if the new depth is smaller", which is what you want when smaller means nearer.

| Compare function | Writes when new depth is… |
|---|---|
| `Less` | smaller than stored (nearer) |
| `LessEqual` | smaller or equal |
| `Greater` | larger than stored |
| `Always` | unconditionally (depth test off) |

A tie (`new == stored`) passes only with `LessEqual`; with `Less` the first fragment wins,
which is fine for opaque geometry. `Never` and `Always` are useful for debugging: `Always`
disables the test while keeping the code path.

`depth_write_enabled` controls whether the winning fragment writes its depth back. Turning
it off keeps the buffer read-only, which is useful when depth is pre-filled.

The test is fixed-function, but drivers can run it before the fragment shader when the
shader cannot discard or write depth, skipping hidden fragments entirely. That is an
optimization you get for free; nothing here configures it.

### 8.4 NDC depth is 0..1 here

wgpu follows WebGPU's clip space: after the perspective divide, `z` is in `0..1`, where 0 is
the near plane. OpenGL uses `-1..1`, which is why the camera matrix includes the
`OPENGL_TO_WGPU_MATRIX` remap from chapter 6. Clearing the depth buffer to `1.0` sets every
pixel to "infinitely far", so the first fragment at any depth passes.

### 8.5 Where the depth texture lives

The depth buffer is a texture with `RENDER_ATTACHMENT` usage, sized to the surface, and
attached next to the color attachment in the render pass. It is not sampled during the draw;
it is written by the rasterizer through the fixed-function depth test. You clear it every
frame, because last frame's depths describe last frame's geometry. Unlike the color
attachment, it is never presented.

The format is `Depth32Float`: one 32-bit float per pixel, supported on every backend. The
texture is a `Texture` in the existing helper, so it comes with a view and a sampler.

Float depth has a precision limit. With a near plane of `0.1` and a far plane of `100.0`,
most of the representable values sit close to the camera, and two coplanar surfaces at a
distance can compare equal and flicker (z-fighting). Pushing the near plane out to `0.5`
and the far plane in to `50.0` buys back precision without changing any code in this
chapter.

## The code, in order

All changes are in `texture.rs`, `State`, and the render pass. The shader is untouched.

### 8.6 The depth texture constructor

```rust
impl Texture {
    pub const DEPTH_FORMAT: wgpu::TextureFormat = wgpu::TextureFormat::Depth32Float;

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

- `pub const DEPTH_FORMAT` — an associated constant; the pipeline reads it too, so the
  texture and the pipeline cannot disagree. Equivalent to `static constexpr` in a class.
- The signature mirrors `from_bytes`, but takes `config` instead of image data.
- `size` — `Extent3d` is width/height/depth-or-layers; a 2D depth texture has one layer.
- `config.width.max(1)` — `max` is an ordinary method on `u32`; zero-sized textures are
  invalid, and a minimized window can report width 0.

### 8.7 Format, usage, and the view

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

- `format` — `Depth32Float`, from the constant above.
- `usage` — `RENDER_ATTACHMENT` is required to attach it to a pass; `TEXTURE_BINDING` is
  only needed if you later sample it. Both are cheap to request.
- `view_formats` — formats a view of this texture may use; the depth format is repeated so
  a view can be created with it.
- `texture_binding_view_dimension: None` — fall back to the texture's own 2D dimension.
- `mip_level_count: 1` and `sample_count: 1` — no mipmaps, no MSAA.

### 8.8 The sampler and the returned struct

```rust
        let view = texture.create_view(&wgpu::TextureViewDescriptor::default());
        let sampler = device.create_sampler(&wgpu::SamplerDescriptor {
            address_mode_u: wgpu::AddressMode::ClampToEdge,
            address_mode_v: wgpu::AddressMode::ClampToEdge,
            address_mode_w: wgpu::AddressMode::ClampToEdge,
            mag_filter: wgpu::FilterMode::Linear,
            min_filter: wgpu::FilterMode::Linear,
            mipmap_filter: wgpu::MipmapFilterMode::Nearest,
            compare: Some(wgpu::CompareFunction::LessEqual),
            lod_min_clamp: 0.0,
            lod_max_clamp: 100.0,
            ..Default::default()
        });
```

- `view` — the attachment handle; a default view covers all mips and layers.
- `compare: Some(...)` — makes this a *comparison* sampler, used by
  `textureSampleCompare` when you read depth in a shader. Not needed for the depth test
  itself.
- `..Default::default()` — struct update syntax: fill every field not named above from
  `SamplerDescriptor::default()`. Rust has no designated initializers; this is the idiom.

> **Rust for C++ — struct update syntax.** `SamplerDescriptor { a, ..Default::default() }`
> is aggregate initialization where the remaining fields come from another value. It moves
> the base value, then overrides the listed fields.

### 8.9 Creating it with the rest of `State`

```rust
        let depth_texture =
            texture::Texture::create_depth_texture(&device, &config, "depth_texture");
```

- Must come after `config` exists; the texture copies its width and height.
- Passed `&device` and `&config`, exactly like the diffuse texture's constructor.

### 8.10 Enabling the test in the pipeline

```rust
            depth_stencil: Some(wgpu::DepthStencilState {
                format: texture::Texture::DEPTH_FORMAT,
                depth_write_enabled: Some(true),
                depth_compare: Some(wgpu::CompareFunction::Less),
                stencil: wgpu::StencilState::default(),
                bias: wgpu::DepthBiasState::default(),
            }),
```

- `format` — the same constant the texture used; a mismatch between attachment and pipeline
  is a validation error.
- `depth_write_enabled: Some(true)` — winners write their depth. In wgpu 31 this field is
  `Option<bool>`, and a depth format makes `Some` mandatory.
- `depth_compare: Some(CompareFunction::Less)` — nearer fragments replace farther ones.
- `stencil` — depth and stencil share a texture format; this one has no stencil aspect, so
  the state is unused.
- `bias` — depth-value offset for shadow-style artifacts; zero here.

> **Rust for C++ — `Option` fields.** In wgpu 31 these two fields are `Option<T>` because
> the same struct describes stencil-only pipelines. With a depth format, validation
> requires both to be `Some`; `None` is not a defaulting mechanism here.

### 8.11 Storing it on `State`

```rust
    depth_texture: texture::Texture,
```

- One field, added next to `diffuse_texture` and initialized in `State::new` with
  `depth_texture` in the struct literal.
- It owns the texture, view and sampler, so the render pass can borrow `view` and the
  texture stays alive.

### 8.12 Resizing it with the surface

```rust
            self.config.width = width;
            self.config.height = height;
            self.surface.configure(&self.device, &self.config);
            self.camera.aspect = self.config.width as f32 / self.config.height as f32;
            self.depth_texture =
                texture::Texture::create_depth_texture(&self.device, &self.config, "depth_texture");
```

- Update `config` first: the depth texture is built from its width and height.
- `surface.configure` is unchanged; the depth texture is independent of the swap chain.
- Recreating the texture drops the old one when the assignment completes; no `delete`.
- Order matters: `config` must be updated before the texture is created; the texture
  copies `config.width` and `config.height`.

### 8.13 Attaching it to the render pass

```rust
                depth_stencil_attachment: Some(wgpu::RenderPassDepthStencilAttachment {
                    view: &self.depth_texture.view,
                    depth_ops: Some(wgpu::Operations {
                        load: wgpu::LoadOp::Clear(1.0),
                        store: wgpu::StoreOp::Store,
                    }),
                    stencil_ops: None,
                }),
```

- Added beside `color_attachments` in the existing `RenderPassDescriptor`.
- `Clear(1.0)` — every pixel starts at the far plane, so any fragment passes `Less`.
- `store: StoreOp::Store` — keep the depth values after the pass; `Discard` is the cheaper
  choice if nothing reads them.
- `stencil_ops: None` — no stencil aspect.
- The draw calls below it are unchanged: same pipeline, same bind groups, same
  `draw_indexed`.

### 8.14 Why the shader does not change

The vertex shader already returns `@builtin(position)`, and that `vec4` carries clip-space
`z`. The rasterizer divides by `w`, interpolates the depth across each triangle, and
performs the test against the depth attachment before the fragment shader runs. The
fragment shader returns only a color, so it never sees the depth value unless you bind the
texture and sample it yourself.

That is why this chapter is entirely descriptor work: the depth pipeline stage is a fixed
function, and the shader's existing output already feeds it.

## Putting it together

```
State::new
  ├─ create depth texture   (config size, Depth32Float, RENDER_ATTACHMENT)
  └─ pipeline               depth_stencil: Less + write

per frame
  ├─ acquire surface image
  ├─ pass: color attachment  + depth attachment (clear depth to 1.0)
  │    ├─ set pipeline / bind groups / buffers
  │    └─ draw_indexed   → fragments depth-tested per pixel
  ├─ submit
  └─ present
```

The vertex shader still returns `camera.view_proj * model * position`; the rasterizer now
has a per-pixel depth to compare against.

## Run it

The grid renders correctly: nearby trees hide the ones behind them, from any camera angle.
Fly through the grid with WASD; occlusion holds as the camera moves, which a draw-order
sort would not survive.

| Symptom | Cause |
|---|---|
| Validation error on the depth attachment | Pipeline `format` differs from the texture's, or the texture was sized before `config` was updated. |
| Whole scene disappears | `Clear(0.0)` with `Less` rejects everything; clear to `1.0`. |
| Depth order inverted | `Greater` instead of `Less`, or the z remap matrix is missing. |
| Flicker on resize | Depth texture not recreated in `resize`. |

## Web notes

- `Depth32Float` is supported on the WebGL2 backend; no separate code path is needed.
- The wasm build still uses `Backends::GL` and `Limits::downlevel_webgl2_defaults`; neither
  affects depth.
- The only `#[cfg]` blocks in this chapter's source are the web event-loop and instance
  setup from earlier chapters.

## Exercises

1. **Look at the depth buffer.** Bind the depth texture to a new bind group with a
   non-comparison sampler and output `textureSample(...)` from the fragment shader. Near
   geometry should be dark, far geometry light.
2. **Compare functions.** Switch to `LessEqual` and then `Always`. `Always` restores the
   chapter 7 artifact, which confirms the test is what fixed it.
3. **Reverse the clear.** Clear depth to `0.0` and use `Greater`. The image should look the
   same, with the depth values inverted.
4. **Store vs discard.** Change `StoreOp::Store` to `Discard`. The image is identical; only
   later passes that sample depth would notice.

## What's next

Model Loading replaces the hard-coded pentagon with a mesh loaded from an OBJ file and a
texture loaded from disk, keeping the same pipeline and depth setup.

---

[← Previous: Instancing](07-instancing.md) · [Next: Model Loading →](09-models.md)
