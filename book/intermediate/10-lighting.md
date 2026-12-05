# Working with Lights

**Code:** [upstream crate](https://github.com/sotrh/learn-wgpu/tree/master/code/intermediate/tutorial10-lighting) · **Upstream chapter:** [Working with Lights](https://sotrh.github.io/learn-wgpu/intermediate/tutorial10-lighting/)

## What this chapter adds

A point light that orbits the scene, and Blinn-Phong shading in the fragment shader: ambient, diffuse and specular. The light is drawn as a small white cube. The instance struct gains a normal matrix: rotating a model without rotating its normals lights the wrong side.

## Before you start

- Chapter 9's `Model`, materials and `draw_model_instanced`.
- The camera uniform and its bind group (`group 1` in the main pipeline).
- The depth attachment from chapter 8.
- Vertex locations 0-2 (position, UV, normal) and instance locations 5-8 (model matrix).

---

## 10. Theory

### 10.1 Three cheap approximations

Real light bounces until it reaches your eye. Modeling that is ray tracing. Real-time shading replaces it with three terms:

| Term | What it fakes | Depends on |
|---|---|---|
| Ambient | Light bounced off everything else | Light color only |
| Diffuse | Matte reflection off the surface | Angle between normal and light |
| Specular | Mirror-like highlight | Angle between normal, light and camera |

This chapter uses Blinn-Phong: diffuse plus a highlight from the **half vector**. No shadows, no falloff, one light.

### 10.2 Ambient

A constant fraction of the light color, multiplied by the object's texture:

```
ambient = light.color * 0.1
```

Without it, surfaces facing away from the light are pure black. With too much of it, everything looks flat.

### 10.3 Diffuse: Lambert's cosine law

```
            N (surface normal)
            ↑
            │        H = normalize(V + L)
            │      ╱
            │    ╱
 surface ───┼────────────→ L (surface to light)
            │
            └────────────→ V (surface to camera)
```

For each fragment, `L` points from the surface toward the light, `N` is the surface normal, and `dot(N, L)` is the cosine of the angle between them: 1 when the surface faces the light, 0 at grazing angles.

```
diffuse = light.color * max(dot(N, L), 0.0)
```

`max` clamps negatives that would subtract light on back faces. Both vectors must be normalized, or the dot product is scaled by their lengths.

### 10.4 Specular and the half vector

Phong reflects `L` around `N` and compares it to `V`; Blinn-Phong compares `N` to `H = normalize(V + L)` instead — cheaper and stable at grazing angles.

```
specular = light.color * pow(max(dot(N, H), 0.0), 32.0)
```

The exponent is the shininess: 32 gives a small, tight highlight; lower values spread it out.

![The normal, light, view and half vectors at a surface point.](../assets/diagrams/ch10-lighting.svg){ .diagram }

<span class="figure-caption">Light, eye and half vector at one surface point; the normal is per fragment.</span>

### 10.5 Point, directional, ambient

- **Point light**: position, color; brightness should fall off with distance.
- **Directional light**: direction only (the sun); no position, no falloff.
- **Ambient**: no source at all, just a constant.

This chapter implements a point light **without** attenuation. A physical point light divides by distance squared and needs a range cutoff, so it is left as an exercise; the shader below applies no falloff.

### 10.6 Normals must be rotated too

A normal is a world-space direction. If the model rotates a cube but its normals are passed through untouched, the cube is lit as if unrotated: the lit side is wrong.

The transform for normals is the **inverse transpose** of the model matrix's upper 3×3. Here the model transform is rotation plus translation and no scale, so the rotation matrix itself is already the inverse transpose:

```rust
normal: cgmath::Matrix3::from(self.rotation).into(),
```

With non-uniform scale this shortcut is wrong and you need the inverse transpose.

WGSL has no `inverse` built-in, and inverting per vertex would be expensive; sending the 3×3 as three attributes is cheaper.

### 10.7 A light you can see

A light with no geometry is hard to debug. Reuse the cube model with a second pipeline that paints it the light's color; its vertex shader offsets and scales the cube.

---

## The code, in order

### 10.8 The camera needs its position

Specular lighting depends on where the camera is, so `CameraUniform` grows a `view_position` and the fragment shader may now read it.

```rust
#[repr(C)]
#[derive(Copy, Clone, bytemuck::Pod, bytemuck::Zeroable)]
struct CameraUniform {
    view_position: [f32; 4],
    view_proj: [[f32; 4]; 4],
}

impl CameraUniform {
    fn update_view_proj(&mut self, camera: &Camera) {
        self.view_position = camera.eye.to_homogeneous().into();
        self.view_proj = camera.build_view_projection_matrix().into();
    }
}
```

- `view_position: [f32; 4]` — `[x, y, z, 1]`; a `vec3` in a uniform would still occupy 16 bytes, so store it as the full `vec4`.
- `to_homogeneous()` — appends `w = 1`.
- The field order must match the WGSL struct exactly; this is a byte-for-byte copy.
- `update_view_proj` writes both fields; `update()` uploads the whole struct every frame.

> **Rust for C++** — changing a struct's layout is a breaking change for every place that constructs it. Here only `CameraUniform::new` and this method do.

The visibility of the camera bind group entry must include the fragment stage:

```rust
visibility: wgpu::ShaderStages::VERTEX | wgpu::ShaderStages::FRAGMENT,
```

Without `FRAGMENT`, the shader can declare `view_pos` but reads it as zero.

### 10.9 The light uniform

```rust
#[repr(C)]
#[derive(Debug, Copy, Clone, bytemuck::Pod, bytemuck::Zeroable)]
struct LightUniform {
    position: [f32; 3],
    // uniforms need 16-byte (4 float) spacing, so each vec3 gets padding
    _padding: u32,
    color: [f32; 3],
    _padding2: u32,
}
```

- `position` and `color` are `[f32; 3]` because they are `vec3<f32>` in WGSL.
- `_padding: u32` after each — a `vec3` has alignment 16 in a uniform, so the next field starts at byte 16, not 12.
- The struct is 32 bytes: 16 for position plus padding, 16 for color plus padding.
- `_padding` fields are never read; they only fix the layout.
- `Pod` and `Zeroable` let `bytemuck::cast_slice` treat the struct as bytes.

> **Rust for C++** — `#[repr(C)]` guarantees field order and padding rules; without it the compiler may reorder. `Pod` is the marker that makes a byte cast sound.

### 10.10 The light buffer

```rust
let light_uniform = LightUniform {
    position: [2.0, 2.0, 2.0],
    _padding: 0,
    color: [1.0, 1.0, 1.0],
    _padding2: 0,
};

let light_buffer = device.create_buffer_init(&wgpu::util::BufferInitDescriptor {
    label: Some("Light VB"),
    contents: bytemuck::cast_slice(&[light_uniform]),
    usage: wgpu::BufferUsages::UNIFORM | wgpu::BufferUsages::COPY_DST,
});
```

- The light starts at `(2, 2, 2)`, above and in front of the grid.
- `COPY_DST` is required because `update()` writes a new position every frame.
- `create_buffer_init` sizes the buffer from the slice; one `LightUniform` is 32 bytes.

### 10.11 Bind group layout and bind group

```rust
let light_bind_group_layout =
    device.create_bind_group_layout(&wgpu::BindGroupLayoutDescriptor {
        entries: &[wgpu::BindGroupLayoutEntry {
            binding: 0,
            visibility: wgpu::ShaderStages::VERTEX | wgpu::ShaderStages::FRAGMENT,
            ty: wgpu::BindingType::Buffer {
                ty: wgpu::BufferBindingType::Uniform,
                has_dynamic_offset: false,
                min_binding_size: None,
            },
            count: None,
        }],
        label: None,
    });
```

- `VERTEX | FRAGMENT` — the main fragment shader reads the light, and `light.wgsl`'s vertex shader reads it too.
- One entry, one uniform buffer, `binding: 0`.
- No dynamic offsets; we write the buffer instead of slicing it per draw.

```rust
let light_bind_group = device.create_bind_group(&wgpu::BindGroupDescriptor {
    layout: &light_bind_group_layout,
    entries: &[wgpu::BindGroupEntry {
        binding: 0,
        resource: light_buffer.as_entire_binding(),
    }],
    label: None,
});
```

- The group binds the whole buffer.
- `as_entire_binding()` is the explicit way to say "all 32 bytes".

### 10.12 The main pipeline layout gains a third group

```rust
let render_pipeline_layout =
    device.create_pipeline_layout(&wgpu::PipelineLayoutDescriptor {
        label: Some("Render Pipeline Layout"),
        bind_group_layouts: &[
            Some(&texture_bind_group_layout),
            Some(&camera_bind_group_layout),
            Some(&light_bind_group_layout),
        ],
        immediate_size: 0,
    });
```

- Index 0 is the material (texture and sampler), 1 the camera, 2 the light.
- The WGSL `@group(2) @binding(0)` matches this position in the list.
- The `Some(...)` wrappers are wgpu 31's optional-layout slots; a `None` leaves a gap.

### 10.13 A second pipeline for the light cube

The render pipeline creation from earlier chapters becomes one function so both pipelines share it:

```rust
fn create_render_pipeline(
    device: &wgpu::Device,
    layout: &wgpu::PipelineLayout,
    color_format: wgpu::TextureFormat,
    depth_format: Option<wgpu::TextureFormat>,
    vertex_layouts: &[Option<wgpu::VertexBufferLayout>],
    shader: wgpu::ShaderModuleDescriptor,
) -> wgpu::RenderPipeline
```

- Parameters are the five things that differ between pipelines: layout, color format, depth format, vertex layouts, shader.
- The body is the `create_render_pipeline` helper from chapter 9, unchanged.

```rust
let light_layout = device.create_pipeline_layout(&wgpu::PipelineLayoutDescriptor {
    label: Some("Light Pipeline Layout"),
    bind_group_layouts: &[
        Some(&camera_bind_group_layout),
        Some(&light_bind_group_layout),
    ],
    immediate_size: 0,
});
let light_shader = wgpu::ShaderModuleDescriptor {
    label: Some("Light Shader"),
    source: wgpu::ShaderSource::Wgsl(include_str!("light.wgsl").into()),
};
let light_render_pipeline = create_render_pipeline(
    &device,
    &light_layout,
    config.format,
    Some(texture::Texture::DEPTH_FORMAT),
    &[Some(model::ModelVertex::desc())],
    light_shader,
);
```

- This layout has two groups, not three: the light pipeline needs no material texture.
- In `light.wgsl`, camera is `@group(0)` and light is `@group(1)` — group numbers are relative to the pipeline layout, not global.
- One vertex buffer layout (`ModelVertex`); no instances.
- Same depth format, so the light cube is occluded like everything else.

### 10.14 The instance struct gains a normal matrix

```rust
#[repr(C)]
#[derive(Debug, Copy, Clone, bytemuck::Pod, bytemuck::Zeroable)]
#[allow(dead_code)]
struct InstanceRaw {
    model: [[f32; 4]; 4],
    normal: [[f32; 3]; 3],
}
```

- `model` is the 4×4 transform from chapter 7.
- `normal` is a 3×3 rotation, stored as three `[f32; 3]` rows.
- `#[allow(dead_code)]` — the fields are read by the GPU, not by Rust.

Three more attributes carry it:

```rust
wgpu::VertexAttribute {
    offset: mem::size_of::<[f32; 16]>() as wgpu::BufferAddress,
    shader_location: 9,
    format: wgpu::VertexFormat::Float32x3,
},
// locations 10 and 11: offsets of 19 and 22 floats
```

- Location 9 starts after the 16 floats of `model` (64 bytes).
- A 3×3 matrix is three `vec3`s, so it needs three attribute slots, 9-11.
- Offsets are in bytes; `size_of::<[f32; N]>()` is `N * 4`.
- The stride is `size_of::<InstanceRaw>()` and still uses `VertexStepMode::Instance`.

### 10.15 Building it from the rotation

```rust
fn to_raw(&self) -> InstanceRaw {
    let model =
        cgmath::Matrix4::from_translation(self.position) * cgmath::Matrix4::from(self.rotation);
    InstanceRaw {
        model: model.into(),
        normal: cgmath::Matrix3::from(self.rotation).into(),
    }
}
```

- `Matrix4::from_translation * Matrix4::from(rotation)` — translate after rotating.
- `normal` uses only the rotation: no translation, no scale.
- `.into()` converts between `cgmath` matrices and the `[[f32; N]; N]` arrays in the struct.

### 10.16 Passing the light through the draw traits

`DrawModel` grows a parameter, and the impl binds it to group 2:

```rust
fn draw_mesh_instanced(
    &mut self,
    mesh: &'b Mesh,
    material: &'b Material,
    instances: Range<u32>,
    camera_bind_group: &'b wgpu::BindGroup,
    light_bind_group: &'b wgpu::BindGroup,
) {
    self.set_vertex_buffer(0, mesh.vertex_buffer.slice(..));
    self.set_index_buffer(mesh.index_buffer.slice(..), wgpu::IndexFormat::Uint32);
    self.set_bind_group(0, &material.bind_group, &[]);
    self.set_bind_group(1, camera_bind_group, &[]);
    self.set_bind_group(2, light_bind_group, &[]);
    self.draw_indexed(0..mesh.num_elements, 0, instances);
}
```

- Group 2 must be set before the draw, or the pipeline's layout is unsatisfied and validation fails.
- The other `DrawModel` methods forward the new parameter.

A second trait, `DrawLight`, mirrors `DrawModel` with the light pipeline's group numbering. Its core method:

```rust
impl<'a, 'b> DrawLight<'b> for wgpu::RenderPass<'a>
where
    'b: 'a,
{
    fn draw_light_mesh_instanced(
        &mut self,
        mesh: &'b Mesh,
        instances: Range<u32>,
        camera_bind_group: &'b wgpu::BindGroup,
        light_bind_group: &'b wgpu::BindGroup,
    ) {
        self.set_vertex_buffer(0, mesh.vertex_buffer.slice(..));
        self.set_index_buffer(mesh.index_buffer.slice(..), wgpu::IndexFormat::Uint32);
        self.set_bind_group(0, camera_bind_group, &[]);
        self.set_bind_group(1, light_bind_group, &[]);
        self.draw_indexed(0..mesh.num_elements, 0, instances);
    }
}
```

- Group 0 is the camera here, because that is the light pipeline's layout.
- `'b: 'a` — the mesh and groups are borrowed for at least as long as the pass.
- `draw_light_model_instanced` loops over `model.meshes` like the textured version.

> **Rust for C++** — a trait method's signature is a contract: the new parameter changes every impl and caller; there are no default arguments.

### 10.17 Drawing both in one pass

```rust
render_pass.set_vertex_buffer(1, self.instance_buffer.slice(..));
render_pass.set_pipeline(&self.light_render_pipeline);
render_pass.draw_light_model(
    &self.obj_model,
    &self.camera_bind_group,
    &self.light_bind_group,
);
render_pass.set_pipeline(&self.render_pipeline);
render_pass.draw_model_instanced(
    &self.obj_model,
    0..self.instances.len() as u32,
    &self.camera_bind_group,
    &self.light_bind_group,
);
```

- The light is drawn first and depth-tested, so cubes in front of it hide it.
- The light pipeline only declares vertex buffer 0, so the instance buffer bound at slot 1 is ignored by it.
- Switching pipelines mid-pass is normal.

### 10.18 Moving the light

```rust
// rotate the light one degree per frame around Y
let old_position: cgmath::Vector3<_> = self.light_uniform.position.into();
self.light_uniform.position =
    (cgmath::Quaternion::from_axis_angle((0.0, 1.0, 0.0).into(), cgmath::Deg(1.0))
        * old_position)
        .into();
self.queue.write_buffer(
    &self.light_buffer,
    0,
    bytemuck::cast_slice(&[self.light_uniform]),
);
```

- `Quaternion * Vector3` rotates the vector; `Deg(1.0)` per frame.
- `.into()` converts `[f32; 3]` to `Vector3` and back.
- `write_buffer(buffer, offset, bytes)` — offset 0, the whole 32-byte struct; no mapping or staging.

### 10.19 The vertex shader

```wgsl
struct VertexInput {
    @location(0) position: vec3<f32>,
    @location(1) tex_coords: vec2<f32>,
    @location(2) normal: vec3<f32>,
}

struct VertexOutput {
    @builtin(position) clip_position: vec4<f32>,
    @location(0) tex_coords: vec2<f32>,
    @location(1) world_normal: vec3<f32>,
    @location(2) world_position: vec3<f32>,
}
```

- `normal` arrives at location 2, already part of `ModelVertex`.
- `world_normal` and `world_position` are passed to the fragment stage; lighting happens per fragment, not per vertex.
- `@builtin(position)` is the only output that is not a user varying.

```wgsl
let model_matrix = mat4x4<f32>(
    instance.model_matrix_0,
    instance.model_matrix_1,
    instance.model_matrix_2,
    instance.model_matrix_3,
);
let normal_matrix = mat3x3<f32>(
    instance.normal_matrix_0,
    instance.normal_matrix_1,
    instance.normal_matrix_2,
);
var out: VertexOutput;
out.tex_coords = model.tex_coords;
out.world_normal = normal_matrix * model.normal;
var world_position: vec4<f32> = model_matrix * vec4<f32>(model.position, 1.0);
out.world_position = world_position.xyz;
out.clip_position = camera.view_proj * world_position;
return out;
```

- The four `vec4` attributes rebuild the model matrix column by column.
- The three `vec3` attributes rebuild the 3×3 normal matrix.
- `world_normal` is rotated but not normalized; interpolation shortens it, which slightly dims angled faces. This shader skips the `normalize`; add one in your own version.
- `world_position.xyz` is the position the light and camera vectors are measured from.

### 10.20 The fragment shader

```wgsl
@fragment
fn fs_main(in: VertexOutput) -> @location(0) vec4<f32> {
    let object_color = textureSample(t_diffuse, s_diffuse, in.tex_coords);

    let ambient_color = light.color * 0.1;
    let light_dir = normalize(light.position - in.world_position);
    let view_dir = normalize(camera.view_pos.xyz - in.world_position);
    let half_dir = normalize(view_dir + light_dir);

    let diffuse_strength = max(dot(in.world_normal, light_dir), 0.0);
    let diffuse_color = light.color * diffuse_strength;
    let specular_strength = pow(max(dot(in.world_normal, half_dir), 0.0), 32.0);
    let specular_color = specular_strength * light.color;

    let result = (ambient_color + diffuse_color + specular_color) * object_color.xyz;
    return vec4<f32>(result, object_color.a);
}
```

- `ambient_color` — the cheap fill light, 10% of the light color.
- `light_dir` — from this fragment to the light; normalize because the subtraction does not preserve length.
- `view_dir` — from this fragment to the eye.
- `half_dir` — the Blinn-Phong shortcut.
- `diffuse_strength` — `max(..., 0.0)` prevents negative light.
- `specular_strength` — raised to 32; `pow` of a clamped base avoids `NaN`.
- `(ambient + diffuse + specular)` is a light color, multiplied by the texture; diffuse and specular could exceed 1 and clamp at the output.
- Alpha comes straight from the texture.

> **Rust for C++** — WGSL is a small language with no implicit conversions: `0.1` is abstract float, `32.0` must be written as a float, and `dot`/`pow` are free functions, not methods.

### 10.21 The light's own shader

```wgsl
@vertex
fn vs_main(model: VertexInput) -> VertexOutput {
    let scale = 0.25;
    var out: VertexOutput;
    out.clip_position =
        camera.view_proj * vec4<f32>(model.position * scale + light.position, 1.0);
    out.color = light.color;
    return out;
}
```

- `model.position * scale` shrinks the cube.
- `+ light.position` moves it to the light, in world space.
- The camera's `view_proj` then projects it like any other geometry.
- `light.wgsl` also declares `Camera` and `Light`; a mismatch with the Rust structs puts the light in the wrong place.

---

## Putting it together

```
update():  camera matrix -> camera_buffer
           rotate light   -> light_buffer

render():  acquire image, begin pass (clear color + depth)
             set light pipeline  -> draw light cube
             set main pipeline   -> draw 100 instanced cubes
           submit, present
```

The light buffer is written on the CPU and read by both shaders.

## Run it

The grid of textured cubes is lit from one side, with a small white cube orbiting overhead. The lit face changes as the light moves; faces away from it keep the 10% ambient fill.

| Symptom | Cause |
|---|---|
| Everything black | Light bind group missing from the pipeline layout, or group 2 never set |
| Light cube invisible | `light.wgsl` struct order differs from `LightUniform`, or its pipeline layout groups are swapped |
| Lit side does not rotate with the cube | Normal matrix missing; normals passed through untransformed |
| Highlights look flat from every angle | `view_position` not in the camera uniform, or camera visibility still `VERTEX` |
| Shader validation error at pipeline creation | Group numbers in WGSL do not match the pipeline layout order |

## Web notes

- The wasm build uses `wgpu::Backends::GL`; nothing else differs for lighting.
- `#[cfg(target_arch = "wasm32")]` around the instance and shader setup is the same pattern as earlier chapters.

## Exercises

1. Change `light.color` to `[1.0, 0.4, 0.2]` and watch the ambient and diffuse terms tint together.
2. Raise the specular exponent to 128, then lower it to 4.
3. Add attenuation: `let d = length(light.position - in.world_position); let att = 1.0 / (1.0 + 0.1 * d * d);` and multiply diffuse and specular by it.
4. Draw a second light by making the light buffer an array and looping over it in the fragment shader. Mind the 16-byte stride per element.

## What's next

The cubes are lit, but their surfaces are still flat: the model's normals are per vertex and the texture carries no surface detail. Chapter 11 samples a normal map and builds a tangent-space basis so the lighting reacts to the texture.

---

[← Previous: Model Loading](../beginner/09-models.md) · [Next: Normal Mapping →](11-normals.md)
