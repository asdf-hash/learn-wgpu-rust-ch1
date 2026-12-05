# Textures and Bind Groups

**Code:** [upstream crate](https://github.com/sotrh/learn-wgpu/tree/master/code/beginner/tutorial5-textures) · **Upstream chapter:** [Textures and bind groups](https://sotrh.github.io/learn-wgpu/beginner/tutorial5-textures/)

## What this chapter adds

The pentagon from chapter 4 gets an image painted across it. To do that you meet the
objects that connect CPU-side pixels to shader-side sampling: a `Texture`, a
`TextureView`, a `Sampler`, a `BindGroupLayout` and a `BindGroup`. The vertex format
changes from `position + color` to `position + tex_coords`, and the fragment shader
replaces "return the interpolated color" with "look up the texture at these coordinates".

By the end, the pipeline samples an image that was decoded at runtime and uploaded to the
GPU, and you can swap that image for another one without touching the pipeline.

## Before you start

- Chapter 2's `State::new`: you need the `device`, the `queue`, and a configured surface.
- Chapter 3's render pipeline and its two WGSL entry points, `vs_main` and `fs_main`.
- Chapter 4's vertex buffer, index buffer, `Vertex` struct and `Vertex::desc()`.
- The idea that a `RenderPass` binds resources by index before drawing.

---

## Theory

### 5.1 A texture is not an image file

An image file is a compressed, encoded blob on disk: PNG rows, JPEG coefficients, a
header, maybe an alpha channel. A **texture** is an array of *texels* living in GPU
memory, in a layout the GPU can filter and cache efficiently.

The two are connected by a decode step that happens on the CPU:

```
happy-tree.png ──decode (image crate)──▶ Vec<u8> of RGBA ──upload──▶ Texture
   compressed                              plain pixels              GPU memory
```

`wgpu` does not decode images. It takes bytes plus a description of how those bytes are
laid out, and copies them into a texture you created. That is why this chapter adds the
`image` crate as a dependency: it is the decoder, and it is entirely outside the GPU API.

### 5.2 A texture has a format, and the format is a promise

Every texture declares a `TextureFormat`. `Rgba8UnormSrgb` means:

| Part | Meaning |
|---|---|
| `Rgba` | four channels: red, green, blue, alpha |
| `8` | eight bits per channel |
| `Unorm` | stored as an unsigned integer, read by the shader as a float in `[0, 1]` |
| `Srgb` | the values are sRGB-encoded, so sampling converts them to linear light |

The `Srgb` suffix is not cosmetic. Chapter 2 picks a surface format with an sRGB suffix,
which makes the GPU convert linear shader output to sRGB when writing to the swap chain.
If you upload sRGB pixels into a non-sRGB texture format, that conversion is skipped and
your texture comes out too dark. Format and color space must agree with how the bytes were
produced.

Textures also declare **usage**. Usage flags are how `wgpu` validates that you are not
using a resource in a way you did not ask for:

| Flag | Allows |
|---|---|
| `TEXTURE_BINDING` | sampling it in a shader, through a view |
| `COPY_DST` | writing pixels into it with `queue.write_texture` |
| `COPY_SRC` | reading it back, or copying it elsewhere |
| `RENDER_ATTACHMENT` | rendering into it (chapter 13 does this) |

A texture without `TEXTURE_BINDING` cannot be sampled, no matter how it was created. The
error you get is a validation error at bind-group creation or at draw time, not a silent
failure.

A 2D texture is still described as 3D. `Extent3d { width, height, depth_or_array_layers }`
uses `depth_or_array_layers: 1` for a plain 2D image. Mipmaps and array layers exist in
the same descriptor (`mip_level_count`, `sample_count`); this chapter uses one of each.

### 5.3 Sampling is a separate operation from the texture

A shader never reads a texel by integer index. It asks the GPU to **sample** at a
normalized coordinate `(u, v)` and gets back a filtered color. Three things control the
result:

- **The wrap mode** (`address_mode_u/v/w`): what happens when `u` or `v` falls outside
  `[0, 1]`. `ClampToEdge` repeats the border pixel; `Repeat` tiles the image;
  `MirrorRepeat` tiles it flipped every other time.
- **The minification filter** (`min_filter`): used when one screen pixel covers more than
  one texel — the texture is far away or small on screen.
- **The magnification filter** (`mag_filter`): used when one texel covers several screen
  pixels — the texture is close to the camera.

`Linear` interpolates between neighboring texels; `Nearest` takes the closest one and
looks blocky, which is what you want for pixel art. `mipmap_filter` does the same job
between mip levels, which is why it is set here even though this chapter has only one mip.

All of that lives in a `Sampler`, not in the texture. One texture can be sampled with a
clamping, linearly filtered sampler in one draw and a repeating, nearest one in the next.

### 5.4 Views are the shader's window into a texture

A `TextureView` is what you actually bind to a shader. The default view covers the whole
texture: all mip levels, all array layers, same format. That indirection exists because
the GPU needs to know exactly which subresource and which interpretation a binding refers
to, and because a view can reinterpret a texture (a 2D array slice as a 2D texture, for
example) without copying it.

For this chapter, `TextureViewDescriptor::default()` is all you need. The important part is
that bind groups take views, never textures.

### 5.5 Bind groups: signature, instance, and layout

Three different objects, three different jobs, and the naming makes them easy to confuse:

```
BindGroupLayout   the signature: "at binding 0, a filterable 2D texture;
                                  at binding 1, a filtering sampler"
      │
      ├─ BindGroup   the instance: "binding 0 is THIS view, binding 1 is THIS sampler"
      │
      └─ PipelineLayout   the list of group layouts the pipeline uses,
                          indexed by @group number
```

The shader side names them:

```wgsl
@group(0) @binding(0) var t_diffuse: texture_2d<f32>;
@group(0) @binding(1) var s_diffuse: sampler;
```

`@group(0)` selects an entry in the pipeline layout's `bind_group_layouts` slice.
`@binding(0)` selects an entry inside that group's layout. At draw time,
`set_bind_group(0, &group, &[])` supplies the actual resources for group 0. If the group
you bind does not match the layout the pipeline was created with, `wgpu` reports a
validation error before any pixels are drawn.

The reason layout and group are separate objects is reuse. A layout says "one texture and
one sampler at fixed indices"; any number of groups can satisfy it, and you can swap the
group between draws without rebuilding the pipeline. That is how a renderer draws a
thousand different materials with one pipeline.

![How a bind group layout, a bind group, and a pipeline layout relate, and how WGSL indexes the slots.](../assets/diagrams/ch5-bindgroup.svg){ .diagram }

<span class="figure-caption">The layout declares the slots, the group fills them, and the pipeline layout says which groups the shaders may read.</span>

### 5.6 Texture coordinates and the y-axis

Texture coordinates are normalized: `(0, 0)` is one corner, `(1, 1)` the opposite one.
The convention is that `(0, 0)` is the **top-left** of the image and `v` grows downward,
because that is how image files store rows.

Clip space in `wgpu` has `y` growing upward, and the NDC origin at the center. If you
assign texture coordinates by naively mapping the pentagon's vertex positions into
`[0, 1]`, the image appears vertically flipped. The fix is to use `1 - v`, either in the
vertex data or in the shader. The upstream code does it in the vertex data, so the shader
stays a single `textureSample` call.

---

## The code, in order

Everything below is a delta on chapter 4. The instance, adapter, device, surface
configuration and window plumbing do not change.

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

- **`image`** decodes PNG and JPEG into RGBA bytes. `default-features = false` turns off
  the formats you do not use and, more importantly, the JPEG decoder's `rayon` worker
  threads, which do not exist in a WebAssembly build.
- **`features = ["png", "jpeg"]`** re-enables just the two decoders this chapter needs.
- **`bytemuck`** is how you turn `&[Vertex]` into `&[u8]` for the vertex buffer. Chapter 4
  already used it for the index buffer; this chapter derives it for `Vertex`.

> **Rust for C++ — `cfg!` and target-specific dependencies.** Cargo lets a dependency be
> conditional on the target. The `[target.'cfg(target_arch = "wasm32")'.dependencies]`
> section in the upstream manifest is the C++ `#ifdef` equivalent, applied at the package
> level rather than in a source file. The native build never sees those crates.

### 5.8 Decoding the image

```rust
// State::new(), after the surface config
let diffuse_bytes = include_bytes!("happy-tree.png");
let diffuse_image = image::load_from_memory(diffuse_bytes).unwrap();
let diffuse_rgba = diffuse_image.to_rgba8();

use image::GenericImageView;
let dimensions = diffuse_image.dimensions();
```

- **`include_bytes!`** embeds the file in the executable at compile time and yields a
  `&'static [u8; N]`. There is no runtime path to get wrong, and the image ships with the
  binary. It is a macro, hence the `!`.
- **`image::load_from_memory`** sniffs the format and decodes to a `DynamicImage`, an
  enum over the possible pixel layouts. It returns a `Result`, so `unwrap()` is an
  assertion that the embedded file is valid — a broken asset is a build-time mistake, not
  a runtime condition.
- **`to_rgba8()`** converts to a concrete `RgbaImage`: 8 bits per channel, alpha included.
  The `to_` prefix matters: a JPEG has no alpha channel, and `as_rgba8()` would refuse to
  reinterpret one; `to_rgba8()` allocates a new buffer with alpha added.
- **`use image::GenericImageView;`** brings the trait that provides `dimensions()` into
  scope. This is a common Rust stumbling block: the method exists on the type only when
  the trait is imported.

> **Rust for C++ — trait methods need the trait in scope.** In C++ a member function is
> found through the class. In Rust, `dimensions()` is a trait method, so the compiler
> needs to know the trait. Importing it is like adding `#include` for the declaration, but
> the failure mode is specific: "no method named `dimensions` found", with a suggestion to
> import `image::GenericImageView`.

`dimensions` is a tuple `(u32, u32)` — width, height. Rust tuples are indexed with `.0`
and `.1`, not `first`/`second`.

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

- **`size`** is in texels, and `depth_or_array_layers: 1` is what makes this a plain 2D
  texture rather than a volume or an array.
- **`mip_level_count: 1`** — no mip chain. Generating mips is a later chapter; with one
  level, minification aliases.
- **`sample_count: 1`** — no multisampling. The value must match the pipeline's
  `multisample.count` when the texture is used as a render target; for sampling, it must
  match the bind group layout's `multisampled` flag.
- **`format`** must match what the shader expects for sampling (`Float { filterable: true }`
  in the layout) and what the bytes actually contain (`Rgba8UnormSrgb` from `to_rgba8`).
- **`usage`** is the promise from 5.2: sample it, and write into it. `RENDER_ATTACHMENT`
  is deliberately absent — nothing renders into this texture.
- **`view_formats: &[]`** means no format reinterpretation is allowed through views.
- **`texture_binding_view_dimension: None`** is a wgpu 31 field that would let you restrict
  which view dimensions may be created for this texture. `None` leaves the choice to wgpu;
  set it only when you want that restriction enforced.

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

- **`TexelCopyTextureInfo`** says where the copy goes: which texture, which mip level
  (`0`), which corner (`Origin3d::ZERO`), and which aspect. For a color texture the aspect
  is `All`; depth/stencil textures have separate aspects.
- **`&diffuse_rgba`** is the source data. `RgbaImage` dereferences to `[u8]`, so the
  reference coerces to the `&[u8]` the function wants — no `.as_raw()` call needed.
- **`bytes_per_row`** is four bytes per pixel times the width: the stride between the start
  of one row and the next. `rows_per_image` is the height.
- **`texture_size`** must describe the same region as the layout; `wgpu` validates that
  the source is big enough and that the destination is inside the texture.

`write_texture` is the shortcut. The older approach — create a `COPY_SRC` buffer, encode
`copy_buffer_to_texture`, submit — needs `bytes_per_row` padded to a multiple of 256. The
queue method stages the data for you and is what you should reach for first.

> **Rust for C++ — `Option` fields and `..Default::default()`.** Fields such as
> `bytes_per_row` are `Option<u32>` because wgpu can infer them in some cases. `Some(x)`
> supplies a value, `None` asks it to infer. Constructors for descriptors are plain struct
> literals; `..Default::default()` fills every field you did not name, like C++ designated
> initializers with a defaulted base.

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

- **`create_view(&TextureViewDescriptor::default())`** creates the full-texture view from
  5.4. The texture itself is never bound to a shader.
- **`address_mode_*`** is per axis. `ClampToEdge` on all three is the safe default for a
  sprite that covers its geometry exactly.
- **`mag_filter: Linear`** smooths the tree when it is magnified on screen;
  **`min_filter: Nearest`** keeps minification sharp. They are independent on purpose —
  you can make a texture smooth up close and crisp far away, or the reverse.
- **`..Default::default()`** fills the remaining descriptor fields (LOD clamps, anisotropy,
  comparison function) with their defaults.
- The sampler is a separate object from the texture: the same texture can be bound with
  different samplers in different draws.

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

- **`binding: 0` / `binding: 1`** match `@binding(0)` and `@binding(1)` in the WGSL shader.
  The numbers are a contract between layout and shader; `wgpu` checks it when the pipeline
  is created.
- **`visibility: FRAGMENT`** says only the fragment shader may use these bindings. Sampling
  a texture from the vertex shader requires `VERTEX` (or both, `VERTEX | FRAGMENT`).
- **`BindingType::Texture`** describes a sampled texture: not multisampled, a 2D view, and
  float samples that may be filtered.
- **`sample_type: Float { filterable: true }`** has to agree with the sampler: a
  `Filtering` sampler cannot be paired with a non-filterable texture binding. That
  consistency is checked at pipeline creation.
- **`BindingType::Sampler(SamplerBindingType::Filtering)`** is a filtering sampler, the
  kind that can do `Linear`.
- **`count: None`** means a single binding, not an array of bindings (bindings can be
  arrays, addressed by index in the shader).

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

- **`layout`** is the signature this group claims to satisfy. Every entry must correspond
  to an entry in that layout, with the same binding number and resource kind.
- **`BindingResource::TextureView`** takes the view from 5.11, not the texture.
- **`BindingResource::Sampler`** takes the sampler.
- The group stores handles, not copies: the texture, view and sampler must stay alive as
  long as the group can be used.

### 5.14 Wiring the layout into the pipeline

```rust
let render_pipeline_layout =
    device.create_pipeline_layout(&wgpu::PipelineLayoutDescriptor {
        label: Some("Render Pipeline Layout"),
        bind_group_layouts: &[Some(&texture_bind_group_layout)],
        immediate_size: 0,
    });
```

- **`bind_group_layouts`** is indexed by `@group` number: element 0 is group 0. In wgpu 31
  each element is an `Option`, so a pipeline can leave a group slot empty while using a
  higher-numbered group; `Some(&layout)` fills this one.
- **`immediate_size: 0`** is space for push-constant-style data. This chapter uses none.

The render pipeline descriptor itself does not change. It already points at the same
shader module and calls `Vertex::desc()` for its vertex layout, so the layout's new
contents (5.15) flow through without edits. What does change is the layout
`Vertex::desc()` returns and the WGSL that consumes it (5.16).

Binding the group is a draw-time call, covered in 5.17.

### 5.15 Vertex data: replace color with UVs

```rust
#[repr(C)]
#[derive(Copy, Clone, Debug, bytemuck::Pod, bytemuck::Zeroable)]
struct Vertex {
    position: [f32; 3],
    tex_coords: [f32; 2],
}
```

- **`#[repr(C)]`** guarantees the field order and padding that the GPU expects. Without it,
  Rust may reorder fields.
- **`tex_coords: [f32; 2]`** replaces the old `color: [f32; 3]`. Two floats per vertex, at
  offset 12 (three floats for position).
- **`bytemuck::Pod` / `Zeroable`** are unsafe marker traits that assert the type has no
  invalid bit patterns and can be viewed as bytes. They are what makes `cast_slice` sound.
- **`Copy, Clone, Debug`** are ordinary derives; `Copy` is what lets the `VERTICES` const
  array be used by value.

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

- **`shader_location`** matches `@location(0)` and `@location(1)` in the vertex shader's
  input struct. Changing one without the other is a pipeline validation error.
- **`offset`** is the byte offset inside one vertex. It is written as
  `size_of::<[f32; 3]>()`, which is 12, rather than a hard-coded 12, so reordering the
  struct fields forces you to update the offset or notice the mistakes.
- **`format: Float32x2`** consumes eight bytes at that offset. The total must not exceed
  `array_stride`, which is `size_of::<Vertex>()`.

The vertex data itself carries the UVs. Here is vertex `A` before and after the y-flip:

| | position | tex_coords |
|---|---|---|
| before | `[-0.0868241, 0.49240386, 0.0]` | `[0.4131759, 0.99240386]` |
| after | `[-0.0868241, 0.49240386, 0.0]` | `[0.4131759, 0.00759614]` |

`0.00759614` is `1 - 0.99240386`. Every other vertex gets the same treatment:

```rust
const VERTICES: &[Vertex] = &[
    Vertex { position: [-0.0868241, 0.49240386, 0.0],  tex_coords: [0.4131759, 0.00759614] }, // A
    Vertex { position: [-0.49513406, 0.06958647, 0.0], tex_coords: [0.0048659444, 0.43041354] }, // B
    Vertex { position: [-0.21918549, -0.44939706, 0.0], tex_coords: [0.28081453, 0.949397] }, // C
    Vertex { position: [0.35966998, -0.3473291, 0.0],  tex_coords: [0.85967, 0.84732914] }, // D
    Vertex { position: [0.44147372, 0.2347359, 0.0],   tex_coords: [0.9414737, 0.2652641] }, // E
];
```

The UVs are computed so the tree's square maps onto the pentagon. Concretely, `u = x +
0.5` and `v = 0.5 - y`: the pentagon's `[-0.5, 0.5]` square maps onto the image's `[0, 1]`
square, with the y-axis flipped as described in 5.6.

> **Rust for C++ — `Pod` and `cast_slice`.** `bytemuck::cast_slice(&VERTICES)` is a checked
> `reinterpret_cast<const uint8_t*>`. The check is at compile time: the source and
> destination element types must both be `Pod`, and the destination must be byte-sized.
> This is the one place in the tutorial where a type's memory layout matters, and
> `#[repr(C)]` plus the derives are how you state it.

### 5.16 The shaders

The vertex shader gains an input, forwards it, and does nothing else:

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

- **`@location(1) tex_coords`** must match `shader_location: 1` from the vertex layout.
- **`VertexOutput.tex_coords`** is interpolated across the triangle by the rasterizer: each
  fragment receives the barycentric blend of its three vertices' UVs. That interpolation
  is what makes a texture stretch across geometry instead of appearing at three points.
- **`@builtin(position)`** is not a user attribute; it is the clip-space position the
  pipeline consumes.

The fragment shader replaces the chapter 4 color with a sample:

```wgsl
@group(0) @binding(0) var t_diffuse: texture_2d<f32>;
@group(0) @binding(1) var s_diffuse: sampler;

@fragment
fn fs_main(in: VertexOutput) -> @location(0) vec4<f32> {
    return textureSample(t_diffuse, s_diffuse, in.tex_coords);
}
```

- **`texture_2d<f32>`** is the WGSL type for a non-array 2D float texture. It lines up
  with `view_dimension: D2` and `sample_type: Float` in the layout.
- **`sampler`** is the WGSL type for a filtering sampler, matching
  `SamplerBindingType::Filtering`.
- **`textureSample(texture, sampler, coords)`** samples at normalized `(u, v)` and returns
  the filtered `vec4<f32>`. The sampler you pass decides wrap mode and filtering — the
  texture does not carry those.
- **`in.tex_coords`** is the interpolated value from the vertex stage. Because the vertex
  data already flipped `v`, nothing here compensates for the y-axis.

### 5.17 Storing it on `State` and binding it

```rust
pub struct State {
    // ... surface, device, queue, config, pipeline, buffers as before
    #[allow(dead_code)]
    diffuse_texture: texture::Texture,
    diffuse_bind_group: wgpu::BindGroup,
}
```

In `render`, one line goes between `set_pipeline` and the vertex buffer:

```rust
render_pass.set_bind_group(0, &self.diffuse_bind_group, &[]);
```

- **`set_bind_group(0, ...)`** supplies the resources for group 0, matching `@group(0)` in
  the shader. The empty slice is the dynamic-offset list; a group with no dynamic offsets
  passes `&[]`.
- **`diffuse_texture`** is kept even though nothing reads it after construction. The bind
  group holds handles to the texture's view and sampler; keeping the owning `Texture` alive
  makes the lifetime explicit. `#[allow(dead_code)]` silences the field-never-read warning.
- **`diffuse_bind_group`** is read every frame by `render`.
- Both must be returned from `State::new` and assigned in the `Ok(Self { ... })` block,
  exactly like the buffers from chapter 4.

### 5.18 Moving texture creation into a module

Creating a texture is about 60 lines, and every later chapter needs it. The upstream code
moves it to `src/texture.rs`:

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

- **`mod texture;`** at the top of `lib.rs` tells the compiler to include `src/texture.rs`
  as a module named `texture`. There is no header and no build-system entry: the file is
  the module.
- **`pub` on each field** is required because the struct is used from `lib.rs`. Fields are
  private by default even when the struct is public.
- **`from_bytes`** wraps the decode and delegates to `from_image`, which contains the
  texture, upload, view and sampler code from 5.9–5.11 unchanged.
- **`anyhow::Result<Self>`** lets both functions use `?` on decode errors instead of
  unwrapping inside the module. The caller decides whether a failure is fatal.
- **`Some(label)`** adapts the plain `&str` argument to the `Option<&str>` label field.

`State::new` then shrinks to:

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

- The bind group still lives in `lib.rs`, because a `Texture` should not know which layout
  a particular pipeline expects. The `Texture` owns the GPU objects; the bind group is
  pipeline plumbing.
- **`.unwrap()`** is the same choice as earlier: an embedded asset that fails to decode is
  a build-time mistake. `State::new` returns a `Result`, so `?` would propagate the error
  instead.
- The group now points at `diffuse_texture.view` and `diffuse_texture.sampler` instead of
  local variables.

---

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

Per frame, the only new call is `set_bind_group(0, ...)` before the draw. The texture,
view, sampler and group are created once, in `State::new`, and reused.

---

## Run it

You should see the pentagon from chapter 4 with the tree image covering it. If it appears
upside down, you are looking at the un-flipped UVs from 5.15: replace each `v` with `1 - v`.

Things that commonly go wrong:

| Symptom | Cause |
|---|---|
| Validation error about bind group layout | The group was created with a different layout than the pipeline uses, or `set_bind_group` used the wrong index. |
| Texture is black | Usage flags missing `TEXTURE_BINDING` or `COPY_DST`, or the upload layout (`bytes_per_row`) does not match the data. |
| Texture is too dark or washed out | Format is `Rgba8Unorm` while the surface is sRGB, or the reverse. |
| Edges of the texture wrap oddly | `address_mode_*` is `Repeat` and the UVs go outside `[0, 1]`. |
| Image is stretched or mirrored | UVs do not match the geometry; they are per-vertex data, not derived from position. |

---

## Web notes

- **Image decoding.** The `image` crate works in WebAssembly with `default-features =
  false`. The `rayon`-backed JPEG path is the reason to disable defaults; threads are not
  available there.
- **`include_bytes!`** behaves the same: the PNG is embedded in the `.wasm` binary.
- **Format support.** `Rgba8UnormSrgb` is supported on WebGL2. Exotic formats and
  `view_formats` reinterpretation are not; the descriptor here stays within what WebGL2
  allows.
- **Backend selection.** The upstream code selects `Backends::GL` under
  `#[cfg(target_arch = "wasm32")]`; that `cfg` is omitted from the snippets above for
  readability.
- **Bootstrapping.** As in earlier chapters, the async `State::new` is driven by
  `wasm_bindgen_futures::spawn_local` and delivered through an `EventLoopProxy`; the
  native `pollster::block_on` path does not exist on the web.

---

## Exercises

1. **Swap textures on space.** Load a second image with `Texture::from_bytes`, create a
   second bind group with the same layout, and store both on `State`. On `KeyCode::Space`
   flip which group `render` binds. Nothing else needs to change — that is the point of
   layouts being separate from groups.
2. **Compare filters.** Change `mag_filter` to `Nearest` and run again, then try
   `min_filter: Linear`. Note where the difference is visible: magnification shows up close,
   minification at a distance.
3. **Tile it.** Set all three `address_mode_*` fields to `Repeat` and change the UVs so they
   run from `0.0` to `2.0`. Predict what happens at the seam before you run it.
4. **Tint.** Multiply the sampled color by a constant in `fs_main`
   (`textureSample(...) * vec4<f32>(1.0, 0.5, 0.5, 1.0)`) and confirm the texture is
   modulated rather than replaced.

---

## What's next

The pipeline currently has no way to receive values that change per frame. Chapter 6 adds
uniform buffers and a camera: a `mat4x4` view-projection matrix uploaded to the GPU each
frame, another bind group entry for it, and a spinning 3D view of the same geometry.

---

[← Previous: Buffers and Indices](04-buffer.md) · [Next: Uniform Buffers and a 3D Camera →](06-uniforms.md)
