# Uniform Buffers and a 3D Camera

**Code:** [upstream crate](https://github.com/sotrh/learn-wgpu/tree/master/code/beginner/tutorial6-uniforms) · **Upstream chapter:** [Uniform buffers and a 3d camera](https://sotrh.github.io/learn-wgpu/beginner/tutorial6-uniforms/)

## What this chapter adds

The vertex positions are already clip-space, so there is no camera. This chapter adds a view
matrix, a perspective projection, and one `view_proj` matrix sent in a **uniform buffer**.
The pentagon ends up in perspective, orbitable with WASD and the arrow keys.

## Before you start

- `State` from chapter 2: `surface`, `device`, `queue`, `config`, `is_surface_configured`.
- Vertex and index buffers from chapter 4, drawn with `draw_indexed`.
- The texture bind group from chapter 5 at **group 0**; the camera becomes **group 1**.
- The vertex shader from chapter 3, writing `model.position` to `@builtin(position)`.
- Key handling from chapter 1, which only exits on Escape.

## Theory

### 6.1 The scene was always three-dimensional

The data already has `z`; the screen transform is missing. Without matrices, `[-0.5, 0.5]`
is already NDC, so the shape stays centered and never shrinks.

### 6.2 The spaces a vertex passes through

```
 model space        world space        view space         clip space         screen
 ┌──────────┐  model ┌─────────┐ view  ┌────────┐  proj  ┌─────────┐  ÷ w  ┌──────┐
 │ vertices │ ─────▶ │ scene   │ ────▶ │ camera │ ─────▶ │ [-1,1]³ │ ────▶ │ px   │
 └──────────┘        └─────────┘       └────────┘        └─────────┘       └──────┘
```

- **Model space**: what the vertex buffer stores.
- **World space**: where objects sit. No model matrix yet, so it equals model space.
- **View space**: the world seen from the camera at the origin, looking down `-z`.
- **Clip space**: four components; the GPU divides `xyz` by `w` to get NDC.

`view_proj` is `projection * view`, since multiplication applies right to left.

![Model, view and projection chain: model space, world space, view space, clip space, then normalized device coordinates.](../assets/diagrams/ch6-mvp.svg){ .diagram }

<span class="figure-caption">Four spaces, three matrices, one division by w.</span>

### 6.3 What each matrix does

| Matrix | Job | Without it |
|---|---|---|
| **View** | Puts the camera at the origin looking down `-z` | The camera is stuck at the origin |
| **Projection** | Encodes fov and near/far into `w` | No perspective; distance changes nothing |
| **Model** | Places one object in the world | Unused; vertices are already in world space |

`Matrix4::look_at_rh(eye, target, up)` builds the right-handed view matrix.

`perspective(Deg(fovy), aspect, znear, zfar)` builds the projection: fov in degrees, aspect
as `width / height`, near/far bounding depth. It writes depth into `w`, so the later
division shrinks distant geometry.

### 6.4 Why there is a z remap matrix

OpenGL uses `[-1, 1]` for NDC z; `wgpu`, like DirectX and Metal, uses `[0, 1]`. `cgmath`
builds OpenGL matrices, so half the depth range would fall outside the rasterized volume.
The fix maps

```
z' = 0.5 * z + 0.5 * w          ->  z in [-w, w] becomes [0, w]
```

which is what `OPENGL_TO_WGPU_MATRIX` does; `x`, `y` and `w` are untouched.

### 6.5 What a uniform buffer is

| Data | Mechanism | Changes |
|---|---|---|
| Per-vertex | Vertex buffer + `@location` | Once per vertex |
| Per-draw constants | **Uniform buffer** + `@group`/`@binding` | Once per draw call |
| Image data | Texture + sampler | Per texel |

A **uniform** is the same for every invocation in a draw, like the camera matrix. It lives
in a `BufferUsages::UNIFORM` buffer read through a bind group.

### 6.6 Uniform buffers have alignment rules

- `mat4x4<f32>`: alignment 16, size 64.
- `vec4<f32>`: alignment 16, size 16.
- `vec3<f32>`: alignment 16, **size 12** — 16 bytes in a uniform buffer. This bites with light positions next chapter.
- Arrays round their element stride up to the element alignment.

The Rust side must produce the same bytes, hence `#[repr(C)]` and `bytemuck::Pod`: fixed
order, no hidden padding, every byte initialized.

### 6.7 How the new matrix gets to the GPU every frame

The buffer is allocated once with `UNIFORM | COPY_DST`. Each frame calls
`queue.write_buffer(&buffer, 0, bytes)`, scheduling an ordered copy. No synchronization is
needed, and `write_buffer` handles the staging itself.

### 6.8 The camera model

- `eye`: where the camera is.
- `target`: what it looks at.
- `up`: which direction is up.
- `aspect`, `fovy`, `znear`, `zfar`: projection parameters.

Orbiting moves `eye` around `target` at a fixed distance: direction changes, length does
not. Forward and backward are the exception, guarded so the eye cannot cross the target.

## The code, in order

Snippets come from upstream chapter 6, with wasm-only branches left out. `// ...` marks
unchanged code.

### 6.9 The new dependency

```toml
[dependencies]
# other deps...
cgmath = "0.18"
```

- `cgmath`: points, vectors, matrices, `look_at_rh`, `perspective`.
- `bytemuck` is already present from chapter 4.
- `image` is present from chapter 5; textures do not change.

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

- `eye` and `target` are `Point3`, not `Vector3`: subtracting points yields a direction.
- `up` is a direction; `unit_y()` is `(0, 1, 0)`.
- `aspect` is stored because resizing must recompute it.
- `fovy` is in degrees, matching `cgmath::Deg`.
- `znear` and `zfar` bound visible depth; anything outside is clipped.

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

- `from_cols` takes **columns**; column-major like GLSL/WGSL, no transpose.
- Columns 0–1 are identity: `x` and `y` pass through.
- Columns 2–3 apply `z' = 0.5z + 0.5w`, the `[-1, 1]` to `[0, 1]` remap.
- `#[rustfmt::skip]` preserves the shape; tooling only.
- `pub const`: compile-time constant, visible outside the module.

> **Rust for C++ — attributes.** `#[rustfmt::skip]`, `#[repr(C)]` and `#[derive(...)]` attach
> metadata to the next item; they are not runtime code. `#[repr(C)]` guarantees C field order
> and alignment.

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

- `look_at_rh` is world-to-view; `_rh` means right-handed, matching `-z` forward.
- `Deg(45.0)` wraps the unit so radians cannot be passed by mistake.
- `proj * view` applies `view` first; the order is not commutative.
- Returns a 64-byte `Copy` value, no allocation.

> **Rust for C++ — no overloads, explicit units.** One `perspective` function; the angle type
> carries the unit. Newtype wrappers are the idiom for "this `f32` is not that kind of `f32`".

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

- `#[repr(C)]` fixes field order and padding; otherwise Rust may reorder fields.
- `Pod` means "no padding, any bits valid"; `Zeroable` allows all-zero.
- `Copy`/`Clone` let it pass through `cast_slice` without moving out of `State`.
- `Debug` is optional; it allows logging.
- `[[f32; 4]; 4]` is 64 bytes, no padding — exactly `mat4x4<f32>`. `Matrix4` fails `bytemuck`'s layout check.
- `use cgmath::SquareMatrix;` is local: `identity()` is a trait method, and the trait must be in scope.
- `.into()` converts via `cgmath`'s `From` impl; the field type supplies the target.

> **Rust for C++ — `Pod` is a bound.** `std::is_trivially_copyable` says a type *may* be
> memcpy'd; `bytemuck::Pod` is enforced before `cast_slice` accepts it, and the derive rejects
> padding.

> **Rust for C++ — `.into()`.** Implementing `From` gives `Into` for free. Call sites name
> neither type: the target decides. Conversions are never implicit.

### 6.14 Updating the matrix from the camera

```rust
    fn update_view_proj(&mut self, camera: &Camera) {
        self.view_proj = (OPENGL_TO_WGPU_MATRIX * camera.build_view_projection_matrix()).into();
    }
```

- Order is `correction * proj * view`: the correction applies last, in clip space.
- `&mut self` overwrites; `&Camera` only reads.
- Keeping the correction here leaves `Camera` free of `wgpu` conventions.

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

- `camera_uniform` is the CPU copy, reused each update.
- `create_buffer_init` (from `DeviceExt`) allocates and uploads in one call.
- `cast_slice` reinterprets the 64 bytes as `&[u8]`; the slice wrapper is required.
- `UNIFORM` makes it bindable; `COPY_DST` makes it writable.
- **`BufferUsages` is bitflags**, so `|` combines flags.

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

- `binding: 0` must match `@binding(0)`; the number is your choice.
- `VERTEX` because only the vertex shader reads it; `VERTEX_FRAGMENT` is unnecessary.
- `BufferBindingType::Uniform`: a uniform, not a storage buffer.
- `has_dynamic_offset: false` means one block at offset 0.
- `min_binding_size: None` skips the size check; `Some(64)` would validate it.
- `count: None` means one binding, not an array.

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

- The layout describes the shape; the bind group supplies the resource.
- `as_entire_binding()` covers the whole buffer, not a sub-range.
- The bind group keeps the buffer alive; `State` holds both.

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

- `camera` and `camera_controller` are CPU state changed by input.
- `camera_uniform` is the cached struct written into the buffer.
- `camera_buffer` is needed by `update`.
- `camera_bind_group` is needed by `render`.
- All five are built in `State::new`.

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

- `eye` is one unit up and two back, putting the pentagon in front.
- `.into()` works because `cgmath` implements `From<(f32, f32, f32)>`.
- `aspect` casts first; integer division gives 1 for tall windows.
- `45.0` degrees fov, `0.1` to `100.0` depth range.
- `CameraController::new(0.2)` sets speed per key event.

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

- **The array index is the `@group` number**: texture 0, camera 1.
- `Option` lets an index be skipped, so `@group(0)` and `@group(2)` coexist.
- `immediate_size: 0` reserves immediate space, a wgpu 31 feature; unused.
- It ties layouts to group numbers, passed as `layout: Some(...)`.

### 6.20 The shader

```wgsl
struct CameraUniform {
    view_proj: mat4x4<f32>,
};

@group(1) @binding(0)
var<uniform> camera: CameraUniform;
```

- The WGSL struct mirrors Rust: one `mat4x4<f32>` at offset 0.
- `var<uniform>` declares a uniform, not storage or workgroup memory.
- `@group(1)` and `@binding(0)` must match the layout; checked at pipeline creation.
- `camera` is the shader-side name; it need not match Rust.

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

- `vec4<f32>(..., 1.0)` appends `w = 1.0`; directions use `0.0`.
- The vector goes on the right; WGSL is column-major like `cgmath`.
- The result is clip space; the GPU divides by `w` afterwards.
- Texture coordinates pass through; `t_diffuse` is still at `@group(0)`.

### 6.21 Binding the camera before the draw

```rust
render_pass.set_pipeline(&self.render_pipeline);
render_pass.set_bind_group(0, &self.diffuse_bind_group, &[]);
render_pass.set_bind_group(1, &self.camera_bind_group, &[]);
render_pass.set_vertex_buffer(0, self.vertex_buffer.slice(..));
render_pass.set_index_buffer(self.index_buffer.slice(..), wgpu::IndexFormat::Uint16);
render_pass.draw_indexed(0..self.num_indices, 0, 0..1);
```

- `set_bind_group(0/1, ...)` fills `@group(0)`/`@group(1)`; all declared groups must be set.
- The empty slice is the dynamic-offset list, since the offset flag is `false`.
- Vertex and index bindings are unchanged from chapter 4.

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

- One boolean per direction: keys record that they *are* down; the update moves while they stay down.
- `speed` is units per update, so speed depends on frame rate; real cameras use delta time.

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

- The `bool` return says whether the key was consumed.
- `KeyW | ArrowUp` is an **or-pattern**: one arm for both keys, unlike C++ fallthrough.
- `is_pressed` distinguishes key down from key up; both edges are recorded.
- `_ => false` covers every other key, including Escape.
- Upstream repeats the body for `KeyA`, `KeyS`, `KeyD`.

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

- `&self` reads the controller; `camera: &mut Camera` writes the camera.
- `use cgmath::InnerSpace;` brings `normalize()` and `magnitude()` into scope.
- `forward` is target minus eye; normalized, it is the look direction.
- The guard stops the eye crossing the target and flipping the view.
- `Point3 += Vector3` is defined; `Point3 + Point3` is not.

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

- `cross(up)` gives the camera's right; `+x` for `-z` forward and `+y` up.
- `forward` is recomputed after forward/backward movement, so the radius is current.
- Strafing normalizes `forward ± right` and rescales to `forward_mag`, keeping the orbit.
- `is_up_pressed` and `is_down_pressed` are tracked but unused; add the branch yourself.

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

- `State::handle_key` keeps Escape and delegates the rest.
- The controller's return value is ignored; the flags are the side effect.
- `update()` runs immediately, then again on redraw; the value is the same.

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

- `update_camera` moves `eye` according to the held keys.
- `update_view_proj` recomputes the 64 bytes.
- `write_buffer` copies at offset 0; offsets and lengths must be multiples of 4.
- The write is ordered with the next submission, so the same frame sees it.
- `update` runs from `window_event` before `render`, and from `handle_key`.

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

- The surface is reconfigured as in chapter 2.
- `camera.aspect` must be updated too, or the scene stretches.
- The guard skips the minimized case, where a zero-sized surface is invalid.
- The next `update` writes the new matrix.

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

The camera is per-frame state like the surface config: updated on CPU, copied into a
buffer, read through a bind group. Only the binding type differs.

## Run it

```sh
cargo run
```

The chapter 5 pentagon, still textured, now in perspective: the near edge is larger.

- `W` / `Up` and `S` / `Down` move toward and away from the target.
- `A` / `Left` and `D` / `Right` orbit.
- `Esc` quits.

If something is wrong:

| Symptom | Likely cause |
|---|---|
| Shape missing or half missing | `znear`/`zfar` do not contain it, or the eye is inside it |
| Shape stretched | `aspect` not updated, or integer division |
| Validation error naming group 1 | Camera bind group not set, or layout not at index 1 |
| Validation error about size or usage | Missing `COPY_DST`, or `min_binding_size` mismatch |
| Camera does not move | `update` not called, or `write_buffer` missing |
| Camera drifts while orbiting | Expected; the upstream controller is approximate |

## Web notes

- wasm uses `Backends::GL` and `Limits::downlevel_webgl2_defaults()`; those `#[cfg(target_arch = "wasm32")]` branches are omitted.
- The window comes from a `<canvas>`; the loop uses `spawn_app` and an `EventLoopProxy`.
- The math is identical on the web; 64 bytes is far below WebGL2 limits.

## Exercises

1. **Spin the model.** Add a `model` matrix, build it with `Matrix4::from_angle_y(Deg(angle))`, multiply it into `view_proj`, and advance `angle` in `update`.
2. **Zoom.** Multiply `fovy` by a factor clamped to 10–90 degrees.
3. **Respect the up/down keys.** They are tracked but unused; add movement along the camera's up vector.
4. **Log the camera.** Print `camera.eye` and `view_proj` once per second; the orbit distance should stay constant.

## What's next

Chapter 7, [Instancing](07-instancing.md), reuses the same uniform machinery for per-instance
data: one vertex buffer for the shape, one instance buffer for where each copy goes, and one
`draw_indexed`. The camera code is unchanged; the shader gains an input with
`step_mode: VertexStepMode::Instance`.

---

[← Previous: Textures and Bind Groups](05-textures.md) · [Next: Instancing →](07-instancing.md)
