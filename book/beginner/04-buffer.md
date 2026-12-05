# Buffers and Indices

**Code:** [upstream crate](https://github.com/sotrh/learn-wgpu/tree/master/code/beginner/tutorial4-buffer) · **Upstream chapter:** [Buffers and Indices](https://sotrh.github.io/learn-wgpu/beginner/tutorial4-buffer/)

## What this chapter adds

Until now the triangle lived in the vertex shader as three `vec2` constants. This chapter
puts geometry in GPU memory — a **vertex buffer** for per-vertex data, an **index buffer**
for the triangles — and teaches the pipeline to read them. Result: a magenta pentagon with
nothing about its shape compiled into the shader.

## Before you start

- The pipeline from chapter 3, including `front_face: Ccw` and back-face culling.
- `State::render`, which records the pass in a block, then submits.
- `device` and `queue`; creating a resource is not using it.
- An sRGB surface format, which matters in 4.6.

## Theory

### 4.1 A buffer is memory, not a container

`wgpu::Buffer` is a handle to contiguous GPU memory: a size and usage flags. It does not
know element type, length or shape; the pipeline interprets the bytes.

- No CPU indexing. Reading back means mapping or copying out, explicitly.
- Usage is declared and checked. `VERTEX` and `INDEX` are bit flags; binding a buffer for a
  use its flags lack is a validation error.
- Size is fixed at creation. Growing means a new buffer.

Three upload paths: at creation (`create_buffer_init`, here), later from the CPU
(`queue.write_buffer`, chapter 6), or copied from a texture. `create_buffer_init` creates
the buffer and uploads in one call; underneath, the memory is *mapped* — CPU pointer,
write, unmap. Mapping is for read-back or per-frame updates.

> **Rust for C++ — buffers vs. arrays.** A `wgpu::Buffer` is a `VkBuffer`/`GLuint`, not a
> `std::vector`: untyped, unsized, not resizable. Type information lives in the pipeline
> layout, as in raw Vulkan.

### 4.2 Why vertex data leaves the shader

Hardcoded vertices fit one shape. Every loaded model has a different count and layout, and
changing the shader for each means recompiling the module at runtime and rebuilding the
pipeline. Geometry is data: the buffer holds any number of vertices, and the shader reads
them through a fixed contract — `@location(0)` is a `vec3<f32>` position, `@location(1)` a
color.

### 4.3 Stride, offset, format, location

`Vertex` is 24 bytes: position (12) then color (12), back to back. The GPU needs four
numbers per attribute and one per buffer:

```text
one vertex, 24 bytes (the stride)
+-----------------------------------+-----------------------------------+
| position: [f32; 3]                | color: [f32; 3]                   |
| 12 bytes at offset 0              | 12 bytes at offset 12             |
+-----------------------------------+-----------------------------------+
|<------------------------------- array_stride = 24 ----------------->|
```

| Term | Meaning | Here |
|---|---|---|
| `array_stride` | Bytes from one vertex to the next | `size_of::<Vertex>()` = 24 |
| `step_mode` | Advance per vertex or per instance | `Vertex` (the other is `Instance`, chapter 7) |
| `offset` | Where the attribute starts inside the vertex | `0` and `12` |
| `format` | Shape and type of the attribute | `Float32x3` = `vec3<f32>` |
| `shader_location` | Which `@location(n)` reads it | `0` and `1` |

Vertices need not be contiguous: position and color can be separate buffers with separate
layouts and counts. Interleaved is the common case because each vertex's bytes share a
cache line.

`format` encodes component count (1–4) and type (`Float32`, `Uint32`, `Sint32`, normalized
8/16-bit). `Float32x3` is three 32-bit floats. An attribute holds at most four components;
a matrix becomes several attributes, one per column.

![Interleaved vertex data with stride and attribute offsets, feeding an index buffer.](../assets/diagrams/ch4-vertex-buffer.svg){ .diagram }

<span class="figure-caption">Attributes are windows into one interleaved buffer: the same stride, different offsets.</span>

### 4.4 Indices: sharing vertices between triangles

A pentagon has five corners and three triangles that share them. Raw vertices would need
nine, repeating `B`, `C`, `E`:

```text
without indices:  9 vertices x 24 bytes = 216 bytes
with indices:     5 vertices x 24 bytes = 120 bytes
                  9 indices  x  2 bytes =  18 bytes
                                         ------
                                         138 bytes (+2 bytes alignment, below)
```

The index buffer is integers. `draw_indexed` takes three consecutive indices, looks each
up in the vertex buffer and rasterizes the triangle. Each vertex is transformed once per
draw, not once per use.

- **Index order is winding order.** With `front_face: Ccw` and culling, a clockwise
  triangle vanishes. These indices are counter-clockwise.
- **One index buffer per draw.** `set_index_buffer` is singular; several vertex buffers
  can be bound, index data cannot.

`u16` addresses 65,535 vertices. `IndexFormat::Uint32` exists, costs twice the memory, and
is for very large meshes.

### 4.5 The four-byte alignment rule

Copies into buffers are in multiples of four bytes. Nine `u16` indices are 18 bytes, so
upstream appends a tenth element:
`&[0, 1, 4, 1, 2, 4, 2, 3, 4, /* padding */ 0]`.

That is 20 bytes. `num_indices` is `INDICES.len()`, so the draw asks for ten indices; the
tenth cannot complete a triangle (they are consumed in threes) and the rasterizer ignores
it. It only satisfies alignment.

The rule is about bytes, not elements, and applies to every buffer you upload.

### 4.6 Why the magenta looks wrong

The vertex color is `[0.5, 0.0, 0.5]`, yet a color picker reports about `#BC00BC` =
`(188, 0, 188)`. The surface format is sRGB: shaders work in linear space, sRGB storage is
gamma-encoded.

```text
srgb   = 1.055 * linear^(1/2.4) - 0.055
linear = ((srgb / 255 + 0.055) / 1.055)^2.4
```

`linear = 0.5` encodes to `srgb ≈ 0.735` = `188 / 255`. For an exact on-screen color,
supply its linear equivalent, or sample an sRGB texture, which converts on read
(chapter 5).

### 4.7 `#[repr(C)]`, `Pod`, and why the struct must be boring

Rust may reorder fields and insert padding — fatal for bytes read at computed offsets.
`#[repr(C)]` gives declaration order, C padding, predictable offsets.

`bytemuck` converts `&[Vertex]` to `&[u8]` and requires:

- `Copy` — required by `Pod`; makes the type trivially duplicable.
- `Zeroable` — all-zero bytes are a valid value.
- `Pod` — no padding, no invalid bit patterns, safe to reinterpret either way.

The derive is compiler-checked: a field that cannot satisfy it fails the derive. `[f32; 3]`
fields pass, and the struct has no padding.

> **Rust for C++ — `bytemuck::cast_slice`.** `reinterpret_cast<const std::byte*>` over a
> contiguous array, made safe by the `Pod` bound: no padding to leak, no invalid patterns.
> C++ compiles the same code without the promise.

## The code, in order

### 4.8 The dependency and the extension trait

```toml
bytemuck = { version = "1.24", features = ["derive"] }
```

```rust
use wgpu::util::DeviceExt;
```

- `derive` enables `#[derive(bytemuck::Pod, bytemuck::Zeroable)]`.
- `DeviceExt` is an **extension trait**: methods added to `wgpu::Device`. It must be in
  scope, or the compiler reports no `create_buffer_init`.
- Rust has no argument-type lookup; extension traits are how a crate adds methods to a
  foreign type. In C++, ADL or a wrapper class.

> **Rust for C++ — imports enable methods.** `use` on a trait brings its methods into
> method-call scope; that unrelated-looking import fixes "method not found".

### 4.9 The vertex type

```rust
#[repr(C)]
#[derive(Copy, Clone, Debug, bytemuck::Pod, bytemuck::Zeroable)]
struct Vertex {
    position: [f32; 3],
    color: [f32; 3],
}
```

- `#[repr(C)]`: `position` at 0, `color` at 12, 24 bytes, no padding. Every layout number
  depends on it.
- `#[derive(...)]`: `Copy`/`Clone` duplicate, `Debug` prints, `Pod`/`Zeroable` make it
  byte-castable.
- Fields are exactly what the shader reads; an extra field changes the stride.

> **Rust for C++ — derives.** Compiler-generated boilerplate, like implicit copy
> constructors. `Copy` is a bitwise copy, so it is refused for types owning a `String`.

### 4.10 The vertices

```rust
const VERTICES: &[Vertex] = &[
    Vertex { position: [-0.0868241, 0.49240386, 0.0], color: [0.5, 0.0, 0.5] }, // A
    Vertex { position: [-0.49513406, 0.06958647, 0.0], color: [0.5, 0.0, 0.5] }, // B
    Vertex { position: [-0.21918549, -0.44939706, 0.0], color: [0.5, 0.0, 0.5] }, // C
    Vertex { position: [0.35966998, -0.3473291, 0.0], color: [0.5, 0.0, 0.5] }, // D
    Vertex { position: [0.44147372, 0.2347359, 0.0], color: [0.5, 0.0, 0.5] }, // E
];
```

- In index order: `A=0` … `E=4`.
- Clip space, as in chapter 3: x/y in `[-1, 1]`, y up, z unused. No camera yet (chapter 6).
- One color for all five; per-vertex colors would interpolate across the surface.
- `const` is a compile-time slice, like `static const`; it lives in the binary.

### 4.11 The indices

```rust
const INDICES: &[u16] = &[0, 1, 4, 1, 2, 4, 2, 3, 4, /* padding */ 0];
```

- Each triple is a triangle: `(A, B, E)`, `(B, C, E)`, `(C, D, E)`.
- Counter-clockwise, matching `front_face: Ccw`; swap two and that triangle is culled.
- The trailing `0` is 4.5's padding, not geometry.
- `u16` is enough here; `set_index_buffer` must name the same type.

### 4.12 Creating the buffers

```rust
let vertex_buffer = device.create_buffer_init(&wgpu::util::BufferInitDescriptor {
    label: Some("Vertex Buffer"),
    contents: bytemuck::cast_slice(VERTICES),
    usage: wgpu::BufferUsages::VERTEX,
});
let index_buffer = device.create_buffer_init(&wgpu::util::BufferInitDescriptor {
    label: Some("Index Buffer"),
    contents: bytemuck::cast_slice(INDICES),
    usage: wgpu::BufferUsages::INDEX,
});
let num_indices = INDICES.len() as u32;
```

- `create_buffer_init` creates and uploads; size comes from `contents.len()`.
- `label` is a debug name, shown in validation errors; `Some` because optional.
- `contents` is `&[u8]`; `cast_slice` reinterprets. For `u16` it is a `Pod`
  reinterpretation.
- `usage` decides binding: `VERTEX` or `INDEX`. Neither is shader-readable.
- `as u32`: `len()` is `usize`, the draw wants `u32`; an explicit cast.
- Buffers and pipeline are independent; creation order does not matter.

> **Rust for C++ — `slice(..)`.** `..` means "everything"; the result is `&[T]` (pointer +
> length), like `std::span`.

### 4.13 Describing the layout

```rust
impl Vertex {
    fn desc() -> wgpu::VertexBufferLayout<'static> {
        wgpu::VertexBufferLayout {
            array_stride: std::mem::size_of::<Vertex>() as wgpu::BufferAddress,
            step_mode: wgpu::VertexStepMode::Vertex,
            attributes: &[
                wgpu::VertexAttribute {
                    offset: 0,
                    shader_location: 0,
                    format: wgpu::VertexFormat::Float32x3,
                },
                wgpu::VertexAttribute {
                    offset: std::mem::size_of::<[f32; 3]>() as wgpu::BufferAddress,
                    shader_location: 1,
                    format: wgpu::VertexFormat::Float32x3,
                },
            ],
        }
    }
}
```

- `desc` is associated, so the pipeline asks the type for its layout without an instance.
- `array_stride` is `size_of::<Vertex>()` (24), computed so added fields stay correct.
- `step_mode: Vertex` advances per vertex; `Instance` (chapter 7) advances per instance.
- Attribute 0: `offset: 0`, read by `@location(0)`.
- Attribute 1: after the first 12 bytes, read by `@location(1)`.
- `Float32x3` must match WGSL's `vec3<f32>`, or validation fails.
- `'static`: the attributes array is a constant, promoted to `'static`, so the layout may
  outlive the call.
- `size_of` is compile-time `sizeof`; `as wgpu::BufferAddress` converts to the API's `u64`.

> **Rust for C++ — `'static`.** A borrow valid for the whole program, like a pointer to a
> static array; safe to hand to the pipeline for its lifetime.

### 4.14 Telling the pipeline about it

```rust
vertex: wgpu::VertexState {
    module: &shader,
    entry_point: Some("vs_main"),
    buffers: &[Some(Vertex::desc())],
    compilation_options: Default::default(),
},
```

- Only `buffers` changes from chapter 3's `VertexState`.
- `buffers` is slots: index 0 is the first `set_vertex_buffer` argument.
- `Option` per slot: `Some` fills it, `None` leaves it empty, keeping slot numbers stable
  across pipelines.
- One layout per buffer; two vertex buffers need two entries and two binds, with
  independent strides.

### 4.15 Storing the new state

```rust
pub struct State {
    // ...
    render_pipeline: wgpu::RenderPipeline,
    vertex_buffer: wgpu::Buffer,
    index_buffer: wgpu::Buffer,
    num_indices: u32,
    window: Arc<Window>,
}
```

```rust
Ok(Self {
    // ...
    render_pipeline,
    vertex_buffer,
    index_buffer,
    num_indices,
    window,
})
```

- Dropping a buffer releases it; wgpu keeps it alive while the GPU still references it, but
  you lose the handle.
- `num_indices` caches `INDICES.len()` for the draw.
- Field init shorthand: `vertex_buffer,` means `vertex_buffer: vertex_buffer,`.

### 4.16 The shader reads the locations

```wgsl
struct VertexInput {
    @location(0) position: vec3<f32>,
    @location(1) color: vec3<f32>,
};

struct VertexOutput {
    @builtin(position) clip_position: vec4<f32>,
    @location(0) color: vec3<f32>,
};
```

- `@location(0/1)` are the layout's `shader_location`s; the names are irrelevant.
- `vec3<f32>` matches `Float32x3`; a `vec2` here fails validation.
- `VertexOutput` carries the clip position the rasterizer needs, plus interpolated color.

```wgsl
@vertex
fn vs_main(model: VertexInput) -> VertexOutput {
    var out: VertexOutput;
    out.color = model.color;
    out.clip_position = vec4<f32>(model.position, 1.0);
    return out;
}

@fragment
fn fs_main(in: VertexOutput) -> @location(0) vec4<f32> {
    return vec4<f32>(in.color, 1.0);
}
```

- `vs_main` holds no geometry: it copies the color and expands to `w = 1.0`.
- `fs_main` returns the interpolated color, alpha 1.
- Fragment `@location(0)` writes color target 0, matching the single `targets` entry.

### 4.17 Binding and drawing

```rust
render_pass.set_pipeline(&self.render_pipeline);
render_pass.set_vertex_buffer(0, self.vertex_buffer.slice(..));
render_pass.set_index_buffer(self.index_buffer.slice(..), wgpu::IndexFormat::Uint16);
render_pass.draw_indexed(0..self.num_indices, 0, 0..1);
```

- `set_pipeline` first: it defines the slots that later calls are validated against.
- `set_vertex_buffer(0, …)` fills slot 0, described by `buffers[0]`; the slice can select
  a sub-range.
- `IndexFormat::Uint16` must match the data. `Uint32` on `u16` reads pairs as one index.
- `draw_indexed(range, base_vertex, instances)`: base `0`, one instance.
- `draw` ignores indices and would draw only vertices 0–2 here.

## Putting it together

```text
CPU                                        GPU
VERTICES: &[Vertex]  --cast_slice-->  bytes
        |                                |
        | create_buffer_init             v
        +----------------------->  vertex_buffer (usage VERTEX)
                                          ^
INDICES: &[u16]      --cast_slice-->      |
        +----------------------->  index_buffer  (usage INDEX)
                                          ^
pipeline: buffers[0] = Vertex::desc() ----+  (stride 24, offsets 0/12,
                                              locations 0/1)
draw_indexed(0..10, 0, 0..1)
        |
        +--> for each group of 3 indices:
               fetch vertex -> run vs_main -> rasterize -> fs_main -> target
```

| Vertex field | Offset | Format | WGSL |
|---|---|---|---|
| `position` | 0 | `Float32x3` | `@location(0) vec3<f32>` |
| `color` | 12 | `Float32x3` | `@location(1) vec3<f32>` |

## Run it

A magenta pentagon on chapter 2's clear color. A triangle means the draw call is still
`draw(0..3, 0..1)`, or no index buffer is bound.

| Symptom | Cause |
|---|---|
| Validation error: vertex buffer 0 not set | `set_vertex_buffer` missing, or bound to a different slot than the pipeline layout |
| Geometry is stretched or scrambled | `array_stride` or an attribute `offset` does not match the struct |
| Validation error about attribute type | `format` and the WGSL type disagree (`Float32x2` vs `vec3`) |
| Nothing renders | Triangles wound clockwise while `front_face` is `Ccw`, so they are culled |
| Validation error on buffer creation | `contents` length is not a multiple of 4 (see 4.5) |
| Indices read as garbage | `IndexFormat` does not match the element type of the data |
| Colors look too dark or too bright | sRGB surface vs linear shader values (4.6) |

## Web notes

- Buffer code is unchanged under WebGL2; `bytemuck`, `create_buffer_init` and index buffers
  all work.
- Only the usual `cfg` differences apply: `GL` backend, downlevel limits, canvas window,
  `EventLoopProxy`. See chapter 1's appendix.
- `u32` indices need a WebGL2 extension; `u16` is portable.

## Exercises

1. Turn the pentagon into a square: four vertices, six indices (`0,1,2, 0,2,3`). Twelve
   bytes needs no padding. Check the winding with back-face culling on.
2. Switch `INDICES` to `&[u32]` and the call to `IndexFormat::Uint32`. What happens to
   alignment and the padding element?
3. Draw two separate triangles from one vertex buffer using indices, with a gap; then with
   two `draw` calls and no index buffer. Which is clearer, which uses less vertex data?
4. Set every color to `[0.5, 0.5, 0.5]`, predict the sRGB hex, check it with a color
   picker.

## What's next

The pentagon is flat and untextured, with color baked into vertices. Chapter 5 adds
textures, samplers and bind groups: image data to the GPU, sampling in the shader, and an
sRGB texture that fixes 4.6 for free.

---

[← Previous: The Pipeline](03-pipeline.md) · [Next: Textures and Bind Groups →](05-textures.md)
