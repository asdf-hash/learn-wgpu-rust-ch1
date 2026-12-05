# Instancing

**Code:** [upstream crate](https://github.com/sotrh/learn-wgpu/tree/master/code/beginner/tutorial7-instancing) · **Upstream chapter:** [Instancing](https://sotrh.github.io/learn-wgpu/beginner/tutorial7-instancing/)

## What this chapter adds

One tree becomes a 10×10 grid of 100, all in a single draw call. Instancing runs the same
vertex and index data per copy, with a second buffer supplying a model matrix for each
instance. You add a second vertex buffer with a different step mode, pack a matrix across
four attribute locations, and pass the instance count to `draw_indexed`.

## Before you start

- `State` owns the device, queue, pipeline, buffers and bind groups (chapters 2–6).
- The vertex buffer holds `Vertex { position, tex_coords }`; its layout comes from
  `Vertex::desc()` (chapters 3–4).
- The index buffer and `num_indices` drive `draw_indexed` (chapter 4).
- Texture group 0, camera group 1; the vertex shader already multiplies by
  `camera.view_proj` (chapters 5–6).
- `render()` matches on `CurrentSurfaceTexture` and ends with `queue.present(output)`.
  Unchanged here.

## 7. Theory

### 7.1 Why not just draw the tree a hundred times?

A loop that updates the camera uniform per tree gives the right image and a bad shape.
Every draw call costs validation, encoding and scheduling; per-instance uniform updates add
a `write_buffer` per tree per frame or dynamic offsets, and force the driver to track when
the buffer is safe to overwrite.

Instancing removes the loop: geometry and per-instance data are uploaded once, and one
command says "run this 100 times, advancing the instance stream". The saving is on the CPU
and driver; the GPU still shades every vertex and fragment.

### 7.2 What an instance is

`draw_indexed` takes:

```
draw_indexed(indices: Range<u32>, base_vertex: i32, instances: Range<u32>)
```

`instances` is a range, like `indices`, so you can draw a subset. `0..1` and `1..2` both
draw one instance; the shader sees a different instance index.

Conceptually:

```
draw_indexed(0..num_indices, 0, 0..100)

for instance in 0..100:
    for each index in 0..num_indices:
        run vs_main(vertex_data[index], instance_data[instance])
    rasterize the triangles
```

Same vertices, indices and pipeline; only the per-instance input changes.

### 7.3 Two streams with different step rates

wgpu can bind several vertex buffers, each with its own step mode:

```
vertex buffer 0   stride 20 bytes   step_mode: Vertex
  [ pos | uv ][ pos | uv ][ pos | uv ] ...

vertex buffer 1   stride 64 bytes   step_mode: Instance
  [ model matrix ][ model matrix ][ model matrix ] ...
```

- `VertexStepMode::Vertex` advances one element **per vertex**: positions, UVs, normals.
- `VertexStepMode::Instance` advances **per instance** and stays put across its vertices:
  whole-object data.

Each buffer has an `array_stride` and attributes with an `offset`, a `shader_location` and a
format. The shader links by `shader_location`; the buffer index only matters when you call
`set_vertex_buffer`.

![A per-vertex stream and a per-instance stream both feeding the vertex shader in one instanced draw call.](../assets/diagrams/ch7-instancing.svg){ .diagram }

<span class="figure-caption">Two buffers advance at different rates inside a single draw call.</span>

### 7.4 A matrix does not fit in one attribute

An attribute is at most four 32-bit components. A 4×4 `f32` matrix is sixteen floats, so it
becomes four attributes:

| Attribute | Offset | Format | Location |
|---|---|---|---|
| column 0 | 0 | `Float32x4` | 5 |
| column 1 | 16 | `Float32x4` | 6 |
| column 2 | 32 | `Float32x4` | 7 |
| column 3 | 48 | `Float32x4` | 8 |

Stride 64 bytes. Locations 5–8 because the vertex struct owns 0 and 1 and later chapters add
2–4.

The four slots are **columns**: cgmath stores column-major, WGSL builds a `mat4x4` from
columns. Swap them and the trees shear instead of rotate.

### 7.5 Building a hundred transforms on the CPU

Per tree you need a position and a rotation. You can store the finished matrix, or store the
values and convert at upload. This chapter converts, so the scene stays editable.

The grid is 10×10, `0..10` in x and z. Subtracting 5 straddles the origin; the midpoint is
4.5, so the grid sits half a cell off — invisible, and it keeps the constant a multiple of
the row count.

Each tree rotates 45° about the axis from the origin to its position, which reads as a
radial pattern. The tree at the origin has a zero direction: it cannot be normalized and
would collapse the model, so it gets an explicit zero rotation.

### 7.6 The other way to do it: `instance_index`

WGSL exposes `@builtin(instance_index)`, a `u32` identifying the instance, so the shader can
index a storage buffer of per-instance data:

```
instance_data[instance_index].model
```

That fits large or dynamic data shared by several shaders. It costs a bind group entry and a
storage buffer, and the shader does the indexing. The attribute approach needs no bind
group, works on WebGL2, and is limited by the 16-location budget; exercise 2 converts it.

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

- `NUM_INSTANCES_PER_ROW` — 10 × 10 = 100 instances. `const`, not `let`: compile-time, and
  usable in other const expressions.
- `INSTANCE_DISPLACEMENT` — subtracted from each coordinate to center the grid. Derived from
  the row count, so changing it keeps the grid centered.
- `as f32` — Rust has no implicit numeric conversions.
- `y: 0.0` — a flat plane, which is what the chapter 6 camera looks at.

> **Rust for C++ — `const`.** Closer to `constexpr` than to `const`: inlined at each use, no
> address unless you ask. `static` is the global-like storage you rarely want.

### 7.8 The CPU-side instance

```rust
struct Instance {
    position: cgmath::Vector3<f32>,
    rotation: cgmath::Quaternion<f32>,
}
```

- Two fields, no matrix: `position` is where, `rotation` is how it is turned.
- `Quaternion` — composes cleanly; WGSL has no quaternion type, so this never reaches the
  GPU.
- No `#[repr(C)]` and no `bytemuck`: `Instance` is never uploaded, so its layout does not
  matter.

### 7.9 The GPU-side instance

```rust
#[repr(C)]
#[derive(Copy, Clone, bytemuck::Pod, bytemuck::Zeroable)]
struct InstanceRaw {
    model: [[f32; 4]; 4],
}
```

- `#[repr(C)]` — C layout; otherwise Rust may reorder or pad fields and the offsets you hand
  the GPU would not match. The same rule as passing a struct across FFI.
- `Pod` — plain old data: no padding, every bit pattern valid. It is what makes
  `cast_slice` legal, checked at compile time.
- `Zeroable` — zeroed bytes are a valid value; needed for initialization and by `Pod`.
- `Copy, Clone` — `Pod` requires `Copy`; assignment duplicates bytes like a trivially
  copyable C++ struct.
- `model: [[f32; 4]; 4]` — 16 floats, 64 bytes, four consecutive columns.

> **Rust for C++ — `derive`.** Generates trait impls. `Copy` is the copy constructor
> assignment uses, `Clone` the explicit `.clone()`. `Pod` has no C++ equivalent: proof that
> reinterpreting the bytes is sound, where C++ would just `reinterpret_cast`.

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

- `to_raw(&self) -> InstanceRaw` — shared borrow in, owned GPU-ready value out.
- `from_translation * from(rotation)` — the right-hand matrix applies first: rotate, then
  translate. Reversed, each tree orbits the world origin.
- `.into()` — cgmath's `From` converts to `[[f32; 4]; 4]`; the field type supplies the
  target.
- `InstanceRaw { model: ... }` — the field name is needed because the value is an
  expression, not a variable called `model`.

> **Rust for C++ — `From`/`Into`.** Lossless conversions: `impl From<A> for B` gives
> `B::from(a)` and `a.into()`. Like a non-explicit converting constructor, but visible as
> `.into()` at the call site.

### 7.11 Describing the instance buffer

The layout mirrors `Vertex::desc()`:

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

- `desc()` — an associated function; it describes the type, not an instance.
- `VertexBufferLayout<'static>` — the attribute slice must live for the program. A literal
  `&[...]` is promoted to `'static`, so this is free.
- `use std::mem;` — a function-local import; imports are scoped items.
- `array_stride: size_of::<InstanceRaw>()` — 64 bytes, computed from the type, so it cannot
  drift.
- `step_mode: Instance` — advance once per instance, not per vertex.

Four attributes, one per column:

```rust
attributes: &[
    wgpu::VertexAttribute { offset: 0, shader_location: 5, format: wgpu::VertexFormat::Float32x4 },
    wgpu::VertexAttribute { offset: 16, shader_location: 6, format: wgpu::VertexFormat::Float32x4 },
    wgpu::VertexAttribute { offset: 32, shader_location: 7, format: wgpu::VertexFormat::Float32x4 },
    wgpu::VertexAttribute { offset: 48, shader_location: 8, format: wgpu::VertexFormat::Float32x4 },
],
```

- `offset` — where the attribute starts inside one 64-byte element. Upstream writes
  `mem::size_of::<[f32; 4]>()` multiples; the values are the same.
- `shader_location` — the `@location` the shader reads; validated at pipeline creation.
- `format: Float32x4` — one matrix column.

### 7.12 Registering the second stream

```rust
vertex: wgpu::VertexState {
    module: &shader,
    entry_point: Some("vs_main"),
    buffers: &[Some(Vertex::desc()), Some(InstanceRaw::desc())],
    compilation_options: Default::default(),
},
```

- `buffers` — one entry per slot, in order: slot 0 per-vertex, slot 1 per-instance.
- `Some(...)` — the field is `&[Option<VertexBufferLayout>]`; every bound slot must be
  `Some`, and the count must cover the highest slot you bind.
- The pipeline compiles the shader against these layouts. A missing `@location(5)` fails
  creation with an error naming the location, not a blank screen.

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

- `0..NUM_INSTANCES_PER_ROW` — 0 to 9. `flat_map` runs the inner range per `z` and flattens
  to 100 row-major items.
- `.map(move |x| ...)` — `move` takes ownership of the copied `z`; borrowing it would not
  outlive the outer closure.
- `Vector3 { x, y, z }` — struct literal; `- INSTANCE_DISPLACEMENT` uses cgmath's `Sub`.
- `position.is_zero()` — the guard from 7.5: a zero direction cannot be normalized.
- `unit_z()` with `Deg(0.0)` — identity rotation; the axis is irrelevant at zero angle.
- `normalize()` and `Deg(45.0)` — 45° about the radial direction.
- `collect::<Vec<_>>()` — runs the lazy iterator into a `Vec<Instance>`.

> **Rust for C++ — iterators.** `flat_map` + `map` + `collect` is a nested `for` loop
> building a `vector`; `|x| ...` is a lambda and `move` is capture-by-value.

### 7.14 Uploading the instance data

```rust
let instance_data = instances.iter().map(Instance::to_raw).collect::<Vec<_>>();
let instance_buffer = device.create_buffer_init(&wgpu::util::BufferInitDescriptor {
    label: Some("Instance Buffer"),
    contents: bytemuck::cast_slice(&instance_data),
    usage: wgpu::BufferUsages::VERTEX,
});
```

- `iter().map(Instance::to_raw)` — `to_raw` is passed as a function, matching the `&self`
  that `iter()` yields.
- `collect::<Vec<_>>()` — 100 values, 6,400 bytes.
- `cast_slice` — reinterprets structs as bytes; the operation `Pod` exists to make safe.
- `usage: VERTEX` — read by the vertex stage. No `COPY_DST`, because this buffer never
  changes; the exercise adds it.
- `create_buffer_init` — allocates and uploads in one call, via `DeviceExt`.

### 7.15 Keeping both halves in `State`

```rust
pub struct State {
    // ...
    instances: Vec<Instance>,
    instance_buffer: wgpu::Buffer,
}
```

- `instances` — the CPU-side source: edit the scene, know the count.
- `instance_buffer` — the GPU copy. Buffers are not CPU-readable, so this is not a
  duplicate you can skip.
- Both go into `Ok(Self { ... })` in field order.

If the `Vec` grows, the buffer does not: recreate it, or over-allocate. Otherwise the new
instance is never uploaded and the draw count runs past the data.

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

- `set_vertex_buffer(0, ...)` — slot 0, the per-vertex buffer.
- `set_vertex_buffer(1, ...)` — slot 1, the per-instance buffer. Slots are only arguments;
  the shader sees locations.
- `.slice(..)` — the whole buffer; `0..1024` would bind part.
- `draw_indexed(0..num_indices, 0, 0..len)` — all indices, base vertex 0, one instance per
  element. `as _` infers the `u32` conversion.
- Ordering: pipeline and buffers before the draw. Binding slot 1 before slot 0 is equally
  valid.

### 7.17 The shader input

```wgsl
struct InstanceInput {
    @location(5) model_matrix_0: vec4<f32>,
    @location(6) model_matrix_1: vec4<f32>,
    @location(7) model_matrix_2: vec4<f32>,
    @location(8) model_matrix_3: vec4<f32>,
};
```

- Four `vec4` inputs, one per attribute. Names are local; locations are the contract.
- They are the matrix **columns**, which is why the struct and the description line up
  one-to-one.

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

- `model: VertexInput` — the per-vertex struct from chapter 3, unchanged.
- `instance: InstanceInput` — the second stream. WGSL links by `@location`, so parameter
  order does not matter.
- `mat4x4<f32>(...)` — reassembles the columns, as 7.4 warned.
- `view_proj * model_matrix * position` — right-associative: model space first, then clip
  space. Reversed, the grid slides around as you turn the camera.
- `vec4(position, 1.0)` — homogeneous point (`w = 1`), not a direction.

> **Rust for C++ — matrix order.** Both overload `*`, but WGSL is column-vector like
> GLSL/GLM: `M * v`. From an `mul(v, M)` background, the order looks reversed.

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

The instance stream holds one 64-byte element across a tree's vertices, then advances. One
buffer, a different step rate, and the instance count in the draw call.

## Run it

```sh
cargo run
```

You should see 100 trees in a 10×10 grid, each rotated 45° about its own radial axis.
`WASD`/arrows move the camera; `Esc` quits.

`CameraController::handle_key` records `Space` and `ShiftLeft`, but this chapter's
`update_camera` never applies them, so they do nothing. Vertical movement is a two-line
fix.

| Symptom | Cause |
|---|---|
| Nothing renders, validation error about `@location(5)` | `InstanceRaw::desc()` is not in `vertex.buffers`, or the locations disagree. |
| One tree at the origin | `set_vertex_buffer(1, ...)` is missing, or the instance count is `0..1`. |
| Trees are sheared or mirrored | Columns and rows mixed up: the four attributes are columns. |
| Trees all overlap at the origin | `INSTANCE_DISPLACEMENT` is not subtracted, or the model matrix is identity. |
| Only some trees disappear after adding more | The instance buffer was not recreated after the `Vec` grew. |

## Web notes

Nothing here is behind `#[cfg]`; only the scaffolding from earlier chapters differs:

- `Backends::GL` and `Limits::downlevel_webgl2_defaults()`: WebGL2 is the portable browser
  path.
- `State::new` is spawned with `wasm_bindgen_futures::spawn_local` and delivered through an
  `EventLoopProxy`.
- The canvas arrives via `WindowAttributesExtWebSys::with_canvas`.
- Six attributes total, well inside the guaranteed 16.

## Exercises

1. **Scale per instance.** Add `scale: f32` to `Instance` and multiply
   `Matrix4::from_scale(scale)` into the model matrix. Which side of the rotation should it
   go on?
2. **Use `instance_index` instead.** Drop the four attributes and the second buffer, upload
   the matrices to a storage buffer, and read `instance_data[instance_index].model` with
   `@builtin(instance_index)`. What changes in the pipeline layout and bind group?
3. **Draw a subset.** Draw `0..len/2`, then `50..100`. Compare the second case with the
   `instance_index` values the shader receives in exercise 2.
4. **Make them move.** Upstream's challenge, solved in `challenge.rs`: add
   `BufferUsages::COPY_DST`, rotate each `instance.rotation` in `update()`, rebuild the
   `Vec<InstanceRaw>`, and upload with `queue.write_buffer`. 6.4 KB per frame, against 100
   draw calls.

## What's next

Trees are drawn in submission order with no depth test, so a nearer tree does not reliably
cover a farther one. Chapter 8 adds a depth texture, depth-stencil state, and the depth
attachment.

---

[← Previous: Uniform Buffers and a 3D Camera](06-uniforms.md) · [Next: The Depth Buffer →](08-depth.md)
