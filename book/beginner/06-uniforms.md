# Uniform Buffers and a 3D Camera

**Code:** [upstream crate](https://github.com/sotrh/learn-wgpu/tree/master/code/beginner/tutorial6-uniforms) · **Upstream chapter:** [Uniform buffers and a 3d camera](https://sotrh.github.io/learn-wgpu/beginner/tutorial6-uniforms/)

## What this chapter adds

Until now every vertex has been placed directly in clip space: the coordinates in the
vertex buffer are the coordinates the rasterizer sees. The pentagon looks flat because
you are staring straight down the z axis with no camera at all. This chapter introduces a
**camera**: a view matrix and a perspective projection matrix, combined into one
`view_proj` matrix and uploaded to the GPU in a **uniform buffer**. By the end you have a
pentagon textured with the tree image, viewed in perspective, that you can orbit with
WASD or the arrow keys and raise or lower with Space and Shift.

## Before you start

- `State` from chapter 2, with `surface`, `device`, `queue`, `config` and the
  `is_surface_configured` flag.
- The vertex and index buffers from chapter 4, drawn with `draw_indexed`.
- The texture bind group from chapter 5. It occupies **group 0** in the pipeline layout;
  the camera will be **group 1**.
- The WGSL vertex shader from chapter 3, which currently writes `model.position`
  straight into `@builtin(position)`.
- Key handling from chapter 1, which currently only exits on Escape.

## Theory

### 6.1 The scene was always three-dimensional

The vertex positions have had a `z` component since chapter 3. Nothing about the data
changed; what is missing is a transformation between the world and the screen. With no
matrix, the coordinates `[-0.5, 0.5]` in the buffer are already normalized device
coordinates, which is why the shape sits dead center and never gets smaller when it moves
away. A camera is a pair of matrices applied to every vertex before rasterization.

### 6.2 The spaces a vertex passes through

```
 model space        world space        view space         clip space         screen
 ┌──────────┐  model ┌─────────┐ view  ┌────────┐  proj  ┌─────────┐  ÷ w  ┌──────┐
 │ vertices │ ─────▶ │ scene   │ ────▶ │ camera │ ─────▶ │ [-1,1]³ │ ────▶ │ px   │
 └──────────┘        └─────────┘       └────────┘        └─────────┘       └──────┘
```

- **Model space** is what the vertex buffer stores.
- **World space** is where everything is placed in the scene. This chapter has no model
  matrix yet, so model space *is* world space.
- **View space** is the world seen from the camera, with the camera at the origin looking
  down its own `-z` axis.
- **Clip space** is a 4-component space. The GPU divides `x`, `y` and `z` by `w` to get
  normalized device coordinates, which is what produces perspective foreshortening.

The matrix you upload, `view_proj`, is `projection * view`: the view transform is applied
first, then the projection, because matrix multiplication composes right to left.

![Model, view and projection chain: model space, world space, view space, clip space, then normalized device coordinates.](../assets/diagrams/ch6-mvp.svg){ .diagram }

<span class="figure-caption">Four spaces, three matrices, one division by w.</span>

### 6.3 What each matrix does

| Matrix | Job | Effect if you omit it |
|---|---|---|
| **View** | Moves and rotates the world so the camera sits at the origin looking down `-z` | The camera is stuck at the origin; you can never look at the scene from elsewhere |
| **Projection** | Encodes the field of view and near/far planes into `w`, producing perspective | Everything stays flat; distant objects are the same size as near ones |
| **Model** | Places one object in the world | Not used yet; the vertices are already in world space |

`cgmath::Matrix4::look_at_rh(eye, target, up)` builds the view matrix for a right-handed
coordinate system: given where the camera is, what it looks at, and which way is up, it
produces the transform that puts the camera at the origin.

`cgmath::perspective(Deg(fovy), aspect, znear, zfar)` builds the projection. `fovy` is the
vertical field of view in degrees, `aspect` is `width / height`, and `znear`/`zfar` are
the distances between which geometry is visible. It writes the view-space depth into `w`,
which is what makes the later division by `w` shrink distant geometry.

### 6.4 Why there is a z remap matrix

OpenGL's normalized device coordinates put z in `[-1, 1]`. `wgpu`, following DirectX and
Metal, uses `[0, 1]`: near geometry has z = 0 and far geometry has z = 1. `cgmath` builds
OpenGL-style matrices, so a straight `projection * view` puts half of the depth range
outside the volume `wgpu` rasterizes into. The fix is a matrix that maps

```
z' = 0.5 * z + 0.5 * w          ->  z in [-w, w] becomes [0, w]
```

which is exactly what `OPENGL_TO_WGPU_MATRIX` below does. It leaves `x`, `y` and `w`
alone. Without it, geometry centered on the origin sits half inside the clip volume and
gets cut off.

### 6.5 What a uniform buffer is

There are three ways data reaches a shader, and they differ in how often the value
changes:

| Data | Mechanism | Changes |
|---|---|---|
| Per-vertex | Vertex buffer + `@location` | Once per vertex |
| Per-draw constants | **Uniform buffer** + `@group`/`@binding` | Once per draw call |
| Image data | Texture + sampler | Per texel, sampled per fragment |

A **uniform** is a value that is the same for every invocation of the shader in a draw.
The camera matrix is the classic example: every vertex is transformed by the same matrix.
Uniforms live in ordinary GPU buffers created with `BufferUsages::UNIFORM`, and the shader
reaches them through a bind group.

### 6.6 Uniform buffers have alignment rules

A uniform buffer is a raw block of bytes; the shader compiler decides where each field
lives inside it. WGSL's uniform address space imposes alignment:

- `mat4x4<f32>` has alignment 16 and size 64.
- `vec4<f32>` has alignment 16 and size 16.
- `vec3<f32>` has alignment 16 and **size 12** — it occupies 16 bytes in a uniform buffer
  because of the alignment. This is the classic trap when you start adding light
  positions next chapter.
- Arrays round their element stride up to the element alignment.

The Rust side must produce exactly the same bytes. That is what the `#[repr(C)]` attribute
and the `bytemuck::Pod` derive are for: field order is fixed, there is no hidden padding,
and every byte is initialized.

### 6.7 How the new matrix gets to the GPU every frame

The uniform buffer is allocated once with two usages: `UNIFORM` (so shaders can bind it)
and `COPY_DST` (so the CPU can write into it). Each frame you call
`queue.write_buffer(&buffer, 0, bytes)`. That schedules a copy on the queue timeline,
ordered with the command buffers you submit, so the draw sees the new values without any
explicit synchronization on your side.

There are other ways to update a buffer — mapping it with `map_write_async`, or writing
into a staging buffer and copying — but `write_buffer` is one call and handles the
staging for you.

### 6.8 The camera model

The camera here is described by three points and four numbers:

- `eye` — where the camera is.
- `target` — what it looks at.
- `up` — which direction is "up" for the camera.
- `aspect`, `fovy`, `znear`, `zfar` — the projection parameters.

Orbiting is done by moving `eye` around `target` while keeping the distance constant. That
is why the controller rescales the offset vector: it changes the *direction* from target
to eye without changing its *length*. Forward and backward movement is the exception: it
is allowed to change the distance, with a guard that stops the camera from crossing
through the target.

## The code, in order

The snippets come from the upstream chapter 6 `lib.rs` and `shader.wgsl`, with the
WebAssembly-only branches left out. `// ...` marks unchanged code.

### 6.9 The new dependency

```toml
[dependencies]
# other deps...
cgmath = "0.18"
```

- `cgmath` provides `Point3`, `Vector3`, `Matrix4`, `look_at_rh` and `perspective`. It is
  the math library the upstream tutorial uses; `glam` is a common alternative with a
  similar API.
- `bytemuck` is already a dependency from chapter 4; the uniform struct needs it too.
- `image` is already present from chapter 5; nothing about textures changes here.

### 6.10 The `Camera` struct

```rust
struct Camera {
    eye: cgmath::Point3<f32>,
    target: cgmath::Point3<f32>,
    up: cgmath::Vector3<f32>,
    aspect: f32,
    fovy: f32,
    znear: f32,
    zfar: f32,
}
```

- `eye` and `target` are `Point3`, not `Vector3`: points and directions are different
  types in `cgmath`, and subtracting two points yields a direction vector.
- `up` is a direction. `Vector3::unit_y()` is `(0, 1, 0)`.
- `aspect` is stored, not derived on the fly, because it has to be recomputed when the
  window is resized.
- `fovy` is in degrees, matching `cgmath::Deg` below.
- `znear` and `zfar` define the visible depth range. Anything closer than `znear` or
  farther than `zfar` is clipped.

### 6.11 The OpenGL-to-wgpu correction matrix

```rust
#[rustfmt::skip]
pub const OPENGL_TO_WGPU_MATRIX: cgmath::Matrix4<f32> = cgmath::Matrix4::from_cols(
    cgmath::Vector4::new(1.0, 0.0, 0.0, 0.0),
    cgmath::Vector4::new(0.0, 1.0, 0.0, 0.0),
    cgmath::Vector4::new(0.0, 0.0, 0.5, 0.0),
    cgmath::Vector4::new(0.0, 0.0, 0.5, 1.0),
);
```

- `from_cols` takes the four **columns** of the matrix, not the rows. This is the same
  column-major convention as GLSL and WGSL, so the matrix uploads without transposing.
- Columns 0 and 1 are identity: `x` and `y` are untouched.
- Column 2 is `(0, 0, 0.5, 0)` and column 3 is `(0, 0, 0.5, 1)`. Together they apply
  `z' = 0.5 * z + 0.5 * w` and leave `w` unchanged, which is the `[-1, 1]` to `[0, 1]`
  remap from 6.4.
- `#[rustfmt::skip]` stops `rustfmt` from exploding the matrix into one entry per line,
  which would hide its shape. It is an attribute, not a comment; it affects tooling only.
- `pub const` means this is a compile-time constant visible outside the module. A
  `Matrix4` built from constant columns can be evaluated at compile time here.

> **Rust for C++ — attributes.** `#[rustfmt::skip]`, `#[repr(C)]`, `#[derive(...)]` are
> attributes: metadata attached to the item that follows. They are not macros in the
> textual sense and they do not run at runtime. `#[repr(C)]` in particular is the same
> idea as a C `struct` layout guarantee: fields in declaration order, C alignment rules.

### 6.12 Building the view-projection matrix

```rust
impl Camera {
    fn build_view_projection_matrix(&self) -> cgmath::Matrix4<f32> {
        let view = cgmath::Matrix4::look_at_rh(self.eye, self.target, self.up);
        let proj = cgmath::perspective(cgmath::Deg(self.fovy), self.aspect, self.znear, self.zfar);
        proj * view
    }
}
```

- `look_at_rh` produces the world-to-view transform. The `_rh` suffix matters: it assumes
  a right-handed coordinate system, which is what `-z` forward means here.
- `cgmath::Deg(45.0)` wraps the number in a unit type, so the function cannot be called
  with radians by mistake. `cgmath::Rad` is the other unit.
- `proj * view` is the composition. Written this way, `view` is applied first. The
  multiplication order is not commutative, so this line is the whole MVP convention in one
  expression.
- The function returns by value. `Matrix4<f32>` is `Copy` in `cgmath`, so this is a
  64-byte copy, not a heap allocation.

> **Rust for C++ — no overloads, explicit units.** There is one `perspective` function;
> the angle type tells it which unit you mean. In C++ you would either take radians and
> document it, or overload on a tag type. Rust's newtype wrappers (`Deg`, `Rad`) are the
> idiom for "this `f32` is not that kind of `f32`".

### 6.13 The uniform struct

```rust
#[repr(C)]
#[derive(Debug, Copy, Clone, bytemuck::Pod, bytemuck::Zeroable)]
struct CameraUniform {
    view_proj: [[f32; 4]; 4],
}

impl CameraUniform {
    fn new() -> Self {
        use cgmath::SquareMatrix;
        Self {
            view_proj: cgmath::Matrix4::identity().into(),
        }
    }
```

- `#[repr(C)]` guarantees field order and padding, which the shader's layout has to match.
  Without it, Rust is free to reorder fields.
- `bytemuck::Pod` is a marker trait meaning "every bit pattern is valid and there is no
  padding". It is what makes `bytemuck::cast_slice` safe. `Zeroable` says an all-zero value
  is valid, which `Pod` implies but the crate asks for separately.
- `Copy` and `Clone` let the struct be passed to `cast_slice(&[camera_uniform])` without
  moving it out of `State`.
- `Debug` is not needed by `wgpu`; it costs nothing and makes logging the matrix possible.
- `[[f32; 4]; 4]` is a 4x4 array of `f32`: 16 floats, 64 bytes, no padding. That matches
  `mat4x4<f32>` exactly. `cgmath`'s `Matrix4` cannot be used directly because `bytemuck`
  cannot verify its layout.
- `use cgmath::SquareMatrix;` is inside the function because the `identity()` method comes
  from that trait, and Rust requires the trait to be in scope to call its methods.
- `.into()` converts `Matrix4<f32>` into `[[f32; 4]; 4]` through the `From` impl `cgmath`
  provides. The target type comes from the field, so no annotation is needed.

> **Rust for C++ — `Pod` is a compile-time guarantee.** `std::is_trivially_copyable` tells
> you a type *may* be memcpy'd; `bytemuck::Pod` is a bound the compiler enforces before
> `cast_slice` accepts the slice. You cannot implement it for a type with padding by
> accident, because the derive checks the fields.

> **Rust for C++ — `.into()`.** `Into`/`From` are the conversion traits. A type implements
> `From<Source>` and gets `Into<Target>` for free. It is like an explicit converting
> constructor, except the call site names neither type: the assignment target decides.
> Unlike C++, conversions are never implicit.

### 6.14 Updating the matrix from the camera

```rust
    fn update_view_proj(&mut self, camera: &Camera) {
        self.view_proj = (OPENGL_TO_WGPU_MATRIX * camera.build_view_projection_matrix()).into();
    }
```

- The multiplication order is `OPENGL_TO_WGPU * proj * view`. Since `build` already
  returns `proj * view`, the correction matrix goes on the left: it is applied last, in
  clip space, after the projection.
- `&mut self` because the field is overwritten; `&Camera` because the camera is only read.
  Two different borrows, no conflict.
- This is the only place the correction matrix is used, which keeps the `Camera` type
  itself free of `wgpu`-specific conventions.

### 6.15 Allocating the uniform buffer

```rust
let mut camera_uniform = CameraUniform::new();
camera_uniform.update_view_proj(&camera);

let camera_buffer = device.create_buffer_init(&wgpu::util::BufferInitDescriptor {
    label: Some("Camera Buffer"),
    contents: bytemuck::cast_slice(&[camera_uniform]),
    usage: wgpu::BufferUsages::UNIFORM | wgpu::BufferUsages::COPY_DST,
});
```

- `camera_uniform` is the CPU-side copy. It lives in `State` so the per-frame update does
  not rebuild the struct.
- `create_buffer_init` is from `wgpu::util::DeviceExt`; it allocates the buffer and
  uploads the initial contents in one call. The plain `create_buffer` would need a
  separate copy.
- `bytemuck::cast_slice(&[camera_uniform])` reinterprets the 64 bytes of the struct as
  `&[u8]`. The slice wrapper is needed because the function takes a slice, not a value.
- `UNIFORM` makes the buffer bindable as a uniform; `COPY_DST` makes it writable with
  `queue.write_buffer`. Without the second flag, the per-frame update is a validation
  error.
- **`BufferUsages` is a bitflags type**, so `|` combines flags. It is not an enum with one
  active variant; it is a set of bits.

### 6.16 The bind group layout

```rust
let camera_bind_group_layout =
    device.create_bind_group_layout(&wgpu::BindGroupLayoutDescriptor {
        entries: &[wgpu::BindGroupLayoutEntry {
            binding: 0,
            visibility: wgpu::ShaderStages::VERTEX,
            ty: wgpu::BindingType::Buffer {
                ty: wgpu::BufferBindingType::Uniform,
                has_dynamic_offset: false,
                min_binding_size: None,
            },
            count: None,
        }],
        label: Some("camera_bind_group_layout"),
    });
```

- `binding: 0` must match `@binding(0)` in the shader. The number is chosen by you; it
  only has to agree on both sides.
- `visibility: ShaderStages::VERTEX` because only the vertex shader reads the camera
  matrix. Declaring `VERTEX_FRAGMENT` would also work, but it is a promise you do not need
  to make. If a fragment shader later reads the binding without it being visible there,
  pipeline creation fails.
- `BufferBindingType::Uniform` says this is a uniform buffer, not a storage buffer.
- `has_dynamic_offset: false` means the binding covers one block at offset 0. With
  `true`, `set_bind_group` would take an offset, letting several draws read different
  slices of one buffer.
- `min_binding_size: None` skips the size check. You could set it to a non-zero 64 to have
  `wgpu` validate the buffer size for you.
- `count: None` means a single binding, not an array of bindings.

### 6.17 The bind group and the new `State` fields

```rust
let camera_bind_group = device.create_bind_group(&wgpu::BindGroupDescriptor {
    layout: &camera_bind_group_layout,
    entries: &[wgpu::BindGroupEntry {
        binding: 0,
        resource: camera_buffer.as_entire_binding(),
    }],
    label: Some("camera_bind_group"),
});
```

- A layout describes the *shape* of the binding; a bind group supplies the *actual*
  resource. They must agree entry for entry.
- `as_entire_binding()` produces a binding covering the whole buffer, as opposed to a
  sub-range of it.
- The bind group keeps the buffer alive. You do not have to hold both, but `State` does,
  because the buffer is written every frame.

```rust
pub struct State {
    // ...
    camera: Camera,
    camera_controller: CameraController,
    camera_uniform: CameraUniform,
    camera_buffer: wgpu::Buffer,
    camera_bind_group: wgpu::BindGroup,
    // ...
}
```

- `camera` and `camera_controller` are the CPU-side state that changes with input.
- `camera_uniform` is the cached struct that gets written into the buffer.
- `camera_buffer` is needed so `update` can call `write_buffer`.
- `camera_bind_group` is needed so `render` can bind it.
- All five are constructed in `State::new` and moved into `Self { ... }` at the end.

### 6.18 The camera at startup

```rust
let camera = Camera {
    eye: (0.0, 1.0, 2.0).into(),
    target: (0.0, 0.0, 0.0).into(),
    up: cgmath::Vector3::unit_y(),
    aspect: config.width as f32 / config.height as f32,
    fovy: 45.0,
    znear: 0.1,
    zfar: 100.0,
};
let camera_controller = CameraController::new(0.2);
```

- `eye` is one unit up and two units back from the origin, so the pentagon (which lies in
  the z = 0 plane) is in front of the camera.
- `(0.0, 1.0, 2.0).into()` works because `cgmath` implements `From<(f32, f32, f32)>` for
  `Point3<f32>`. Without the `.into()`, the tuple would not be a `Point3`.
- `aspect` divides two `u32`s cast to `f32`. Integer division would give 1 for any window
  whose width is not larger than its height, which is a classic bug.
- `45.0` degrees vertical field of view, `0.1` to `100.0` depth range. Change `fovy` and
  the scene visibly widens or narrows.
- `CameraController::new(0.2)` is the movement speed in world units per key event.

### 6.19 Pipeline layout: why the camera is group 1

```rust
let render_pipeline_layout =
    device.create_pipeline_layout(&wgpu::PipelineLayoutDescriptor {
        label: Some("Render Pipeline Layout"),
        bind_group_layouts: &[
            Some(&texture_bind_group_layout),
            Some(&camera_bind_group_layout),
        ],
        immediate_size: 0,
    });
```

- **The index in this array is the `@group` number.** The texture layout is at index 0, so
  the shader refers to it as `@group(0)`; the camera layout is index 1, so it is
  `@group(1)`. Swapping these entries silently changes what the shader sees.
- The `Option` wrapper lets a group index be left empty: `None` means "no layout at this
  index", so a shader can use `@group(0)` and `@group(2)` without inventing a binding for
  1. The `Some` here keeps both groups dense.
- `immediate_size: 0` reserves space for push-constant-like *immediate* data, a wgpu 31
  feature. This chapter does not use it, so the size is zero.
- The pipeline layout is the contract that ties bind group layouts to shader group
  numbers; `create_render_pipeline` receives it through `layout: Some(...)` as before.

### 6.20 The shader

```wgsl
struct CameraUniform {
    view_proj: mat4x4<f32>,
};

@group(1) @binding(0)
var<uniform> camera: CameraUniform;
```

- The WGSL struct has to mirror the Rust struct: one `mat4x4<f32>` at offset 0.
- `var<uniform>` declares a uniform variable, as opposed to `var<storage>` or a
  workgroup-scoped `var`.
- `@group(1)` matches index 1 in the pipeline layout; `@binding(0)` matches `binding: 0`
  in the layout. Both numbers are checked when the pipeline is created.
- `camera` is the name used in the vertex shader; it is unrelated to the Rust field name.

```wgsl
@vertex
fn vs_main(
    model: VertexInput,
) -> VertexOutput {
    var out: VertexOutput;
    out.tex_coords = model.tex_coords;
    out.clip_position = camera.view_proj * vec4<f32>(model.position, 1.0);
    return out;
}
```

- `vec4<f32>(model.position, 1.0)` appends `w = 1.0`, turning a position into a
  homogeneous coordinate. The `1.0` is what makes translation work; directions use `0.0`.
- `camera.view_proj * vec4<f32>(...)` is a matrix-vector product with the vector on the
  right. WGSL matrices are column-major, the same as `cgmath`, so nothing needs
  transposing.
- The result goes straight into `@builtin(position)`, which is clip space. The GPU does
  the perspective divide after the vertex shader.
- Texture coordinates are passed through unchanged; the fragment shader still samples
  `t_diffuse` at `@group(0)`.

### 6.21 Binding the camera before the draw

```rust
render_pass.set_pipeline(&self.render_pipeline);
render_pass.set_bind_group(0, &self.diffuse_bind_group, &[]);
render_pass.set_bind_group(1, &self.camera_bind_group, &[]);
render_pass.set_vertex_buffer(0, self.vertex_buffer.slice(..));
render_pass.set_index_buffer(self.index_buffer.slice(..), wgpu::IndexFormat::Uint16);
render_pass.draw_indexed(0..self.num_indices, 0, 0..1);
```

- `set_bind_group(0, ...)` and `set_bind_group(1, ...)` set the resources for `@group(0)`
  and `@group(1)`. All groups the pipeline layout declares must be set before the draw, or
  validation fails.
- The empty slice `&[]` is the dynamic-offset list. It is empty because
  `has_dynamic_offset` is `false`.
- Vertex and index buffers are unchanged from chapter 4. The camera only affects the
  vertex shader's output, not the geometry layout.

### 6.22 The camera controller

```rust
struct CameraController {
    speed: f32,
    is_up_pressed: bool,
    is_down_pressed: bool,
    is_forward_pressed: bool,
    is_backward_pressed: bool,
    is_left_pressed: bool,
    is_right_pressed: bool,
}
```

- One boolean per direction. The controller does not move the camera when a key goes down;
  it records that the key *is* down, and the per-frame update applies movement for as long
  as it stays down.
- `speed` is in world units per update. Because the update runs once per frame, the actual
  speed depends on the frame rate; this tutorial accepts that. A real camera multiplies by
  delta time.

```rust
    fn handle_key(&mut self, key: KeyCode, is_pressed: bool) -> bool {
        match key {
            KeyCode::Space => {
                self.is_up_pressed = is_pressed;
                true
            }
            KeyCode::ShiftLeft => {
                self.is_down_pressed = is_pressed;
                true
            }
            KeyCode::KeyW | KeyCode::ArrowUp => {
                self.is_forward_pressed = is_pressed;
                true
            }
            // A, S, D follow the same pattern
            _ => false,
        }
    }
```

- The `bool` return value tells the caller whether the key was consumed. The caller uses
  it to decide whether to trigger a camera update.
- `KeyCode::KeyW | KeyCode::ArrowUp` is an **or-pattern**: one arm handles both keys. There
  is no C++ equivalent inside a `switch`; you would need two `case` labels with fallthrough.
- `is_pressed` is `true` on key down and `false` on key up. Recording both edges is what
  makes continuous movement possible.
- `_ => false` handles every key the camera does not care about, including Escape, which
  the caller handles itself.
- `// A, S, D follow the same pattern` marks the elided arms; the upstream file repeats the
  same three lines for `KeyA`, `KeyS` and `KeyD`.

```rust
    fn update_camera(&self, camera: &mut Camera) {
        use cgmath::InnerSpace;
        let forward = camera.target - camera.eye;
        let forward_norm = forward.normalize();
        let forward_mag = forward.magnitude();

        // Prevents glitching when camera gets too close to the
        // center of the scene.
        if self.is_forward_pressed && forward_mag > self.speed {
            camera.eye += forward_norm * self.speed;
        }
        if self.is_backward_pressed {
            camera.eye -= forward_norm * self.speed;
        }
```

- `&self` because the controller is only read; `camera: &mut Camera` because the camera is
  modified. Rust allows both borrows because they are different fields of `State`.
- `use cgmath::InnerSpace;` is required for `.normalize()` and `.magnitude()`: those are
  trait methods, and the trait must be in scope. This is the most common "method not
  found" error when using a math crate.
- `forward` is the vector from the eye to the target, so normalizing it gives the direction
  the camera looks.
- The forward guard `forward_mag > self.speed` stops the eye from stepping past the target,
  which would flip the view direction.
- `camera.eye += forward_norm * self.speed` moves the eye toward the target. `Point3 +=
  Vector3` is defined by `cgmath`; `Point3 + Point3` is not, because adding two positions
  has no meaning.

```rust
        let right = forward_norm.cross(camera.up);

        // Redo radius calc in case the up/ down is pressed.
        let forward = camera.target - camera.eye;
        let forward_mag = forward.magnitude();

        if self.is_right_pressed {
            camera.eye = camera.target - (forward + right * self.speed).normalize() * forward_mag;
        }
        if self.is_left_pressed {
            camera.eye = camera.target - (forward - right * self.speed).normalize() * forward_mag;
        }
    }
```

- `cross(up)` gives a vector pointing to the camera's right. For a camera looking down
  `-z` with up `+y`, that is `+x`.
- `forward` is recomputed after the forward/backward movement, so the orbit radius is
  measured from the camera's *current* position.
- The strafe is done by adding `right` to `forward`, normalizing, and rescaling to
  `forward_mag`. The rescale is what keeps the eye on a circle around the target: the
  direction changes, the distance does not.
- The up/down booleans are tracked by the controller but the upstream `update_camera` does
  not use them. The movement they provide is only visible if you add it yourself; the
  branch exists for you to extend.

### 6.23 Input reaches the camera

```rust
    fn handle_key(&mut self, event_loop: &ActiveEventLoop, key: KeyCode, pressed: bool) {
        if key == KeyCode::Escape && pressed {
            event_loop.exit();
        } else {
            self.camera_controller.handle_key(key, pressed);
            self.update();
        }
    }
```

- `State::handle_key` is the window-level handler. It keeps the Escape behavior from
  chapter 1 and delegates everything else to the controller.
- The controller's return value is ignored here; the call is made for its side effect of
  updating the pressed flags.
- `self.update()` runs immediately so the camera reacts on the key event, not only on the
  next redraw. The redraw path calls `update` again, so the matrix is written twice per
  frame while a key is held. That is harmless: the second write has the same value.

### 6.24 Writing the matrix every frame

```rust
    fn update(&mut self) {
        self.camera_controller.update_camera(&mut self.camera);
        self.camera_uniform.update_view_proj(&self.camera);
        self.queue.write_buffer(
            &self.camera_buffer,
            0,
            bytemuck::cast_slice(&[self.camera_uniform]),
        );
    }
```

- `update_camera` moves `eye` according to the currently held keys.
- `update_view_proj` recomputes the 64 bytes from the new camera.
- `write_buffer(buffer, offset, data)` copies those bytes into the GPU buffer at offset 0.
  The offset must be a multiple of 4, and the data length a multiple of 4; `Pod` types
  guarantee that.
- The write is ordered with the next submitted command buffer, so the draw in the same
  frame sees it. There is no explicit flush.
- `update` is called from `window_event` before `render`, and from `handle_key`. The frame
  loop is what keeps it running, because `render` requests the next redraw.

### 6.25 Keeping the projection correct on resize

```rust
    fn resize(&mut self, width: u32, height: u32) {
        if width > 0 && height > 0 {
            self.is_surface_configured = true;
            self.config.width = width;
            self.config.height = height;
            self.surface.configure(&self.device, &self.config);

            self.camera.aspect = self.config.width as f32 / self.config.height as f32;
        }
    }
```

- The surface is reconfigured with the new size, as in chapter 2.
- `camera.aspect` is updated too. Without this line the projection keeps the aspect ratio
  the window had at startup, and the scene stretches when the window is resized.
- The `width > 0 && height > 0` guard skips the minimized case, where a zero-sized surface
  is invalid. `is_surface_configured` is set only when there is a usable size.
- The next `update` writes the new matrix, so the projection takes effect on the next
  frame.

## Putting it together

```
key event ──▶ State::handle_key ──▶ CameraController::handle_key (records flags)
                                  └▶ State::update
RedrawRequested ──▶ State::update ──▶ controller.update_camera(&mut camera)
       │                          ├─▶ camera_uniform.update_view_proj(&camera)
       │                          └─▶ queue.write_buffer(camera_buffer, 0, bytes)
       └──▶ State::render ──▶ set_bind_group(1, camera_bind_group)
                            └▶ draw_indexed ──▶ vs_main: clip = view_proj * pos
```

The camera is now one more piece of per-frame state, handled exactly like the surface
configuration: updated on the CPU, copied into a GPU-visible buffer, and consumed by the
shader through a bind group. The difference from a texture is only in the binding type:
`BufferBindingType::Uniform` instead of a texture view and sampler.

## Run it

```sh
cargo run
```

You should see the five-sided shape from chapter 5, still textured with the tree, but now
in perspective: the edge nearest the camera is larger than the far edge, and the whole
shape sits in a 3D volume you can move through.

- `W` / `Up` and `S` / `Down` move toward and away from the target.
- `A` / `Left` and `D` / `Right` orbit around the target.
- `Esc` quits.

If something is wrong, the likely causes:

| Symptom | Likely cause |
|---|---|
| The shape is missing or half missing | `znear`/`zfar` do not contain the geometry, or the eye is inside the shape; move `eye` back |
| The shape is stretched | `aspect` was not updated on resize, or was computed with integer division |
| Validation error naming group 1 | The camera bind group is not set before the draw, or its layout is not at index 1 in the pipeline layout |
| Validation error about buffer size or usage | The buffer lacks `COPY_DST`, or the layout's `min_binding_size` does not match the struct |
| Camera does not move | `update` is not called, or `write_buffer` is missing |
| Camera drifts backward while orbiting | Expected; the upstream controller is approximate and does not preserve the radius perfectly |

## Web notes

- The upstream wasm build uses `wgpu::Backends::GL` and
  `wgpu::Limits::downlevel_webgl2_defaults()` instead of `PRIMARY` and `Limits::default()`.
  Those are `#[cfg(target_arch = "wasm32")]` branches in `State::new`, omitted here.
- The window comes from an existing `<canvas>` element via
  `WindowAttributesExtWebSys::with_canvas`, and the event loop is driven by
  `EventLoopExtWebSys::spawn_app` plus an `EventLoopProxy`.
- `cgmath`, `bytemuck` and the uniform buffer code are identical on the web; GLSL/WGSL
  translation and matrix conventions do not change.
- WebGL2 limits the size of uniform buffers more aggressively than native; 64 bytes is
  far below those limits.

## Exercises

1. **Spin the model.** Add a `model` matrix to the uniform (`[[f32; 4]; 4]`), build it with
   `cgmath::Matrix4::from_angle_y(Deg(angle))`, and multiply it into `view_proj` on the CPU.
   Keep an `angle` field in `State` and advance it in `update`.
2. **Zoom.** Add `is_zoom_in` / `is_zoom_out` flags (or use the mouse wheel) and multiply
   `fovy` by a small factor, clamped to something like 10–90 degrees.
3. **Respect the up/down keys.** `update_camera` tracks `is_up_pressed` and
   `is_down_pressed` but never uses them. Add vertical movement along the camera's up
   vector and see how it interacts with the orbit.
4. **Log the camera.** Print `camera.eye` and the `view_proj` matrix once per second and
   confirm that orbiting keeps the distance to the target constant.

## What's next

Every draw currently uses one camera matrix set through one bind group. Chapter 7,
[Instancing](07-instancing.md), reuses the same uniform machinery for per-instance data:
one vertex buffer describing the shape, one instance buffer describing where each copy
goes, and a single `draw_indexed` call for all of them. The camera code does not change;
the vertex shader gains a second source of per-vertex input with
`step_mode: VertexStepMode::Instance`.

---

[← Previous: Textures and Bind Groups](05-textures.md) · [Next: Instancing →](07-instancing.md)
