# Instancing

**Code:** [upstream crate](https://github.com/sotrh/learn-wgpu/tree/master/code/beginner/tutorial7-instancing) · **Upstream chapter:** [Instancing](https://sotrh.github.io/learn-wgpu/beginner/tutorial7-instancing/)

## What this chapter adds

Your scene is one tree at the origin. This chapter turns it into a 10×10 grid of trees —
one hundred objects with different positions and rotations — while keeping a single draw
call. The new idea is **instancing**: the GPU runs the same vertex and index data many
times, and an extra buffer supplies a different model matrix for each copy.

You will add a second vertex buffer, give it a different *step mode*, pack a 4×4 matrix
across four attribute locations, pass the instance count to `draw_indexed`, and read the
per-instance data in the vertex shader.

## Before you start

- `State` owns the `device`, `queue`, surface configuration, pipeline, buffers and bind
  groups (chapters 2–6).
- The vertex buffer holds `Vertex { position, tex_coords }` and its layout comes from
  `Vertex::desc()` (chapters 3–4).
- The index buffer and `num_indices` drive `draw_indexed` (chapter 4).
- The texture bind group is at group 0, the camera uniform at group 1, and the vertex
  shader already multiplies by `camera.view_proj` (chapters 5–6).
- `render()` in wgpu 31 matches on `wgpu::CurrentSurfaceTexture` and ends with
  `queue.present(output)` rather than `output.present()`. That is unchanged here.

## 7. Theory

### 7.1 Why not just draw the tree a hundred times?

The obvious approach is a loop: set the camera uniform to instance 0's matrix, draw, update
the uniform, draw, and so on. It produces the right image and is a bad shape for the GPU.

Every draw call has a CPU cost — validation, command encoding, and a submission the driver
has to schedule. More importantly, per-instance uniform updates mean either one
`write_buffer` per tree per frame, or a uniform buffer with dynamic offsets. That is a
hundred small CPU→GPU transfers to move data the GPU could have read directly, and each
one forces the driver to be careful about when the buffer is safe to overwrite.

Instancing removes the loop. The vertex data is uploaded once, the per-instance data is
uploaded once, and one command says "run this geometry 100 times, advancing the instance
stream each time".

The saving is on the CPU and driver side. The GPU still shades 100 trees' worth of
vertices and fragments; instancing does not make rasterization free.

### 7.2 What an instance is

`draw_indexed` takes three arguments in wgpu:

```
draw_indexed(indices: Range<u32>, base_vertex: i32, instances: Range<u32>)
```

`instances` is a **range**, not a count, for the same reason `indices` is: you may want to
draw only part of your instance data — everything on screen, or a debug subset. `0..1` and
`1..2` both draw one instance; the difference is which instance index the shader sees.

Conceptually, the draw becomes:

```
draw_indexed(0..num_indices, 0, 0..100)

for instance in 0..100:
    for each index in 0..num_indices:
        run vs_main(vertex_data[index], instance_data[instance])
    rasterize the triangles
```

Same vertices, same indices, same pipeline. Only the per-instance input changes between
iterations.

### 7.3 Two streams with different step rates

A vertex shader input does not have to come from the vertex buffer. wgpu lets you bind
several vertex buffers, each with its own **step mode**:

```
vertex buffer 0   stride 20 bytes   step_mode: Vertex
  [ pos | uv ][ pos | uv ][ pos | uv ] ...

vertex buffer 1   stride 64 bytes   step_mode: Instance
  [ model matrix ][ model matrix ][ model matrix ] ...
```

- `VertexStepMode::Vertex` advances one element **per vertex**. Use it for position, UVs,
  normals.
- `VertexStepMode::Instance` advances one element **per instance**, and stays put for all
  the vertices of that instance. Use it for anything that describes the whole object.

Each buffer has an `array_stride` (how far to jump between elements) and a list of
attributes with an `offset` inside the element, a `shader_location`, and a format. The
shader never learns which buffer an attribute came from: WebGPU links inputs by
`shader_location`, and the buffer index only matters when you call `set_vertex_buffer`.

![A per-vertex stream and a per-instance stream both feeding the vertex shader in one instanced draw call.](../assets/diagrams/ch7-instancing.svg){ .diagram }

<span class="figure-caption">Two buffers advance at different rates inside a single draw call.</span>

### 7.4 A matrix does not fit in one attribute

A vertex attribute is at most four 32-bit components (`Float32x4`). A 4×4 `f32` matrix is
sixteen floats, so it is described as four attributes:

| Attribute | Offset | Format | Location |
|---|---|---|---|
| column 0 | 0 | `Float32x4` | 5 |
| column 1 | 16 | `Float32x4` | 6 |
| column 2 | 32 | `Float32x4` | 7 |
| column 3 | 48 | `Float32x4` | 8 |

The stride is 64 bytes. Locations 5–8 are used because the vertex struct currently owns 0
and 1, and later chapters add 2, 3 and 4. Starting the instance attributes at 5 leaves that
space free.

The four slots are **columns**, not rows: cgmath stores matrices column-major, WGSL
constructs a `mat4x4` from columns, and the shader reassembles them in the same order. Get
this backwards and the trees shear instead of rotate, which is a useful symptom to
recognize.

### 7.5 Building a hundred transforms on the CPU

You need, per tree, a position and a rotation. Two options:

- Store the finished 4×4 matrix on the CPU. Simple to upload, awkward to edit later.
- Store the semantic values (position, rotation) and convert to a matrix right before
  uploading. Easier to animate, and what this chapter does.

The grid is 10×10, with coordinates `0..10` in x and z. Subtracting 5 from each axis
moves the grid so it straddles the origin instead of putting its corner there. The exact
midpoint of the ten cells is 4.5, so the result is offset by half a cell; that is invisible
in the scene and keeps the constant a clean multiple of the row count.

Each tree is rotated 45° around the axis that points from the origin to its position, so
the copies are spun differently depending on where they sit; the grid reads as a radial
pattern instead of 100 identical trees. The tree at the origin is a special case: its
direction vector is zero, it cannot be normalized, and the resulting quaternion can scale
the model to nothing. It gets an explicit zero rotation.

### 7.6 The other way to do it: `instance_index`

Instancing does not require vertex attributes. WGSL exposes
`@builtin(instance_index)`, a `u32` identifying which instance the vertex belongs to. The
shader can use it to index a read-only storage buffer (or a uniform array) of per-instance
data:

```
instance_data[instance_index].model
```

That approach is a better fit when the per-instance data is large or variable, when several
shaders share it, or when the number of instances is dynamic. It costs a bind group entry
and a storage buffer, and it needs the shader to do the indexing.

The attribute approach used here needs no bind group, works on every backend including
WebGL2, and is limited by the vertex attribute budget (16 locations in WebGPU core, of
which this chapter uses 4). The exercise at the end converts the chapter to
`instance_index` if you want to compare.

## The code, in order

### 7.7 The grid constants

```rust
const NUM_INSTANCES_PER_ROW: u32 = 10;
const INSTANCE_DISPLACEMENT: cgmath::Vector3<f32> = cgmath::Vector3::new(
    NUM_INSTANCES_PER_ROW as f32 * 0.5,
    0.0,
    NUM_INSTANCES_PER_ROW as f32 * 0.5,
);
```

- `NUM_INSTANCES_PER_ROW` — the grid is `10 × 10 = 100` instances. It is a `const`, not a
  `let`: it is part of the program, evaluated at compile time, and usable in other `const`
  expressions.
- `INSTANCE_DISPLACEMENT` — the vector subtracted from each grid coordinate to center the
  grid. `10 as f32 * 0.5` is `5.0`, but writing it in terms of the constant means changing
  the row count keeps the grid centered.
- `as f32` — Rust has no implicit numeric conversions, so the `u32` is cast explicitly.
- `y: 0.0` — the trees sit on a flat plane, which is what the camera in chapter 6 is
  looking at.

> **Rust for C++ — `const`.** A Rust `const` is closer to `constexpr` than to
> `const`: it is inlined at every use and has no address unless you ask for one. `static`
> is the mutable-global-like storage you rarely want. Const evaluation is limited but this
> expression (a cast, a multiply, a struct literal) qualifies.

### 7.8 The CPU-side instance

```rust
struct Instance {
    position: cgmath::Vector3<f32>,
    rotation: cgmath::Quaternion<f32>,
}
```

- Two fields, no matrix: `position` is where the tree is, `rotation` is how it is turned.
- `cgmath::Quaternion` — a rotation representation that composes cleanly and is cheap to
  combine. WGSL has no quaternion type, which is exactly why this struct never goes to the
  GPU; it is converted first.
- No `#[repr(C)]` and no `bytemuck` derive: `Instance` is never uploaded, so its memory
  layout does not matter. This is a deliberate split from the type below.

### 7.9 The GPU-side instance

```rust
#[repr(C)]
#[derive(Copy, Clone, bytemuck::Pod, bytemuck::Zeroable)]
struct InstanceRaw {
    model: [[f32; 4]; 4],
}
```

- `#[repr(C)]` — use the C struct layout. Without it, Rust may reorder or pad fields, and
  the byte offsets you hand to the GPU would not match. This is the same requirement as
  passing a struct across an FFI boundary in C++.
- `bytemuck::Pod` — "plain old data": the type is a bag of bytes with no padding and every
  bit pattern is valid. It is what makes `bytemuck::cast_slice` legal, and it is checked at
  compile time.
- `bytemuck::Zeroable` — a zeroed bit pattern is a valid value; needed for buffer
  initialization and for `Pod`.
- `Copy, Clone` — `bytemuck::Pod` requires `Copy`, and `Copy` means assignment duplicates
  the bytes instead of moving them, exactly like a trivially copyable C++ struct.
- `model: [[f32; 4]; 4]` — 16 floats, 64 bytes, laid out as four consecutive `vec4`s, one
  per matrix column. That matches the four vertex attributes described in 7.4.

> **Rust for C++ — `derive`.** `#[derive(...)]` asks the compiler to generate trait
> implementations. `Copy` is the copy constructor that assignment uses implicitly;
> `Clone` is the explicit `.clone()`. `Pod` is not a C++ concept: it is bytemuck's proof
> that reinterpret-casting this type to bytes is sound, which C++ would let you do with
> `reinterpret_cast` and no check at all.

### 7.10 From position and rotation to a matrix

```rust
impl Instance {
    fn to_raw(&self) -> InstanceRaw {
        InstanceRaw {
            model: (cgmath::Matrix4::from_translation(self.position)
                * cgmath::Matrix4::from(self.rotation))
            .into(),
        }
    }
}
```

- `fn to_raw(&self) -> InstanceRaw` — takes the instance by shared reference and returns an
  owned, GPU-ready value. It does not mutate anything.
- `Matrix4::from_translation(...) * Matrix4::from(rotation)` — matrix product. Applied to a
  point, the right-hand matrix runs first, so the model is rotated and then translated. The
  reverse order would orbit each tree around the world origin.
- `.into()` — converts `cgmath::Matrix4<f32>` into `[[f32; 4]; 4]` using cgmath's `From`
  implementation. The target type is known from the field, so no annotation is needed.
- `InstanceRaw { model: ... }` — struct literal; the field name is required here because
  the value is a conversion expression, not a variable called `model`.

> **Rust for C++ — `From`/`Into`.** A pair of traits for lossless conversions:
> `impl From<A> for B` gives you `B::from(a)` and `a.into()`. The idiomatic direction is
> `From`; `Into` comes for free. It is like a non-explicit converting constructor, except
> the conversion is visible at the call site as `.into()`.

### 7.11 Describing the instance buffer

The layout is one function on the type, mirroring `Vertex::desc()`:

```rust
impl InstanceRaw {
    fn desc() -> wgpu::VertexBufferLayout<'static> {
        use std::mem;
        wgpu::VertexBufferLayout {
            array_stride: mem::size_of::<InstanceRaw>() as wgpu::BufferAddress,
            step_mode: wgpu::VertexStepMode::Instance,
            attributes: &[ /* four entries, below */ ],
        }
    }
}
```

- `fn desc()` — an associated function, no `self`: it describes the type, not an instance.
- `wgpu::VertexBufferLayout<'static>` — the lifetime says the attribute slice must live for
  the program's duration. A literal `&[...]` is promoted to `'static`, so this is free in
  practice.
- `use std::mem;` — a function-local `use`. Imports are scoped like any other item, and
  keeping `mem` next to its only use is fine.
- `array_stride: mem::size_of::<InstanceRaw>() as wgpu::BufferAddress` — 64 bytes. This is
  `sizeof`, except it is a compile-time constant and cannot be wrong for the type.
- `step_mode: wgpu::VertexStepMode::Instance` — the single most important line: advance
  this stream once per instance, not once per vertex.

The four attributes, one per matrix column:

```rust
attributes: &[
    wgpu::VertexAttribute { offset: 0, shader_location: 5, format: wgpu::VertexFormat::Float32x4 },
    wgpu::VertexAttribute { offset: 16, shader_location: 6, format: wgpu::VertexFormat::Float32x4 },
    wgpu::VertexAttribute { offset: 32, shader_location: 7, format: wgpu::VertexFormat::Float32x4 },
    wgpu::VertexAttribute { offset: 48, shader_location: 8, format: wgpu::VertexFormat::Float32x4 },
],
```

- `offset` — where this attribute starts inside one 64-byte element. The upstream code
  writes `mem::size_of::<[f32; 4]>()` and multiples of it instead of 16/32/48; the values
  are the same.
- `shader_location` — the `@location(...)` the shader will read. These must match the WGSL
  exactly; the pipeline validates it at creation.
- `format: Float32x4` — four `f32`s: one column of the matrix.

### 7.12 Registering the second stream

```rust
vertex: wgpu::VertexState {
    module: &shader,
    entry_point: Some("vs_main"),
    buffers: &[Some(Vertex::desc()), Some(InstanceRaw::desc())],
    compilation_options: Default::default(),
},
```

- `buffers` — one entry per vertex buffer slot, in binding order. Slot 0 is the per-vertex
  stream, slot 1 the per-instance stream.
- `Some(...)` — the field is `&[Option<VertexBufferLayout>]`, so an unused slot would be
  `None`. All slots you actually bind must be `Some`, and the number of layouts must match
  the highest slot you call `set_vertex_buffer` on.
- The pipeline compiles the vertex shader against these layouts. If the shader declares
  `@location(5)` and no layout provides it, pipeline creation fails with a validation error
  naming the location — not a blank screen.

### 7.13 Generating the grid

In `State::new`, after the camera setup:

```rust
let instances = (0..NUM_INSTANCES_PER_ROW)
    .flat_map(|z| {
        (0..NUM_INSTANCES_PER_ROW).map(move |x| {
            let position = cgmath::Vector3 { x: x as f32, y: 0.0, z: z as f32 }
                - INSTANCE_DISPLACEMENT;

            let rotation = if position.is_zero() {
                cgmath::Quaternion::from_axis_angle(
                    cgmath::Vector3::unit_z(),
                    cgmath::Deg(0.0),
                )
            } else {
                cgmath::Quaternion::from_axis_angle(position.normalize(), cgmath::Deg(45.0))
            };

            Instance { position, rotation }
        })
    })
    .collect::<Vec<_>>();
```

- `(0..NUM_INSTANCES_PER_ROW)` — a range, 0 to 9. `flat_map` runs the inner range for each
  `z` and flattens the result, so the output is 100 items in row-major order.
- `.map(move |x| ...)` — `move` lets the closure take ownership of the `z` it captured.
  `u32` is `Copy`, so this is a copy; without `move` the closure would borrow `z`, which
  cannot outlive the outer closure.
- `cgmath::Vector3 { x, y, z }` — a struct literal with all fields. `- INSTANCE_DISPLACEMENT`
  works because cgmath implements `Sub`, the Rust equivalent of `operator-`.
- `position.is_zero()` — a trait method from `cgmath::prelude::*`. It is exactly the guard
  discussed in 7.5: a zero direction cannot be normalized, and the resulting quaternion
  could collapse the model.
- `Vector3::unit_z()` with `Deg(0.0)` — an identity rotation. Any axis would do; a
  zero-angle rotation ignores it.
- `position.normalize()` and `Deg(45.0)` — rotate 45° about the outward radial direction.
- `.collect::<Vec<_>>()` — the iterator is lazy until here; `collect` says "build a
  `Vec<Instance>`", and `_` lets the element type come from the iterator.

> **Rust for C++ — iterators and closures.** `flat_map` + `map` + `collect` is a nested
> `for` loop that builds a `vector`. The closure syntax `|x| ...` is a lambda; `move` is
> the capture-by-value marker, roughly `[z](){}`. Iterators are values, so the chain could
> be passed to another function instead of consumed here.

### 7.14 Uploading the instance data

```rust
let instance_data = instances.iter().map(Instance::to_raw).collect::<Vec<_>>();
let instance_buffer = device.create_buffer_init(&wgpu::util::BufferInitDescriptor {
    label: Some("Instance Buffer"),
    contents: bytemuck::cast_slice(&instance_data),
    usage: wgpu::BufferUsages::VERTEX,
});
```

- `instances.iter().map(Instance::to_raw)` — `iter()` borrows each element; `to_raw` is
  passed as a function, not called, so it becomes the mapping function. It takes `&self`,
  which is exactly what `iter()` yields.
- `collect::<Vec<_>>()` — 100 `InstanceRaw` values, 6,400 bytes total.
- `bytemuck::cast_slice(&instance_data)` — reinterprets the slice of structs as a slice of
  bytes, which is what `contents` wants. This is the operation that `Pod` exists to make
  safe.
- `usage: BufferUsages::VERTEX` — the buffer is read by the vertex stage. There is no
  `COPY_DST` because this buffer is never updated after creation; the animated version in
  the exercises adds it.
- `create_buffer_init` — a helper from `wgpu::util` that allocates a buffer and uploads the
  contents in one call. It is imported via `use wgpu::util::DeviceExt;`.

### 7.15 Keeping both halves in `State`

```rust
pub struct State {
    // ...
    instances: Vec<Instance>,
    instance_buffer: wgpu::Buffer,
}
```

- `instances` — the CPU-side truth. You need it to change the scene and to know how many
  instances to draw.
- `instance_buffer` — the GPU copy. GPU buffers are not readable from the CPU, so this is
  not a duplicate you can skip: the `Vec` is the editable source, the buffer is the
  upload target.
- Both are added to the `Ok(Self { ... })` at the end of `new`, in the same order as the
  struct fields.

If you later push a new `Instance` into the `Vec`, the buffer does not grow. You have to
recreate it (or allocate it larger up front) or the new instance is not uploaded and the
count you pass to `draw_indexed` points past the data.

### 7.16 Binding the stream and drawing

```rust
render_pass.set_pipeline(&self.render_pipeline);
render_pass.set_bind_group(0, &self.diffuse_bind_group, &[]);
render_pass.set_bind_group(1, &self.camera_bind_group, &[]);
render_pass.set_vertex_buffer(0, self.vertex_buffer.slice(..));
render_pass.set_vertex_buffer(1, self.instance_buffer.slice(..));
render_pass.set_index_buffer(self.index_buffer.slice(..), wgpu::IndexFormat::Uint16);
render_pass.draw_indexed(0..self.num_indices, 0, 0..self.instances.len() as _);
```

- `set_vertex_buffer(0, ...)` — slot 0, the per-vertex buffer, as before.
- `set_vertex_buffer(1, ...)` — slot 1, the per-instance buffer. Slot numbers are just
  `set_vertex_buffer` arguments; the shader sees only locations.
- `.slice(..)` — the whole buffer as a slice. `..` is a full range; `0..1024` would bind
  part of it.
- `draw_indexed(0..self.num_indices, 0, 0..self.instances.len() as _)` — draw all indices,
  base vertex 0, and one instance per element of `instances`. `as _` infers the conversion
  to `u32` from the parameter type.
- Ordering matters only in that the pipeline and its buffers must be set before the draw
  call. Binding slot 1 before slot 0, as the challenge code does, is equally valid.

### 7.17 The shader input

```wgsl
struct InstanceInput {
    @location(5) model_matrix_0: vec4<f32>,
    @location(6) model_matrix_1: vec4<f32>,
    @location(7) model_matrix_2: vec4<f32>,
    @location(8) model_matrix_3: vec4<f32>,
};
```

- Four `vec4` inputs, one per attribute in 7.11. The names are local; the locations are the
  contract.
- They are the matrix **columns**. `mat4x4<f32>(c0, c1, c2, c3)` expects columns in this
  order, which is why the description and this struct line up one-to-one.

### 7.18 Applying the instance transform

```wgsl
@vertex
fn vs_main(
    model: VertexInput,
    instance: InstanceInput,
) -> VertexOutput {
    let model_matrix = mat4x4<f32>(
        instance.model_matrix_0,
        instance.model_matrix_1,
        instance.model_matrix_2,
        instance.model_matrix_3,
    );
    var out: VertexOutput;
    out.tex_coords = model.tex_coords;
    out.clip_position =
        camera.view_proj * model_matrix * vec4<f32>(model.position, 1.0);
    return out;
}
```

- `model: VertexInput` — the per-vertex struct from chapter 3, locations 0 and 1, unchanged.
- `instance: InstanceInput` — the second parameter is the second vertex stream. WGSL links
  each field by `@location`, so the order of the parameters does not matter; the locations
  do.
- `mat4x4<f32>(...)` — reassembles the four columns into the matrix. This is the operation
  7.4 warned about: columns, not rows.
- `camera.view_proj * model_matrix * vec4<f32>(model.position, 1.0)` — multiplication is
  right-associative: the position is first transformed into world space by `model_matrix`,
  then into clip space by `view_proj`. Doing it the other way round would apply a
  world-space transform in camera space, and the grid would slide around as you turn the
  camera.
- `vec4<f32>(model.position, 1.0)` — homogeneous position; `w = 1` means "point", not
  "direction".

> **Rust for C++ — operator overloading and WGSL.** Both languages let you write `a * b`
> for matrices (`cgmath` implements `Mul`, WGSL has built-in matrix math), but the
> convention differs from HLSL: WGSL uses column-vector math like GLSL and GLM, so `M * v`
> transforms a column vector. If you come from an `mul(v, M)` background, the order looks
> reversed.

## Putting it together

```
CPU (once, in State::new)
  grid loop  ──▶  Vec<Instance>            (position, rotation)
                     │ iter().map(to_raw)
                     ▼
                 Vec<InstanceRaw>          (100 × 64 bytes)
                     │ bytemuck::cast_slice
                     ▼
                 instance_buffer  ──────────────┐
                                                │
GPU (per frame)                                 │
  draw_indexed(0..num_indices, 0, 0..100)       │
     │                                          │
     ├─ slot 0: vertex_buffer  (step Vertex)    │ per vertex
     └─ slot 1: instance_buffer (step Instance) ┘ per instance
                     │
                     ▼
              vs_main(vertex, instance)
                     │  view_proj * model * position
                     ▼
              rasterizer ──▶ fs_main ──▶ surface
```

The per-instance stream stays on the same 64-byte element for all vertices of one tree, then
advances. That is the entire mechanism: one buffer, a different step rate, and the instance
count in the draw call.

## Run it

```sh
cargo run
```

You should see 100 copies of the tree texture laid out in a 10×10 grid, each rotated 45°
around its own radial axis. The camera still moves with `WASD`/arrows and `Esc` quits.

One detail: `CameraController::handle_key` records `Space` and `ShiftLeft`, but this
chapter's `update_camera` never applies those two flags, so pressing them does nothing.
Adding vertical movement is a two-line fix and a good warm-up before the exercises.

If the screen is wrong, the cause is usually one of these:

| Symptom | Cause |
|---|---|
| Nothing renders, validation error about `@location(5)` | `InstanceRaw::desc()` is not in `vertex.buffers`, or the location numbers disagree. |
| One tree at the origin | `set_vertex_buffer(1, ...)` is missing, or the instance count is `0..1`. |
| Trees are sheared or mirrored | Matrix columns/rows mixed up: the four attributes are columns. |
| Trees all overlap at the origin | `INSTANCE_DISPLACEMENT` is not subtracted, or the model matrix is identity. |
| Only some trees disappear after adding more | The instance buffer was not recreated after the `Vec` grew. |

## Web notes

The instancing code itself is portable; nothing in this chapter is behind `#[cfg]`. The
web build differs only in the scaffolding from earlier chapters:

- `Backends::GL` instead of `Backends::PRIMARY`, and `Limits::downlevel_webgl2_defaults()`,
  because WebGL2 is the portable path in the browser.
- `State::new` is spawned with `wasm_bindgen_futures::spawn_local` and delivered through an
  `EventLoopProxy`, since the browser cannot block on the future.
- The canvas is supplied with `WindowAttributesExtWebSys::with_canvas` instead of a
  winit-created window.
- The instance attributes count against the guaranteed limit of 16 vertex attributes
  (WebGPU core guarantees 16; WebGL2 implementations expose at least that). This chapter
  uses two per-vertex attributes and four per-instance attributes, well inside it.

## Exercises

1. **Scale per instance.** Add `scale: f32` to `Instance`, include it in `to_raw` as
   `Matrix4::from_scale(scale)` multiplied into the model matrix, and give each tree a
   different size. Which side of the rotation should the scale go on?
2. **Use `instance_index` instead.** Remove the four instance attributes and the second
   vertex buffer. Upload the matrices into a read-only storage buffer, bind it, and in the
   shader read `instance_data[instance_index].model` using
   `@builtin(instance_index) instance_index: u32`. What has to change in the pipeline
   layout and bind group?
3. **Draw a subset.** Change the instance range to `0..self.instances.len() as u32 / 2` and
   confirm that only half the grid is drawn. Then try `50..100`: the second half of the grid
   should appear, with the instance stream starting at element 50. If you did exercise 2,
   compare that with the `instance_index` values the shader receives.
4. **Make them move.** This is upstream's challenge, and it has a solution in
   `src/challenge.rs`. Add `BufferUsages::COPY_DST` to the instance buffer, rotate every
   `instance.rotation` by a small angle in `update()`, rebuild the `Vec<InstanceRaw>`, and
   upload it with `queue.write_buffer(&self.instance_buffer, 0, bytemuck::cast_slice(&data))`.
   At 100 instances that is 6.4 KB per frame; compare the cost of that upload with the cost
   of 100 draw calls.

## What's next

The trees are all drawn, but they are drawn in submission order with no depth test, so a
tree in front of another does not necessarily cover it. Chapter 8 adds a depth texture, a
depth-stencil state on the pipeline, and the attachment in the render pass that makes
overlap correct.

---

[← Previous: Uniform Buffers and a 3D Camera](06-uniforms.md) · [Next: The Depth Buffer →](08-depth.md)
