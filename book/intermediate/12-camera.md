# A Better Camera

**Code:** [upstream crate](https://github.com/sotrh/learn-wgpu/tree/master/code/intermediate/tutorial12-camera) · **Upstream chapter:** [A Better Camera](https://sotrh.github.io/learn-wgpu/intermediate/tutorial12-camera/)

## What this chapter adds

A first-person camera: mouse-look, `WASD` movement, vertical movement, and wheel dolly, all
frame-rate independent. It moves into `camera.rs`, split into `Camera` (position, yaw,
pitch) and `Projection` (fov, aspect, near/far).

## Before you start

- `CameraUniform` and `update_view_proj` from chapter 6.
- `State::update` called from `RedrawRequested`, as set up in chapters 6 and 7.
- `State::handle_key`, which currently only handles `Esc`.
- `cgmath` types (`Matrix4`, `Vector3`, `Rad`, `Deg`) and `cgmath::prelude::*` in `lib.rs`.

## Theory

### 12.1 A first-person camera is a position and two angles

Yaw rotates around the world's up axis (left/right); pitch rotates up and down. Roll is not
stored, so the horizon stays level.

The unit forward direction from both angles is:

```text
forward = ( cos(pitch)·cos(yaw),  sin(pitch),  cos(pitch)·sin(yaw) )
              horizontal length ─┘   └─ height   └─ horizontal direction
```

`cos(pitch)` shrinks the horizontal part as you look up or down, which keeps the vector unit
length. `look_to_rh` turns that direction into a view matrix.

Two angles cannot drift out of orthonormality, but they have one singularity: at ±90° pitch the forward vector is parallel to up and the view basis
collapses. `SAFE_FRAC_PI_2` clamps just short of it.

![Yaw and pitch views, and the input path that ends in the view matrix.](../assets/diagrams/ch12-camera.svg){ .diagram }

<span class="figure-caption">Yaw turns, pitch tilts, and both feed the view matrix uploaded each frame.</span>

### 12.2 Mouse deltas, not cursor positions

`CursorMoved` positions can be accelerated by the OS, so the same movement maps to
different distances at different speeds. `DeviceEvent::MouseMotion` gives raw `(dx, dy)`
instead.

Device events arrive at the device's polling rate, not the frame rate. The controller keeps
the latest delta, applies it once per frame, then zeroes it, so two events between frames
collapse into one; accumulating instead is exercise 1.

Keys and buttons stay on `WindowEvent`, which every backend delivers.

### 12.3 Held keys are state, not events

Movement depends on whether a key is down *now*, not on how many press events arrived. Six
amounts (`forward`, `backward`, `left`, `right`, `up`, `down`) are `1.0` while held and
`0.0` when released; opposite pairs subtract:

```text
forward - backward = +1 forward, -1 backward, 0 both or neither
```

Key repeat and focus loss stop mattering: a key-up sets its amount back to zero.

### 12.4 Delta time makes speed a rate

Movement is a velocity in units per second, so each frame moves `speed * dt`; without it,
the same code runs twice as fast on a 120 Hz display. Rotation needs `dt` for the same
reason.

`dt` comes from an `Instant`: subtract the previous frame's timestamp, then store the new
one. The code does not clamp it, so a long stall makes the camera jump.

### 12.5 View and projection are separate

The view changes every frame; the projection depends on field of view, aspect and
near/far, and changes only on resize. Keeping them apart means `resize` updates one `f32`.

`cgmath::perspective` uses the OpenGL convention (z in `[-1, 1]`); wgpu clips to `[0, 1]`.
`OPENGL_TO_WGPU_MATRIX` remaps z with `z' = 0.5·z + 0.5·w`, multiplied on the left so it
applies after the projection.

## The code, in order

### 12.6 A module for the camera

```rust
mod camera;
```

- `mod` makes `camera.rs` part of the crate; items are reached as `camera::Camera`.

> **Rust for C++ — modules.** One file is one module; there is no header. `mod camera;` is
> the declaration and the include at once.

### 12.7 Imports and the z-remap matrix

```rust
use cgmath::*;
use std::f32::consts::FRAC_PI_2;
use std::time::Duration;
use winit::dpi::PhysicalPosition;
use winit::event::*;
use winit::keyboard::KeyCode;

#[rustfmt::skip]
pub const OPENGL_TO_WGPU_MATRIX: cgmath::Matrix4<f32> = cgmath::Matrix4::from_cols(
    cgmath::Vector4::new(1.0, 0.0, 0.0, 0.0),
    cgmath::Vector4::new(0.0, 1.0, 0.0, 0.0),
    cgmath::Vector4::new(0.0, 0.0, 0.5, 0.0),
    cgmath::Vector4::new(0.0, 0.0, 0.5, 1.0),
);
```

- `use cgmath::*` — `Matrix4`, `Vector3`, `Point3`, `Rad`, `Deg`, and the trait behind
  `.normalize()`.
- `FRAC_PI_2` — π/2 as an `f32`.
- `PhysicalPosition` — the pixel variant of `MouseScrollDelta`, see 12.16.
- `#[rustfmt::skip]` — keeps the columns on four lines, where the structure is visible.
- `from_cols` — the arguments are columns, not rows.
- The const is evaluated at compile time; `Matrix4<f32>` is `Copy`, so using it does not
  move it.

> **Rust for C++ — `const`.** A `const` item is inlined at each use, like a `constexpr`
> variable. There is no `static` storage unless you ask for `static`.

### 12.8 The pitch guard

```rust
const SAFE_FRAC_PI_2: f32 = FRAC_PI_2 - 0.0001;
```

- Clamping to this instead of exactly π/2 keeps the up vector and the forward vector from
  becoming parallel.

### 12.9 The camera

```rust
#[derive(Debug)]
pub struct Camera {
    pub position: Point3<f32>,
    yaw: Rad<f32>,
    pitch: Rad<f32>,
}
```

- `position` is public; the uniform and controller read it.
- `yaw`/`pitch` are private, changed only by the controller.
- `Rad<f32>` is an `f32` newtype; `Deg` converts into it, so callers pass degrees.

### 12.10 Constructing it

```rust
impl Camera {
    pub fn new<V: Into<Point3<f32>>, Y: Into<Rad<f32>>, P: Into<Rad<f32>>>(
        position: V,
        yaw: Y,
        pitch: P,
    ) -> Self {
        Self {
            position: position.into(),
            yaw: yaw.into(),
            pitch: pitch.into(),
        }
    }
```

- Each generic is only required to convert into the stored type, which is how Rust gets
  "tuple or `Point3`, degrees or radians" without overloads.
- `.into()` converts; the target type comes from the field.

> **Rust for C++ — `Into<U>`.** A conversion trait: `impl From<T> for U` gives you
> `Into<U>` for free. Generic arguments with `Into` bounds are the idiomatic replacement
> for constructor overloads.

### 12.11 Turning yaw and pitch into a view matrix

```rust
    pub fn calc_matrix(&self) -> Matrix4<f32> {
        let (sin_pitch, cos_pitch) = self.pitch.0.sin_cos();
        let (sin_yaw, cos_yaw) = self.yaw.0.sin_cos();

        Matrix4::look_to_rh(
            self.position,
            Vector3::new(cos_pitch * cos_yaw, sin_pitch, cos_pitch * sin_yaw).normalize(),
            Vector3::unit_y(),
        )
    }
```

- `sin_cos` returns both values; the tuple is destructured by `let`.
- The direction is 12.1's formula, normalized against drift.
- `look_to_rh(eye, forward, up)` builds the right-handed view matrix.
- `unit_y()` is the fixed up vector; that is why there is no roll.

### 12.12 The projection

```rust
pub struct Projection {
    aspect: f32,
    fovy: Rad<f32>,
    znear: f32,
    zfar: f32,
}

impl Projection {
    pub fn new<F: Into<Rad<f32>>>(width: u32, height: u32, fovy: F, znear: f32, zfar: f32) -> Self {
        Self {
            aspect: width as f32 / height as f32,
            fovy: fovy.into(),
            znear,
            zfar,
        }
    }

    pub fn resize(&mut self, width: u32, height: u32) {
        self.aspect = width as f32 / height as f32;
    }
}
```

- Only `aspect` changes on resize; that is why this is separate.
- `as f32` — no implicit integer-to-float conversion.

### 12.13 The projection matrix

```rust
    pub fn calc_matrix(&self) -> Matrix4<f32> {
        OPENGL_TO_WGPU_MATRIX * perspective(self.fovy, self.aspect, self.znear, self.zfar)
    }
}
```

- `perspective` is `cgmath`'s OpenGL-style projection.
- The remap on the left converts z from `[-1, 1]` to `[0, 1]`.
- Wrong here does not shift the image; geometry vanishes or depth precision collapses.

### 12.14 What the controller stores

```rust
#[derive(Debug)]
pub struct CameraController {
    amount_left: f32,
    amount_right: f32,
    amount_forward: f32,
    amount_backward: f32,
    amount_up: f32,
    amount_down: f32,
    rotate_horizontal: f32,
    rotate_vertical: f32,
    scroll: f32,
    speed: f32,
    sensitivity: f32,
}
```

- Six 0/1 amounts, mirroring 12.3.
- Mouse and wheel deltas, consumed once per frame.
- `speed` is units per second; `sensitivity` scales mouse and wheel.

### 12.15 Keys set the amounts

```rust
    pub fn handle_key(&mut self, key: KeyCode, pressed: bool) -> bool {
        let amount = if pressed { 1.0 } else { 0.0 };
        match key {
            KeyCode::KeyW | KeyCode::ArrowUp => {
                self.amount_forward = amount;
                true
            }
            KeyCode::KeyS | KeyCode::ArrowDown => {
                self.amount_backward = amount;
                true
            }
            // A, D, Space, ShiftLeft follow the same pattern
            _ => false,
        }
    }
```

- `pressed` becomes `1.0` or `0.0`.
- `|` aliases keys: `W` and `Up` are the same.
- `true` means consumed; `_ => false` leaves `Esc` to the caller.

### 12.16 Mouse motion and the wheel

```rust
    pub fn handle_mouse(&mut self, mouse_dx: f64, mouse_dy: f64) {
        self.rotate_horizontal = mouse_dx as f32;
        self.rotate_vertical = mouse_dy as f32;
    }

    pub fn handle_scroll(&mut self, delta: &MouseScrollDelta) {
        self.scroll = match delta {
            MouseScrollDelta::LineDelta(_, scroll) => -scroll * 0.5,
            MouseScrollDelta::PixelDelta(PhysicalPosition { y: scroll, .. }) => -*scroll as f32,
        };
    }
```

- `handle_mouse` stores; the frame applies once.
- winit reports motion as `f64`; `as` converts to `f32`.
- Two variants: whole lines (wheel) or pixels (trackpad).
- `-scroll` flips winit's sign (positive means the content moves down), so wheel-up moves
  the camera backward; line deltas are halved, pixel deltas are not.

### 12.17 Integrating movement

```rust
    pub fn update_camera(&mut self, camera: &mut Camera, dt: Duration) {
        let dt = dt.as_secs_f32();

        let (yaw_sin, yaw_cos) = camera.yaw.0.sin_cos();
        let forward = Vector3::new(yaw_cos, 0.0, yaw_sin).normalize();
        let right = Vector3::new(-yaw_sin, 0.0, yaw_cos).normalize();
        camera.position += forward * (self.amount_forward - self.amount_backward) * self.speed * dt;
        camera.position += right * (self.amount_right - self.amount_left) * self.speed * dt;
```

- `dt` in seconds.
- `forward`/`right` are horizontal only: walking ignores pitch.
- Differences give sign; `speed * dt` makes it a velocity.
- `&mut Camera` — the controller mutates, it does not own.

> **Rust for C++ — `Duration`.** Integer nanoseconds; `as_secs_f32()` converts lossily.

### 12.18 Dolly and vertical movement

```rust
        let (pitch_sin, pitch_cos) = camera.pitch.0.sin_cos();
        let scrollward =
            Vector3::new(pitch_cos * yaw_cos, pitch_sin, pitch_cos * yaw_sin).normalize();
        camera.position += scrollward * self.scroll * self.speed * self.sensitivity * dt;
        self.scroll = 0.0;

        camera.position.y += (self.amount_up - self.amount_down) * self.speed * dt;
```

- `scrollward` is the full look direction; wheel-up is negative there, so it retreats.
- Not a zoom: the field of view is unchanged, the camera moves.
- Scroll is zeroed after use, or it repeats every frame.
- Vertical movement edits `y` directly, valid only without roll.

### 12.19 Rotation, reset, clamp

```rust
        camera.yaw += Rad(self.rotate_horizontal) * self.sensitivity * dt;
        camera.pitch += Rad(-self.rotate_vertical) * self.sensitivity * dt;

        self.rotate_horizontal = 0.0;
        self.rotate_vertical = 0.0;

        if camera.pitch < -Rad(SAFE_FRAC_PI_2) {
            camera.pitch = -Rad(SAFE_FRAC_PI_2);
        } else if camera.pitch > Rad(SAFE_FRAC_PI_2) {
            camera.pitch = Rad(SAFE_FRAC_PI_2);
        }
    }
}
```

- The vertical delta is negated: screen `y` grows downward.
- Both deltas are zeroed, so a stalled frame cannot replay old motion.
- The clamp is 12.8's guard; without it the view flips at the poles.

### 12.20 Consuming the new view matrix

```rust
impl CameraUniform {
    fn update_view_proj(&mut self, camera: &camera::Camera, projection: &camera::Projection) {
        self.view_position = camera.position.to_homogeneous().into();
        self.view_proj = (projection.calc_matrix() * camera.calc_matrix()).into()
    }
}
```

- Both halves, instead of one camera matrix.
- `to_homogeneous()` gives `(x, y, z, 1)` for the shader.
- `.into()` converts to `[[f32; 4]; 4]`, the uniform layout.
- Projection on the left: vertex → view → clip.

### 12.21 State holds the three new fields

```rust
    camera: camera::Camera,
    projection: camera::Projection,
    camera_controller: camera::CameraController,
    // ...
    mouse_pressed: bool,
```

- Camera and controller are separate, so input can be handled without the transform.
- `mouse_pressed` gates look: drag rotates, motion alone does not.

### 12.22 Startup values

```rust
let camera = camera::Camera::new((0.0, 5.0, 10.0), cgmath::Deg(-90.0), cgmath::Deg(-20.0));
let projection = camera::Projection::new(config.width, config.height, cgmath::Deg(45.0), 0.1, 100.0);
let camera_controller = camera::CameraController::new(4.0, 0.4);
```

- Position `(0, 5, 10)`, yaw -90° (facing -z), pitch -20° (looking slightly down).
- 45° vertical field of view, near plane 0.1, far plane 100.
- Speed 4 units/s, sensitivity 0.4.

### 12.23 Resize updates the aspect

```rust
    fn resize(&mut self, width: u32, height: u32) {
        if width > 0 && height > 0 {
            self.projection.resize(width, height);
            // surface reconfiguration follows
```

- `Projection::resize` is the only camera work a resize needs.
- Guard against zero-sized windows; an aspect of `0/0` poisons the matrix.

### 12.24 Device events drive the look

```rust
    fn device_event(
        &mut self,
        _event_loop: &ActiveEventLoop,
        _device_id: DeviceId,
        event: DeviceEvent,
    ) {
        let state = if let Some(state) = &mut self.state {
            state
        } else {
            return;
        };
        match event {
            DeviceEvent::MouseMotion { delta: (dx, dy) } => {
                if state.mouse_pressed {
                    state.camera_controller.handle_mouse(dx, dy);
                }
            }
            _ => {}
        }
    }
```

- `device_event` is a provided method; implementing it is enough.
- `if let ... else` bails out until the state exists.
- `delta: (dx, dy)` destructures the tuple in the pattern.
- Motion is ignored unless the left button is held.

### 12.25 Routing window events

```rust
    WindowEvent::MouseInput { state: btn_state, button, .. } =>
        state.handle_mouse_button(button, btn_state.is_pressed()),
    WindowEvent::MouseWheel { delta, .. } => {
        state.handle_mouse_scroll(&delta);
    }
    WindowEvent::KeyboardInput {
        event: KeyEvent { physical_key: PhysicalKey::Code(code), state: key_state, .. },
        ..
    } => state.handle_key(event_loop, code, key_state.is_pressed()),
```

- Mouse button sets `mouse_pressed`.
- Wheel goes straight to the controller; it is consumed once per frame.
- Keyboard goes through `State::handle_key`, which gives the controller first refusal.

### 12.26 `Esc` still works

```rust
    fn handle_key(&mut self, event_loop: &ActiveEventLoop, key: KeyCode, pressed: bool) {
        if !self.camera_controller.handle_key(key, pressed) {
            match (key, pressed) {
                (KeyCode::Escape, true) => event_loop.exit(),
                _ => {}
            }
        }
    }
```

- `!` inverts the "consumed" flag: if the controller did not use the key, `Esc` is checked.
- `handle_key` returns `bool`, which is why it can be negated directly.

### 12.27 Delta time

```rust
pub struct App {
    state: Option<State>,
    last_time: instant::Instant,
}
```

```rust
WindowEvent::RedrawRequested => {
    let dt = self.last_time.elapsed();
    self.last_time = instant::Instant::now();
    state.update(dt);
    // render follows
}
```

- `last_time` starts at `Instant::now()`.
- `elapsed()` is `now - last_time`, then the timestamp is replaced.
- Borrowing `self.last_time` next to `state` is fine: different fields.
- `instant`, because `std::time::Instant` panics on WebAssembly.

### 12.28 Applying it every frame

```rust
    fn update(&mut self, dt: std::time::Duration) {
        self.camera_controller.update_camera(&mut self.camera, dt);
        self.camera_uniform
            .update_view_proj(&self.camera, &self.projection);
        self.queue.write_buffer(
            &self.camera_buffer,
            0,
            bytemuck::cast_slice(&[self.camera_uniform]),
        );
```

- Update the camera, rebuild the matrix, upload it; in that order.
- The light rotates by `dt` in the same function, so the scene animates at the same rate.
- `cast_slice` needs `CameraUniform: Pod`; it already derives it.

## Putting it together

```text
device_event(MouseMotion) ──▶ controller keeps dx, dy (if left button held)
window_event(Keyboard)    ──▶ controller sets amounts 0/1
window_event(RedrawRequested)
    dt = now - last_time
    update(dt)
        amounts × speed × dt ──▶ camera.position
        deltas × sensitivity × dt ──▶ yaw, pitch (clamped)
        projection.calc_matrix() * camera.calc_matrix() ──▶ uniform
        queue.write_buffer(camera_buffer)
    render()
```

The camera never touches the GPU: it produces one matrix, and the upload is the only
crossing.

## Run it

```sh
cargo run
```

You should see the grid of cubes from `(0, 5, 10)`, looking slightly down at it, with the
light orbiting.

| Input | Effect |
|---|---|
| `W` `A` `S` `D` or arrows | Move horizontally |
| `Space` / `Left Shift` | Move up / down |
| Mouse wheel | Move toward or away from what you face |
| Left-drag | Look around |
| `Esc` | Quit |

The cursor is not grabbed, so dragging to a screen edge stops the look on some platforms;
grabbing is exercise 3.

If the view is mirrored or upside down, check the pitch sign and the order of
`projection * view`.

## Web notes

- `instant` replaces `std::time::Instant`; add `instant = "0.1"`, with the `wasm-bindgen`
  feature on wasm.
- The wasm build creates its `State` asynchronously and sends it back through an
  `EventLoopProxy`; the camera code is unchanged.
- Input routing is unchanged: the same `device_event` and `window_event` code runs on both
  targets.

## Exercises

1. **Accumulate deltas.** Change `handle_mouse` to `+=`. Does high-rate motion feel
   different?
2. **Sprint.** Handle `ControlLeft` in `handle_key` and multiply `speed` by 3 while held.
3. **Grab the cursor.** On left press call `set_cursor_grab(CursorGrabMode::Locked)` and
   `set_cursor_visible(false)`; restore both on `Esc`.
4. **Invert the wheel.** Remove the negation in `handle_scroll` and explain the resulting
   direction in terms of the `scrollward` vector.

## What's next

[High Dynamic Range Rendering](13-hdr.md) renders into a floating-point target, tone maps
the result to the surface, and adds a skybox with an HDR environment map.

---

[← Previous: Normal Mapping](11-normals.md) · [Next: High Dynamic Range Rendering →](13-hdr.md)
