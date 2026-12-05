# Buffers and Indices

**Code:** [upstream crate](https://github.com/sotrh/learn-wgpu/tree/master/code/beginner/tutorial4-buffer) · **Upstream chapter:** [Buffers and Indices](https://sotrh.github.io/learn-wgpu/beginner/tutorial4-buffer/)

## What this chapter adds

Until now the triangle existed only inside the vertex shader: three `vec2` constants
written in WGSL. This chapter moves the geometry into GPU memory — a **vertex buffer** for
the per-vertex data and an **index buffer** for the triangles — and teaches the render
pipeline how to read them. At the end you have a magenta pentagon built from five vertices
and nine indices, and nothing about the shape is compiled into the shader.

## Before you start

- The render pipeline from chapter 3, including its `primitive` state with
  `front_face: Ccw` and back-face culling.
- `State` and its `render()` method: the render pass is recorded inside a block, then
  submitted.
- `device` and `queue`, and the difference between creating a resource and using it.
- The surface is configured with an sRGB format, which matters at the end of this chapter.

## Theory

### 4.1 A buffer is memory, not a container

`wgpu::Buffer` is a handle to a contiguous block of GPU memory. It has a size in bytes and
a set of usage flags. It does **not** know what is stored in it: no element type, no
length, no shape. Interpreting the bytes is the pipeline's job, and that is the subject of
most of this chapter.

Three things follow from that:

- The CPU cannot index a buffer. To read it back you have to map it or copy it out, which
  is a separate, explicit operation.
- A buffer created for one purpose cannot be used for another. `BufferUsages::VERTEX`
  allows it to be bound as a vertex buffer; `BufferUsages::INDEX` allows it to be bound as
  an index buffer. They are bit flags, so one buffer can carry several usages, but using a
  buffer for something its flags do not include is a validation error.
- The amount of data is fixed at creation. Growing a buffer means creating a new one.

Data gets into a buffer in one of three ways: at creation (`create_buffer_init`, this
chapter), later from the CPU (`queue.write_buffer`, chapter 6), or by copying from a
texture. This chapter only needs the first.

`create_buffer_init` is a convenience wrapper: it creates the buffer and immediately
uploads the contents. The lower-level mechanism underneath is **mapping** — asking the
API for a CPU-visible pointer into the buffer's memory, writing, then unmapping. Mapping
is what you use when you need to read data back or update a buffer whose contents change
every frame. For one-time uploads it is more code for no benefit, which is why the
tutorial uses `create_buffer_init` here and `queue.write_buffer` later.

> **Rust for C++ — buffers vs. arrays.** A `wgpu::Buffer` is closer to a
> `VkBuffer`/`GLuint` than to a `std::vector`. Nothing about it is typed, sized or
> resizable. The type information lives in the pipeline layout, exactly as it would in
> raw Vulkan.

### 4.2 Why vertex data leaves the shader

Hardcoding vertices in WGSL works for exactly one shape. Every model you load later has a
different vertex count, different attributes and different triangles, and changing the
shader for each one means recompiling it — wgpu compiles shader modules at runtime, which
is slow — and rebuilding the pipeline. Geometry is data, so it belongs in memory the CPU
can fill, and the shader should read whatever happens to be there.

What the shader needs is a fixed contract: "attribute location 0 is a `vec3<f32>`
position, attribute location 1 is a `vec3<f32>` color". The buffer can hold any number of
vertices that follow that contract.

### 4.3 Stride, offset, format, location

A vertex is a small struct in memory. Here `Vertex` is 24 bytes: twelve for the position,
twelve for the color, packed back to back. The GPU has no idea where one field ends and
the next begins, so the pipeline describes it with four numbers per attribute and one per
buffer:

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

A vertex is not required to be one contiguous struct. You can split position and color
into two separate buffers, each with its own layout and vertex count. The interleaved
struct used here is the common case because it keeps each vertex's bytes on the same cache
line.

`format` is not free-form: it encodes a component count (1 to 4) and a type (`Float32`,
`Uint32`, `Sint32`, plus normalized 8- and 16-bit variants). `Float32x3` is three 32-bit
floats. An attribute cannot hold more than four components; a matrix is uploaded as
several attributes, one per column, which is what later chapters do.

![Interleaved vertex data with stride and attribute offsets, feeding an index buffer.](../assets/diagrams/ch4-vertex-buffer.svg){ .diagram }

<span class="figure-caption">Attributes are windows into one interleaved buffer: the same stride, different offsets.</span>

### 4.4 Indices: sharing vertices between triangles

A pentagon has five corners but three triangles, and the triangles share corners. Written
as raw vertices, three triangles need nine vertices, so `B`, `C` and `E` appear two or
three times:

```text
without indices:  9 vertices x 24 bytes = 216 bytes
with indices:     5 vertices x 24 bytes = 120 bytes
                  9 indices  x  2 bytes =  18 bytes
                                         ------
                                         138 bytes (+2 bytes alignment, below)
```

The index buffer is just an array of integers. `draw_indexed` reads three consecutive
indices at a time, looks each one up in the vertex buffer, and rasterizes the triangle.
Each vertex is transformed once per draw instead of once per use.

Two consequences matter:

- **The order of indices is the winding order.** With `front_face: Ccw` and back-face
  culling, a triangle whose indices run clockwise is culled and disappears. The pentagon's
  indices are chosen to be counter-clockwise.
- **There is exactly one index buffer at a time.** The call is `set_index_buffer`,
  singular. Multiple vertex buffers can be bound to different slots, but index data is a
  single stream per draw.

Index values are `u16` here, which addresses up to 65 535 vertices. `u32` indices exist
(`IndexFormat::Uint32`), cost twice the memory, and are needed only for very large meshes.

### 4.5 The four-byte alignment rule

Buffer contents must be copied in multiples of four bytes. Nine `u16` indices are
eighteen bytes, which is not a multiple of four, so the upstream array appends one extra
element and reads `&[0, 1, 4, 1, 2, 4, 2, 3, 4, /* padding */ 0]`.

That makes twenty bytes. `num_indices` is `INDICES.len()`, so the draw call asks for ten
indices. The tenth one cannot complete a triangle — indices are consumed in groups of
three — so it is ignored by the rasterizer. It exists only to satisfy the copy alignment;
it is not geometry.

This is the kind of detail that is invisible until it bites: the rule is about bytes, not
elements, and it applies to any buffer whose contents you upload.

### 4.6 Why the magenta looks wrong

The vertex color is `[0.5, 0.0, 0.5]`, but a color picker on the rendered pentagon reports
roughly `#BC00BC`, which is `(188, 0, 188)`. Nothing is broken; the surface format is
sRGB.

Shader code works in **linear** color space. An sRGB surface stores values gamma-encoded,
because human vision distinguishes dark tones more finely than bright ones. When the
fragment shader writes `0.5`, the hardware encodes it for display:

```text
srgb   = 1.055 * linear^(1/2.4) - 0.055
linear = ((srgb / 255 + 0.055) / 1.055)^2.4
```

`linear = 0.5` becomes `srgb ≈ 0.735`, which is `188 / 255`. That is the `#BC00BC` you
see. If you want a specific on-screen color, either supply its linear equivalent or — much
better — use an sRGB texture, where the conversion happens automatically when sampling.
That is chapter 5.

### 4.7 `#[repr(C)]`, `Pod`, and why the struct must be boring

Rust is allowed to reorder struct fields and insert padding to minimize size. That is
great for normal code and fatal for data handed to the GPU, which reads bytes at offsets
you computed. `#[repr(C)]` switches to C layout rules: fields in declaration order, C
padding, predictable offsets.

Two more requirements come from `bytemuck`, the crate that converts the slice of `Vertex`
into a slice of bytes:

- `Copy` — `Pod` requires it, and it makes the vertex type trivially duplicable.
- `Zeroable` — every byte pattern of all zeros is a valid value.
- `Pod` — "plain old data": no padding bytes, no invalid bit patterns, safe to
  reinterpret as raw bytes in either direction.

Deriving all three is checked by the compiler: if a field cannot satisfy them, the derive
fails. For `[f32; 3]` fields it succeeds, and the struct has no padding.

> **Rust for C++ — `bytemuck::cast_slice`.** This is `reinterpret_cast<const std::byte*>` over
> a contiguous array, wrapped in a safe API. The `Pod` bound is what makes it sound: it
> promises there are no padding bytes to leak and no invalid bit patterns to produce. The
> C++ version compiles without that promise, which is exactly the difference.

## The code, in order

### 4.8 The dependency and the extension trait

```toml
bytemuck = { version = "1.24", features = ["derive"] }
```

```rust
use wgpu::util::DeviceExt;
```

- The `derive` feature enables `#[derive(bytemuck::Pod, bytemuck::Zeroable)]`, so you do
  not write the unsafe impls by hand.
- `DeviceExt` is an **extension trait**: a trait implemented for `wgpu::Device` that adds
  methods from another module. It must be imported for the methods to exist; without it
  the compiler reports "no method named `create_buffer_init` found for struct `Device`".
- Rust has no free-function lookup by argument type, so extension traits are how a crate
  adds methods to a type it does not own. In C++ this would be a free function found by
  ADL, or a wrapper class.

> **Rust for C++ — imports enable methods.** A `use` of a trait is not only a name alias;
> it brings the trait's methods into scope for method-call syntax. This is why an
> apparently unrelated import can fix a "method not found" error.

### 4.9 The vertex type

```rust
#[repr(C)]
#[derive(Copy, Clone, Debug, bytemuck::Pod, bytemuck::Zeroable)]
struct Vertex {
    position: [f32; 3],
    color: [f32; 3],
}
```

- `#[repr(C)]` fixes the layout: `position` at offset 0, `color` at offset 12, total 24,
  no padding. Every number in the layout below depends on this.
- `#[derive(...)]` asks the compiler to generate trait implementations. `Copy` and `Clone`
  let the value be duplicated implicitly and explicitly; `Debug` lets it be printed;
  `Pod`/`Zeroable` make it byte-castable.
- The fields are exactly what the shader will read: a position and a color. Nothing else
  is uploaded, so any extra field would change the stride and must be accounted for in the
  layout.

> **Rust for C++ — derives are not macros you run.** `#[derive]` is compiler-generated
> boilerplate, comparable to letting the compiler write copy constructors and
> `operator<<` for you. The generated `Copy` is a bitwise copy, which is why it is only
> allowed for types where that is correct — the compiler refuses `Copy` for a type owning
> a `String`, for example.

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

- Five vertices, in the order the indices refer to them: `A=0`, `B=1`, `C=2`, `D=3`,
  `E=4`.
- Positions are in **clip space**, the same space the chapter 3 shader wrote directly:
  x and y in `[-1, 1]`, y up, z ignored for now. There is no camera transform yet; that
  arrives in chapter 6.
- All five vertices share the same color. Nothing requires that — with per-vertex colors
  the triangle would interpolate them across its surface, which is what the fragment
  shader receives.
- `const` here is a compile-time constant slice, the moral equivalent of a `static const`
  array in C++. It lives in the binary, not on the stack.

### 4.11 The indices

```rust
const INDICES: &[u16] = &[0, 1, 4, 1, 2, 4, 2, 3, 4, /* padding */ 0];
```

- Each group of three is one triangle: `(A, B, E)`, `(B, C, E)`, `(C, D, E)`.
- The order is counter-clockwise, matching `front_face: Ccw` in the pipeline. Flip two
  indices in a group and that triangle gets culled.
- The trailing `0` is the alignment padding from 4.5. It is not part of any triangle.
- `u16` is enough for five vertices; the type is part of the buffer's interpretation, and
  `set_index_buffer` must be told the same type.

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

- `create_buffer_init` creates the buffer and uploads the contents in one call. It derives
  the size from `contents.len()`, so there is no separate size field to get wrong.
- `label` is a debug name. It shows up in validation errors and GPU captures; `Some(...)`
  because a label is optional.
- `contents` must be `&[u8]`. `cast_slice` reinterprets the `Vertex` slice as bytes; for
  `INDICES` it is a no-op reinterpretation of `u16`s, which are already `Pod`.
- `usage` says what the buffer may be bound as. The vertex buffer gets `VERTEX`, the index
  buffer gets `INDEX`. Neither is readable by shaders.
- `INDICES.len() as u32` — `len()` returns `usize`; the draw call wants `u32`. The `as`
  cast is the explicit conversion Rust requires, like `static_cast<uint32_t>` with an
  overflow check left to you.
- Both buffers are created after the pipeline here, but order does not matter: a buffer
  and a pipeline are independent objects until a draw binds them together.

> **Rust for C++ — `&[T]` and `..`.** `VEC[..]` / `slice(..)` is a range expression: `..`
> means "everything". The result is a `&[T]` (pointer + length), the same idea as
> `std::span`, and it is what tells wgpu which part of a buffer to use.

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

- `desc` is an associated function, so the pipeline can ask the vertex type how it is laid
  out without an instance existing.
- `array_stride` is the whole vertex size, 24 bytes, computed rather than written as `24`
  so that adding a field keeps it correct.
- `step_mode: Vertex` advances once per vertex. `Instance` would advance once per drawn
  instance and reuse the same vertex for every one of them; that is how chapter 7 draws
  many objects cheaply.
- The first attribute starts at `offset: 0` and is read by `@location(0)`.
- The second starts after the first attribute's 12 bytes and is read by `@location(1)`.
  Computing it as `size_of::<[f32; 3]>()` documents where the number comes from.
- `format: Float32x3` is the shape the shader sees: `vec3<f32>`. It must match the WGSL
  type, or the pipeline is rejected with a type-mismatch validation error.
- The return type carries a `'static` lifetime. The attributes array is a constant
  expression, which Rust promotes to a `'static` value, so the layout can outlive the
  function call. Without that promotion, returning a reference to a local array would not
  compile.
- `std::mem::size_of::<T>()` is `sizeof(T)`, evaluated at compile time. For every use here
  the result is cast with `as wgpu::BufferAddress`, which is the API's `u64` byte-offset
  type (C++: `static_cast<uint64_t>`).

> **Rust for C++ — `'static`.** A `'static` borrow is valid for the whole program, like a
> pointer to a static array. The layout can then be handed to the pipeline, which keeps it
> (or a copy) for as long as the pipeline lives, with no dangling-reference risk.

### 4.14 Telling the pipeline about it

```rust
vertex: wgpu::VertexState {
    module: &shader,
    entry_point: Some("vs_main"),
    buffers: &[Some(Vertex::desc())],
    compilation_options: Default::default(),
},
```

- This is the `vertex` field of the render pipeline descriptor from chapter 3; only the
  `buffers` line changes.
- `buffers` is an array of **slots**. Index 0 corresponds to the first argument of
  `set_vertex_buffer`, index 1 to the second, and so on.
- Each slot is an `Option<VertexBufferLayout>`. `Some(layout)` fills it; `None` marks the
  slot as intentionally empty. That allows stable slot numbers when one pipeline uses
  vertex data and another uses vertex plus per-instance data.
- A `VertexBufferLayout` describes one buffer's memory. Two vertex buffers would mean two
  entries and two `set_vertex_buffer` calls; they do not need the same stride.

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

- The buffers must live as long as the renderer. Dropping a `wgpu::Buffer` releases it; if
  it is dropped while a submitted command buffer still references it, wgpu keeps it alive
  internally until the GPU is done, but you lose the handle and cannot draw with it again.
- `num_indices` caches `INDICES.len()`. `draw_indexed` needs a count, and recomputing it
  from the constant at every frame would be harmless but noisy.
- The constructor uses field init shorthand: `vertex_buffer,` means
  `vertex_buffer: vertex_buffer,`. The locals created in `new` have the same names as the
  fields.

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

- `@location(0)` and `@location(1)` are the two `shader_location` values from the layout.
  The names in WGSL are irrelevant; the numbers are the contract.
- `position` is a `vec3<f32>` because the attribute format is `Float32x3`. A `vec2` here
  would be a pipeline validation error.
- `VertexOutput` carries the clip-space position, which the rasterizer requires, and the
  color, which is interpolated per fragment and forwarded to the fragment shader.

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

- The vertex shader no longer contains any geometry. It copies the incoming color and
  expands the 3D position to the 4D homogeneous coordinate the rasterizer expects, with
  `w = 1.0`.
- The fragment shader returns the interpolated color with `alpha = 1.0`. Because every
  vertex has the same color, interpolation changes nothing here.
- `@location(0)` on the fragment return value means "write to color target 0", matching
  the single entry in the pipeline's `targets` array.

### 4.17 Binding and drawing

```rust
render_pass.set_pipeline(&self.render_pipeline);
render_pass.set_vertex_buffer(0, self.vertex_buffer.slice(..));
render_pass.set_index_buffer(self.index_buffer.slice(..), wgpu::IndexFormat::Uint16);
render_pass.draw_indexed(0..self.num_indices, 0, 0..1);
```

- `set_pipeline` must come first: the pipeline defines which slots and attribute layouts
  the following calls are validated against.
- `set_vertex_buffer(0, …)` fills slot 0, the one described by `buffers[0]`. The second
  argument is a slice, so you can draw a sub-range of a larger buffer by using
  `slice(start..end)` instead of `slice(..)`.
- `set_index_buffer(…, IndexFormat::Uint16)` names the element type of the index buffer.
  It must match how the data was written. Passing `Uint32` for `u16` data reads two
  indices as one and produces nonsense or a validation error.
- `draw_indexed(0..self.num_indices, 0, 0..1)` — first the range of indices to consume,
  then the `base_vertex` added to every index (`0`, so indices address the buffer
  directly), then the range of instances (`0..1`, one instance).
- `draw` is the wrong call here. It ignores the index buffer entirely; using it with this
  state would draw vertices 0, 1, 2 of the vertex buffer and no more.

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

You should see a solid magenta pentagon on the chapter 2 clear color. If you still see a
triangle, the draw call is still `draw(0..3, 0..1)` or the index buffer is not bound.

Common failures:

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

- The buffer code is unchanged on the web. `bytemuck`, `create_buffer_init` and index
  buffers all work under WebGL2.
- The surrounding code differs only in the usual `#[cfg(target_arch = "wasm32")]` places:
  the `GL` backend, `Limits::downlevel_webgl2_defaults()`, the canvas window, and the
  `EventLoopProxy` hand-off of `State`. See chapter 1's appendix for that machinery.
- `u32` indices require an extension in WebGL2; wgpu enables it when available, but `u16`
  is the portable choice for small meshes.

## Exercises

1. Turn the pentagon into a square: four vertices, two triangles, six indices
   (`0,1,2, 0,2,3`). Six `u16`s are twelve bytes, so no padding element is needed. Check
   the winding with back-face culling still on.
2. Switch `INDICES` to `&[u32]` and the draw call to `IndexFormat::Uint32`. What happens to
   the alignment problem, and to the padding element?
3. Draw two separate triangles from one vertex buffer using indices, with a gap between
   them. Then try the same with two `draw` calls and no index buffer; which is clearer, and
   which uses less vertex data?
4. Set every vertex color to `[0.5, 0.5, 0.5]`, predict the sRGB hex value, then check it
   with a color picker.

## What's next

The pentagon is still a flat, untextured shape with a color baked into its vertices. The
next chapter introduces textures, samplers and bind groups: how image data reaches the GPU,
how a shader samples it, and why an sRGB texture fixes the color-space detour from 4.6 for
free.

---

[← Previous: The Pipeline](03-pipeline.md) · [Next: Textures and Bind Groups →](05-textures.md)
