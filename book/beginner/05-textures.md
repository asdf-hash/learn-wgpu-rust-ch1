# Textures and Bind Groups

**Code:** [upstream crate](https://github.com/sotrh/learn-wgpu/tree/master/code/beginner/tutorial5-textures) · **Upstream chapter:** [Textures and bind groups](https://sotrh.github.io/learn-wgpu/beginner/tutorial5-textures/)

## What this chapter adds

The pentagon from chapter 4 gets an image. New objects connect CPU pixels to shader
sampling: `Texture`, `TextureView`, `Sampler`, `BindGroupLayout`,
`BindGroup`. `Vertex` changes from `position + color` to `position + tex_coords`, and the
fragment shader samples instead of returning a color.

## Before you start

- Chapter 2's `State::new`: `device`, `queue`, configured surface.
- Chapter 3's pipeline and its `vs_main`/`fs_main` entry points.
- Chapter 4's vertex buffer, index buffer and `Vertex::desc()`.
- A `RenderPass` binds resources by index before drawing.

## Theory

### 5.1 A texture is not an image file

An image file is encoded bytes on disk. A **texture** is texels in GPU memory, in a layout
the GPU can filter and cache.

```
happy-tree.png ──decode (image crate)──▶ Vec<u8> of RGBA ──upload──▶ Texture
   compressed                              plain pixels              GPU memory
```

`wgpu` does not decode images. You hand it bytes plus a description of their layout, and
it copies them into a texture. The `image` crate is the decoder, and it is outside the GPU
API.

### 5.2 A texture has a format, and the format is a promise

Every texture declares a `TextureFormat`. `Rgba8UnormSrgb`: RGBA channels, 8 bits each,
`Unorm` = integer read as a float in `[0, 1]`, `Srgb` = converted to linear when sampled.

The `Srgb` suffix matters: chapter 2's surface format is sRGB, so the GPU converts linear
shader output on write. Upload sRGB pixels into a non-sRGB format and the texture comes out
too dark.

Usage flags are a promise about how the texture may be used:

| Flag | Allows |
|---|---|
| `TEXTURE_BINDING` | sampling it through a view |
| `COPY_DST` | `queue.write_texture` |
| `COPY_SRC` | reading it back |
| `RENDER_ATTACHMENT` | rendering into it |

Without `TEXTURE_BINDING` it cannot be sampled; wgpu reports a validation error, not a
silent failure.

A 2D texture is still described in 3D: `Extent3d { width, height, depth_or_array_layers }`,
with `depth_or_array_layers: 1`. This chapter uses one mip level and one sample.

### 5.3 Sampling is a separate operation from the texture

A shader never reads a texel by integer index. It samples at a normalized `(u, v)` and
gets a filtered color. Three things control the result, and all of them live on the
`Sampler`:

- **Wrap mode** (`address_mode_u/v/w`): outside `[0, 1]`, `ClampToEdge` repeats the
  border pixel, `Repeat` tiles the image, `MirrorRepeat` tiles it flipped.
- **`min_filter`**: one screen pixel covers several texels.
- **`mag_filter`**: one texel covers several screen pixels.

`Linear` blends neighboring texels; `Nearest` takes the closest and looks blocky, which is
what pixel art wants. `mipmap_filter` does the same across mip levels, even with one level
here.

The sampler is separate, so one texture can be sampled clamped and linear in one draw,
repeating and nearest in the next.

### 5.4 Views are the shader's window into a texture

A `TextureView` is what a shader binds. The default view covers the whole texture: all mip
levels, all layers, same format. It exists so a binding names an exact subresource, and so
a view can reinterpret a subresource without copying it.

`TextureViewDescriptor::default()` is all this chapter needs. Bind groups take views, never
textures.

### 5.5 Bind groups: signature, instance, and layout

Three objects, easy to confuse:

```
BindGroupLayout   the signature: "at binding 0, a filterable 2D texture;
                                  at binding 1, a filtering sampler"
      │
      ├─ BindGroup   the instance: "binding 0 is THIS view, binding 1 is THIS sampler"
      │
      └─ PipelineLayout   the list of group layouts the pipeline uses,
                          indexed by @group number
```

```wgsl
@group(0) @binding(0) var t_diffuse: texture_2d<f32>;
@group(0) @binding(1) var s_diffuse: sampler;
```

`@group(0)` selects an entry in the pipeline layout; `@binding(0)` selects a slot in that
group. At draw time `set_bind_group(0, &group, &[])` supplies the resources. A group that
does not match the pipeline's layout is a validation error before anything is drawn.

Layout and group are separate for reuse: swap the group without rebuilding the pipeline,
so one pipeline can draw a thousand materials.

![How a bind group layout, a bind group, and a pipeline layout relate, and how WGSL indexes the slots.](../assets/diagrams/ch5-bindgroup.svg){ .diagram }

<span class="figure-caption">The layout declares the slots, the group fills them, and the pipeline layout says which groups the shaders may read.</span>

### 5.6 Texture coordinates and the y-axis

Texture coordinates are normalized: `(0, 0)` top-left, `(1, 1)` bottom-right, with `v`
growing downward to match image files. Clip space has `y` growing upward, so mapping
positions to `[0, 1]` naively flips the image.

Fix it with `1 - v`, in the vertex data or the shader. Upstream flips the vertex data, so
the shader stays one `textureSample` call.

## The code, in order

Everything below is a delta on chapter 4; window, device and surface setup are unchanged.

### 5.7 Dependencies

```toml
[dependencies]
anyhow = "1.0"
bytemuck = { version = "1.24", features = ["derive"] }
# ... winit, env_logger, log, pollster, wgpu as before

[dependencies.image]
version = "0.24"
default-features = false
features = ["png", "jpeg"]
```

- **`image`** decodes PNG and JPEG. `default-features = false` drops unused formats and the
  JPEG decoder's `rayon` threads, which do not exist in WebAssembly.
- **`features = ["png", "jpeg"]** re-enables just those two decoders.
- **`bytemuck`** turns `&[Vertex]` into `&[u8]` for the vertex buffer.

### 5.8 Decoding the image

```rust
// State::new(), after the surface config
let diffuse_bytes = include_bytes!("happy-tree.png");
let diffuse_image = image::load_from_memory(diffuse_bytes).unwrap();
let diffuse_rgba = diffuse_image.to_rgba8();

use image::GenericImageView;
let dimensions = diffuse_image.dimensions();
```

- **`include_bytes!`** embeds the file at compile time as `&'static [u8; N]`: no runtime
  path, and the asset ships with the binary.
- **`image::load_from_memory`** sniffs the format and decodes a `DynamicImage`. `unwrap()`
  is an assertion that the embedded asset is valid.
- **`to_rgba8()`** allocates an `RgbaImage` with alpha added. `to_` matters: a JPEG has no
  alpha for `as_rgba8()` to reinterpret.
- **`use image::GenericImageView;`** brings `dimensions()` into scope; it is a trait method.

`dimensions` is a `(u32, u32)` tuple: `.0` is width, `.1` height.

> **Rust for C++ — trait methods need the trait in scope.** `dimensions()` comes from
> `GenericImageView`; without the import: "no method named `dimensions` found".

### 5.9 Creating the texture

```rust
let texture_size = wgpu::Extent3d {
    width: dimensions.0,
    height: dimensions.1,
    depth_or_array_layers: 1,
};
let diffuse_texture = device.create_texture(&wgpu::TextureDescriptor {
    label: Some("diffuse_texture"),
    size: texture_size,
    mip_level_count: 1,
    sample_count: 1,
    dimension: wgpu::TextureDimension::D2,
    format: wgpu::TextureFormat::Rgba8UnormSrgb,
    usage: wgpu::TextureUsages::TEXTURE_BINDING | wgpu::TextureUsages::COPY_DST,
    view_formats: &[],
    texture_binding_view_dimension: None,
});
```

- **`size`** is in texels; `depth_or_array_layers: 1` makes this a plain 2D texture.
- **`mip_level_count: 1`** — no mip chain, so minification aliases.
- **`sample_count: 1`** — must match the pipeline's multisample count or the layout's
  `multisampled` flag.
- **`format`** must fit the shader's `Float { filterable: true }` and the uploaded bytes.
- **`usage`** — sample it and write into it. `RENDER_ATTACHMENT` is absent on purpose.
- **`view_formats: &[]`** — no reinterpretation through views.
- **`texture_binding_view_dimension: None`** — a wgpu 31 field restricting view dimensions;
  `None` leaves it open.

### 5.10 Uploading the pixels

```rust
queue.write_texture(
    wgpu::TexelCopyTextureInfo {
        texture: &diffuse_texture,
        mip_level: 0,
        origin: wgpu::Origin3d::ZERO,
        aspect: wgpu::TextureAspect::All,
    },
    &diffuse_rgba,
    wgpu::TexelCopyBufferLayout {
        offset: 0,
        bytes_per_row: Some(4 * dimensions.0),
        rows_per_image: Some(dimensions.1),
    },
    texture_size,
);
```

- **`TexelCopyTextureInfo`** — destination texture, mip level `0`, `Origin3d::ZERO`, aspect
  `All` for a color texture.
- **`&diffuse_rgba`** — `RgbaImage` derefs to `[u8]`, so no `.as_raw()` is needed.
- **`bytes_per_row`** — 4 bytes per pixel times the width; `rows_per_image` is the height.
- **`texture_size`** — must describe the same region; wgpu checks the source size and the
  destination bounds.

`write_texture` stages the upload. The manual route (`COPY_SRC` plus
`copy_buffer_to_texture`) needs `bytes_per_row` padded to 256.

> **Rust for C++ — `Option` fields.** `bytes_per_row: Option<u32>`: `Some(x)` supplies the
> stride, `None` lets wgpu infer it. `..Default::default()` fills the fields you did not
> name, like designated initializers.

### 5.11 The view and the sampler

```rust
let diffuse_texture_view =
    diffuse_texture.create_view(&wgpu::TextureViewDescriptor::default());

let diffuse_sampler = device.create_sampler(&wgpu::SamplerDescriptor {
    address_mode_u: wgpu::AddressMode::ClampToEdge,
    address_mode_v: wgpu::AddressMode::ClampToEdge,
    address_mode_w: wgpu::AddressMode::ClampToEdge,
    mag_filter: wgpu::FilterMode::Linear,
    min_filter: wgpu::FilterMode::Nearest,
    mipmap_filter: wgpu::MipmapFilterMode::Nearest,
    ..Default::default()
});
```

- **`create_view(&TextureViewDescriptor::default())`** — the full-texture view from 5.4.
  The texture itself is never bound.
- **`address_mode_*`** — per axis; `ClampToEdge` suits a sprite that covers its geometry.
- **`mag_filter: Linear`** smooths the texture up close; **`min_filter: Nearest`** keeps it
  sharp far away. They are independent on purpose.
- **`..Default::default()`** — LOD clamps, anisotropy and comparison defaulted.
- The sampler is a separate object, so different draws can sample the same texture
  differently.

### 5.12 The bind group layout

```rust
let texture_bind_group_layout =
    device.create_bind_group_layout(&wgpu::BindGroupLayoutDescriptor {
        label: Some("texture_bind_group_layout"),
        entries: &[
            wgpu::BindGroupLayoutEntry {
                binding: 0,
                visibility: wgpu::ShaderStages::FRAGMENT,
                ty: wgpu::BindingType::Texture {
                    multisampled: false,
                    view_dimension: wgpu::TextureViewDimension::D2,
                    sample_type: wgpu::TextureSampleType::Float { filterable: true },
                },
                count: None,
            },
            wgpu::BindGroupLayoutEntry {
                binding: 1,
                visibility: wgpu::ShaderStages::FRAGMENT,
                ty: wgpu::BindingType::Sampler(wgpu::SamplerBindingType::Filtering),
                count: None,
            },
        ],
    });
```

- **`binding: 0/1`** must match `@binding(0/1)` in the shader; checked at pipeline creation.
- **`visibility: FRAGMENT`** — sampling in the vertex shader needs `VERTEX` (or both).
- **`BindingType::Texture`** — sampled, not multisampled, 2D, filterable floats.
- **`sample_type: Float { filterable: true }`** must agree with the sampler: `Filtering`
  cannot pair with non-filterable.
- **`BindingType::Sampler(Filtering)`** — a sampler that can do `Linear`.
- **`count: None`** — a single binding, not an array.

### 5.13 The bind group

```rust
let diffuse_bind_group = device.create_bind_group(&wgpu::BindGroupDescriptor {
    label: Some("diffuse_bind_group"),
    layout: &texture_bind_group_layout,
    entries: &[
        wgpu::BindGroupEntry {
            binding: 0,
            resource: wgpu::BindingResource::TextureView(&diffuse_texture_view),
        },
        wgpu::BindGroupEntry {
            binding: 1,
            resource: wgpu::BindingResource::Sampler(&diffuse_sampler),
        },
    ],
});
```

- **`layout`** — the signature this group claims to satisfy; every entry must match a slot.
- **`BindingResource::TextureView`** — the view from 5.11, not the texture.
- **`BindingResource::Sampler`** — the sampler.
- The group stores handles, so texture, view and sampler must outlive it.

### 5.14 Wiring the layout into the pipeline

```rust
let render_pipeline_layout =
    device.create_pipeline_layout(&wgpu::PipelineLayoutDescriptor {
        label: Some("Render Pipeline Layout"),
        bind_group_layouts: &[Some(&texture_bind_group_layout)],
        immediate_size: 0,
    });
```

- **`bind_group_layouts`** — indexed by `@group`. In wgpu 31 each element is an `Option`, so
  a pipeline can leave a slot empty while using a higher-numbered group.
- **`immediate_size: 0`** — no push-constant-style data.

The pipeline descriptor is unchanged: same shader, same `Vertex::desc()`. Only the layout
(5.15) and the WGSL (5.16) change.

### 5.15 Vertex data: replace color with UVs

```rust
#[repr(C)]
#[derive(Copy, Clone, Debug, bytemuck::Pod, bytemuck::Zeroable)]
struct Vertex {
    position: [f32; 3],
    tex_coords: [f32; 2],
}
```

- **`#[repr(C)]`** — guarantees the field order and padding the GPU expects.
- **`tex_coords: [f32; 2]`** — replaces `color`, at offset 12.
- **`bytemuck::Pod` / `Zeroable`** — assert there are no invalid bit patterns, which makes
  `cast_slice` sound.
- **`Copy, Clone, Debug`** — `Copy` lets the `VERTICES` const array be used by value.

The vertex buffer layout follows the struct:

```rust
attributes: &[
    wgpu::VertexAttribute {
        offset: 0,
        shader_location: 0,
        format: wgpu::VertexFormat::Float32x3,
    },
    wgpu::VertexAttribute {
        offset: std::mem::size_of::<[f32; 3]>() as wgpu::BufferAddress,
        shader_location: 1,
        format: wgpu::VertexFormat::Float32x2,
    },
],
```

- **`shader_location`** — matches `@location(0/1)`; changing one without the other fails
  pipeline validation.
- **`offset`** — bytes into one vertex, written as `size_of::<[f32; 3]>()` rather than 12.
- **`format: Float32x2`** — 8 bytes at that offset; the total must not exceed
  `array_stride`.

Vertex `A` before and after the flip:

| | position | tex_coords |
|---|---|---|
| before | `[-0.0868241, 0.49240386, 0.0]` | `[0.4131759, 0.99240386]` |
| after | `[-0.0868241, 0.49240386, 0.0]` | `[0.4131759, 0.00759614]` |

`0.00759614` is `1 - 0.99240386`. Every vertex is flipped the same way:

```rust
const VERTICES: &[Vertex] = &[
    Vertex { position: [-0.0868241, 0.49240386, 0.0],  tex_coords: [0.4131759, 0.00759614] }, // A
    Vertex { position: [-0.49513406, 0.06958647, 0.0], tex_coords: [0.0048659444, 0.43041354] }, // B
    Vertex { position: [-0.21918549, -0.44939706, 0.0], tex_coords: [0.28081453, 0.949397] }, // C
    Vertex { position: [0.35966998, -0.3473291, 0.0],  tex_coords: [0.85967, 0.84732914] }, // D
    Vertex { position: [0.44147372, 0.2347359, 0.0],   tex_coords: [0.9414737, 0.2652641] }, // E
];
```

The UVs map the pentagon's `[-0.5, 0.5]` square onto the image with `u = x + 0.5` and
`v = 0.5 - y`.

> **Rust for C++ — `Pod` and `cast_slice`.** `cast_slice(&VERTICES)` is a
> `reinterpret_cast<const uint8_t*>` checked at compile time: both types must be `Pod`.

### 5.16 The shaders

The vertex shader forwards the UV and does nothing else:

```wgsl
struct VertexInput {
    @location(0) position: vec3<f32>,
    @location(1) tex_coords: vec2<f32>,
}

struct VertexOutput {
    @builtin(position) clip_position: vec4<f32>,
    @location(0) tex_coords: vec2<f32>,
}

@vertex
fn vs_main(model: VertexInput) -> VertexOutput {
    var out: VertexOutput;
    out.tex_coords = model.tex_coords;
    out.clip_position = vec4<f32>(model.position, 1.0);
    return out;
}
```

- **`@location(1) tex_coords`** — matches `shader_location: 1` in the vertex layout.
- **`VertexOutput.tex_coords`** — interpolated across the triangle, so the image stretches
  over the geometry.
- **`@builtin(position)`** — the clip-space position the pipeline consumes.

The fragment shader replaces the chapter 4 color with a sample:

```wgsl
@group(0) @binding(0) var t_diffuse: texture_2d<f32>;
@group(0) @binding(1) var s_diffuse: sampler;

@fragment
fn fs_main(in: VertexOutput) -> @location(0) vec4<f32> {
    return textureSample(t_diffuse, s_diffuse, in.tex_coords);
}
```

- **`texture_2d<f32>`** — matches `view_dimension: D2` and `sample_type: Float`.
- **`sampler`** — matches `SamplerBindingType::Filtering`.
- **`textureSample(...)`** — normalized `(u, v)`, filtered `vec4<f32>`; wrap and filtering
  come from the sampler.
- **`in.tex_coords`** — already flipped in the vertex data, so nothing to correct here.

### 5.17 Storing it on `State` and binding it

```rust
pub struct State {
    // ... surface, device, queue, config, pipeline, buffers as before
    #[allow(dead_code)]
    diffuse_texture: texture::Texture,
    diffuse_bind_group: wgpu::BindGroup,
}
```

In `render`, one line between `set_pipeline` and the vertex buffer:

```rust
render_pass.set_bind_group(0, &self.diffuse_bind_group, &[]);
```

- **`set_bind_group(0, ...)`** — group 0, matching `@group(0)`; the empty slice is the
  dynamic-offset list.
- **`diffuse_texture`** — kept alive because the group holds handles to its view and
  sampler; `#[allow(dead_code)]` silences the warning.
- Both are returned from `State::new` like chapter 4's buffers.

### 5.18 Moving texture creation into a module

Texture creation is about 60 lines, and later chapters need it. Upstream moves it to
`src/texture.rs`:

```rust
pub struct Texture {
    #[allow(unused)]
    pub texture: wgpu::Texture,
    pub view: wgpu::TextureView,
    pub sampler: wgpu::Sampler,
}

impl Texture {
    pub fn from_bytes(
        device: &wgpu::Device,
        queue: &wgpu::Queue,
        bytes: &[u8],
        label: &str,
    ) -> anyhow::Result<Self> {
        let img = image::load_from_memory(bytes)?;
        Self::from_image(device, queue, &img, Some(label))
    }
}
```

- **`mod texture;`** — the file is the module; no header, no build-system entry.
- **`pub` per field** — fields are private by default even when the struct is public.
- **`from_bytes`** — decodes, then delegates to `from_image` (5.9–5.11 unchanged).
- **`anyhow::Result<Self>`** — `?` on decode errors; the caller decides whether that is
  fatal.
- **`Some(label)`** — adapts `&str` to `Option<&str>`.

`State::new` shrinks to:

```rust
let diffuse_bytes = include_bytes!("happy-tree.png");
let diffuse_texture =
    texture::Texture::from_bytes(&device, &queue, diffuse_bytes, "happy-tree.png").unwrap();

let diffuse_bind_group = device.create_bind_group(&wgpu::BindGroupDescriptor {
    layout: &texture_bind_group_layout,
    entries: &[
        wgpu::BindGroupEntry {
            binding: 0,
            resource: wgpu::BindingResource::TextureView(&diffuse_texture.view),
        },
        wgpu::BindGroupEntry {
            binding: 1,
            resource: wgpu::BindingResource::Sampler(&diffuse_texture.sampler),
        },
    ],
    label: Some("diffuse_bind_group"),
});
```

- The bind group stays in `lib.rs`: a `Texture` should not know a pipeline's layout.
- **`.unwrap()`** — an embedded asset that fails to decode is a build-time mistake.
- The group now points at `diffuse_texture.view` and `diffuse_texture.sampler`.

## Putting it together

```
happy-tree.png
   │ include_bytes! (at compile time)
   ▼
[ &[u8] ] ──image::load_from_memory──▶ DynamicImage ──to_rgba8──▶ RgbaImage (CPU)
                                                                    │
                                              queue.write_texture   │
                                                                    ▼
                                                              wgpu::Texture
                                                                    │
                                                  create_view ──────┴──── create_sampler
                                                        │                    │
                                                        ▼                    ▼
                                             TextureView              Sampler
                                                        │                    │
                                                        └──── BindGroup ─────┘
                                                                  │  (layout: texture + sampler)
                                                                  ▼
                                       pipeline layout ──▶ pipeline ──▶ set_bind_group(0)
                                                                  │
                                                       @group(0) @binding(0/1)
                                                                  ▼
                                                   textureSample(t_diffuse, s_diffuse, uv)
```

Per frame the only new call is `set_bind_group(0, ...)`. The texture, view, sampler and
group are created once, in `State::new`.

## Run it

You should see the chapter 4 pentagon covered by the tree. Upside down means the UVs were
not flipped: use `1 - v`.

| Symptom | Cause |
|---|---|
| Bind group layout validation error | Group created with a different layout, or the wrong `set_bind_group` index. |
| Black texture | Missing `TEXTURE_BINDING`/`COPY_DST`, or a `bytes_per_row` mismatch. |
| Too dark or washed out | `Rgba8Unorm` against an sRGB surface, or the reverse. |
| Odd wrapping at the edges | `Repeat` with UVs outside `[0, 1]`. |
| Stretched or mirrored | UVs do not match the geometry. |

## Web notes

- **Image decoding.** `image` works in WebAssembly with `default-features = false`; its
  JPEG path needs `rayon` threads, hence the defaults.
- **`include_bytes!`** embeds the PNG in the `.wasm` binary.
- **Formats.** `Rgba8UnormSrgb` works on WebGL2; exotic formats and `view_formats` do not.
- **Backend.** Upstream selects `Backends::GL` under `cfg(target_arch = "wasm32")`, omitted
  from the snippets here.
- **Bootstrapping.** `State::new` is driven by `spawn_local` and `EventLoopProxy`; there is
  no `pollster::block_on` on the web.

## Exercises

1. **Swap textures on space.** Load a second image, make a second bind group with the same
   layout, and switch groups on `KeyCode::Space`.
2. **Compare filters.** Set `mag_filter` to `Nearest`, then `min_filter` to `Linear`.
   Magnification shows up close, minification at a distance.
3. **Tile it.** Set all `address_mode_*` fields to `Repeat` and let the UVs run to `2.0`.
4. **Tint.** Multiply the sample by `vec4<f32>(1.0, 0.5, 0.5, 1.0)` in `fs_main`.

## What's next

Chapter 6 adds uniform buffers and a camera: a `mat4x4` view-projection matrix uploaded
every frame, another bind group entry, and a 3D spin of the same geometry.

---

[← Previous: Buffers and Indices](04-buffer.md) · [Next: Uniform Buffers and a 3D Camera →](06-uniforms.md)
