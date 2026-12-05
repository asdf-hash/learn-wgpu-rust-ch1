# High Dynamic Range Rendering

**Code:** [upstream crate](https://github.com/sotrh/learn-wgpu/tree/master/code/intermediate/tutorial13-hdr) · **Upstream chapter:** [High Dynamic Range Rendering](https://sotrh.github.io/learn-wgpu/intermediate/tutorial13-hdr/)

## What this chapter adds

The scene renders into an `Rgba16Float` texture; a fullscreen pass tone-maps it onto the
sRGB surface. An HDR sky is decoded, converted to a cubemap by a compute shader, drawn as
a skybox, and sampled for reflections.

## Before you start

- `render` draws into the surface view; `create_render_pipeline` builds every pipeline.
- `CameraUniform` carries `view_position` and `view_proj`.
- Lighting happens in world space; vertices carry `tangent`/`bitangent` for the TBN basis.
- `texture::Texture` wraps a texture, view and sampler.
- The surface format is the first sRGB format the adapter reports.

## Theory

### 13.1 Eight bits clip highlights

8-bit channels store `0.0..=1.0`, so a pixel at brightness 1.0 and one at 100.0 both end up
white. Lighting still produces values above 1.0; the framebuffer discards them.

![Scene into a floating point target, tone mapped to the surface, with the environment cubemap path.](../assets/diagrams/ch13-hdr.svg){ .diagram }

<span class="figure-caption">Render wide and float, then compress to the 8-bit surface.</span>

### 13.2 Render wide, then compress

Keep the scene in a format that holds values above 1.0, and map to the display range at the
end:

```
scene ──▶ HdrPipeline texture (Rgba16Float, can store > 1.0)
              │
              └── tonemap pass ──▶ surface (Bgra8UnormSrgb, 0.0..=1.0)
```

`Rgba16Float` is a half float: range for highlights, precision for darks. The surface stays
8-bit sRGB because not every swap chain accepts float formats.

- Scene pipelines target `hdr.format()`, not `config.format`.
- The HDR texture needs `RENDER_ATTACHMENT` (draw into) and `TEXTURE_BINDING` (read in the
  tonemap pass).

### 13.3 Tone mapping

Tone mapping compresses `0.0..∞` into `0.0..=1.0`. This chapter uses the ACES filmic curve:
two 3×3 matrices and a rational function, so highlights roll off instead of clipping to
white.

Exposure belongs here: multiply the HDR color before the curve.

### 13.4 Bloom is a post-process on the same buffer

This chapter has no bloom. It would run before tonemapping:

1. **Threshold** — copy pixels above a cutoff into a smaller buffer.
2. **Blur** — horizontal, then vertical (separable Gaussian; two passes, not N×N taps).
3. **Composite** — add the blur back, then tone-map.

### 13.5 Environment maps: equirectangular and cube

An HDR environment map is usually **equirectangular**: a sphere unwrapped onto a rectangle,
longitude to `x`, latitude to `y`.

```
        +--------+   top edge    = north pole
        |        |   middle row  = equator
        |        |   left/right  = ±180° longitude
        +--------+   bottom edge = south pole
```

Sampling it per pixel needs `atan2`/`asin`. A **cubemap** stores six square faces
(+X, −X, +Y, −Y, +Z, −Z) that the GPU samples with one direction vector, so the image is
converted once at startup. A cubemap is a 2D texture with six array layers and a `Cube`
view; storage views cannot be `Cube`, so the conversion writes `D2Array` layers.

### 13.6 Compute passes

A compute pipeline is a shader, a layout and an entry point; no vertex data, no attachments.

```rust
pass.dispatch_workgroups(groups_x, groups_y, groups_z);
```

That launches a 3D grid of **workgroups**, each running `@workgroup_size(x, y, z)`
invocations that read `@builtin(global_invocation_id)`. This shader uses `16×16×1`, with
`z` selecting the face.

- Only compute can write a **storage texture**.
- `textureSample` needs derivatives and is not allowed here; use `textureLoad` with integer
  coordinates.

### 13.7 Reconstructing a view ray

The skybox is not geometry. One triangle covers the screen; the fragment shader turns each
pixel into a direction:

1. Take the clip position with `z = 1.0` (far plane).
2. Multiply by the inverse projection to get a point on the view ray.
3. Divide by `w`, rotate by the inverse view matrix.

Transposing the view matrix is enough for directions: with `w = 0.0`, the translation in
the transpose is ignored. The sky sits at the far plane, so the pipeline uses
`CompareFunction::LessEqual` and passes only where nothing closer was drawn.

### 13.8 Reflections

```wgsl
let world_reflect = reflect(-view_dir, world_normal);
let reflection = textureSample(env_map, env_sampler, world_reflect).rgb;
```

`view_dir` points from surface to camera; `reflect` wants the incoming direction, hence the
negation. Adding the sample with a small weight fakes glossy reflections.

## The code, in order

### 13.9 The HDR pipeline struct

```rust
pub struct HdrPipeline {
    pipeline: wgpu::RenderPipeline,
    bind_group: wgpu::BindGroup,
    texture: texture::Texture,
    width: u32,
    height: u32,
    format: wgpu::TextureFormat,
    layout: wgpu::BindGroupLayout,
}
```

- `pipeline` — the tonemap pass; one triangle, no vertex buffers.
- `bind_group` — the HDR texture and sampler, as the tonemap shader sees them.
- `texture` — the scene's render target; owns view and sampler.
- `format` — `Rgba16Float`, exposed so scene pipelines can target it.
- `layout` — kept so `resize` can rebuild the bind group.

### 13.10 Creating the render target

```rust
let format = wgpu::TextureFormat::Rgba16Float;

let texture = texture::Texture::create_2d_texture(
    device,
    width,
    height,
    format,
    wgpu::TextureUsages::TEXTURE_BINDING | wgpu::TextureUsages::RENDER_ATTACHMENT,
    wgpu::FilterMode::Nearest,
    Some("Hdr::texture"),
);
```

- `Rgba16Float` — half floats; `Rgba32Float` needs extra features for rendering.
- `TEXTURE_BINDING` — sampled by the tonemap shader.
- `RENDER_ATTACHMENT` — the scene pass draws into it.
- `Nearest` — the tonemap samples exact pixel centers.

### 13.11 Binding it to the tonemap shader

```rust
let layout = device.create_bind_group_layout(&wgpu::BindGroupLayoutDescriptor {
    label: Some("Hdr::layout"),
    entries: &[
        wgpu::BindGroupLayoutEntry {
            binding: 0,
            visibility: wgpu::ShaderStages::FRAGMENT,
            ty: wgpu::BindingType::Texture {
                sample_type: wgpu::TextureSampleType::Float { filterable: true },
                view_dimension: wgpu::TextureViewDimension::D2,
                multisampled: false,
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

- `binding: 0` — the HDR texture as a 2D float texture.
- `binding: 1` — the sampler; `Filtering` matches the filterable sample type.

The bind group fills the slots with the texture view and sampler.

### 13.12 The tonemap pipeline

```rust
let pipeline = create_render_pipeline(
    device,
    &pipeline_layout,
    config.format.add_srgb_suffix(),
    None,
    &[],
    wgpu::PrimitiveTopology::TriangleList,
    shader,
);
```

- `add_srgb_suffix()` — must match the sRGB view created in `render`.
- `None` — no depth; the pass covers the screen.
- `&[]` — no vertex buffers; `vs_main` builds the triangle from `vertex_index`.
- `TriangleList` — one triangle, three vertices.

`create_render_pipeline` now takes `topology` and sets depth compare to `LessEqual`, so the
sky at `z = 1.0` passes a cleared depth buffer.

### 13.13 Presenting the tone-mapped image

```rust
pub fn process(&self, encoder: &mut wgpu::CommandEncoder, output: &wgpu::TextureView) {
    let mut pass = encoder.begin_render_pass(&wgpu::RenderPassDescriptor {
        label: Some("Hdr::process"),
        color_attachments: &[Some(wgpu::RenderPassColorAttachment {
            view: output,
            resolve_target: None,
            ops: Operations {
                load: wgpu::LoadOp::Load,
                store: wgpu::StoreOp::Store,
            },
            depth_slice: None,
        })],
        depth_stencil_attachment: None,
        occlusion_query_set: None,
        timestamp_writes: None,
        multiview_mask: None,
    });
    pass.set_pipeline(&self.pipeline);
    pass.set_bind_group(0, &self.bind_group, &[]);
    pass.draw(0..3, 0..1);
}
```

- `output` — the surface view handed in by `render`.
- `Load` — the triangle covers every pixel; clearing buys nothing.
- `draw(0..3, 0..1)` — three vertices, one instance.
- The pass borrows `encoder`; dropping it releases the borrow for `finish()`.

### 13.14 Resize rebuilds texture and bind group

`resize` recreates the texture, then the bind group, because the group holds the old view.
The pipeline and layout survive; only the resources change.

### 13.15 The tonemap shader

```wgsl
fn aces_tone_map(hdr: vec3<f32>) -> vec3<f32> {
    let m1 = mat3x3(
        0.59719, 0.07600, 0.02840,
        0.35458, 0.90834, 0.13383,
        0.04823, 0.01566, 0.83777,
    );
    let m2 = mat3x3(
        1.60475, -0.10208, -0.00327,
        -0.53108,  1.10813, -0.07276,
        -0.07367, -0.00605,  1.07602,
    );
    let v = m1 * hdr;
    let a = v * (v + 0.0245786) - 0.000090537;
    let b = v * (0.983729 * v + 0.4329510) + 0.238081;
    return clamp(m2 * (a / b), vec3(0.0), vec3(1.0));
}
```

- `m1`, `m2` — ACES input and output transforms.
- `a / b` — the filmic curve; mid-tones stay, highlights compress.
- `clamp` — the surface cannot store more than 1.0.

```wgsl
@vertex
fn vs_main(@builtin(vertex_index) vi: u32) -> VertexOutput {
    var out: VertexOutput;
    out.uv = vec2<f32>(f32((vi << 1u) & 2u), f32(vi & 2u));
    out.clip_position = vec4<f32>(out.uv * 2.0 - 1.0, 0.0, 1.0);
    out.uv.y = 1.0 - out.uv.y;
    return out;
}
```

- `vi << 1u & 2u` — 0, 2, 0 for indices 0, 1, 2; `vi & 2u` — 0, 0, 2.
- `uv * 2.0 - 1.0` — maps `(0,0)..(1,1)` to `(-1,-1)..(1,1)`; the triangle overhangs and is
  clipped.
- `1.0 - uv.y` — texture rows run top-down, clip space bottom-up.

The fragment shader samples with that UV and returns
`vec4(aces_tone_map(hdr.rgb), hdr.a)`.

### 13.16 Rendering into the HDR texture

```rust
color_attachments: &[Some(wgpu::RenderPassColorAttachment {
    view: self.hdr.view(),
    resolve_target: None,
    ops: wgpu::Operations {
        load: wgpu::LoadOp::Clear(wgpu::Color {
            r: 0.1,
            g: 0.2,
            b: 0.3,
            a: 1.0,
        }),
        store: wgpu::StoreOp::Store,
    },
    depth_slice: None,
})],
```

- `self.hdr.view()` — the scene pass targets the HDR texture.
- The clear color lands in a float texture; values above 1.0 are legal.
- `self.hdr.process(&mut encoder, &view)` then tone-maps into the surface view.

### 13.17 The surface view must be sRGB

```rust
let config = wgpu::SurfaceConfiguration {
    // ...
    view_formats: vec![surface_format.add_srgb_suffix()],
    // ...
};
```

```rust
let view = output.texture.create_view(&wgpu::TextureViewDescriptor {
    format: Some(self.config.format.add_srgb_suffix()),
    ..Default::default()
});
```

- `view_formats` — permits sRGB views of the surface texture.
- `format: Some(...)` — the tonemap writes through an sRGB view, so the GPU encodes linear
  values on store.
- Without both, WebGPU output looks too dark; pipelines must target the same format (13.12).

### 13.18 The camera gains inverse matrices

```rust
struct CameraUniform {
    view_position: [f32; 4],
    view: [[f32; 4]; 4],
    view_proj: [[f32; 4]; 4],
    inv_proj: [[f32; 4]; 4],
    inv_view: [[f32; 4]; 4],
}
```

```rust
fn update_view_proj(&mut self, camera: &camera::Camera, projection: &camera::Projection) {
    self.view_position = camera.position.to_homogeneous().into();
    let proj = projection.calc_matrix();
    let view = camera.calc_matrix();
    let view_proj = proj * view;
    self.view = view.into();
    self.view_proj = view_proj.into();
    self.inv_proj = proj.invert().unwrap().into();
    self.inv_view = view.transpose().into();
}
```

- `view` — world-to-view, needed by the sky's inverse step.
- `inv_proj` — clip-to-view; `invert()` returns `Option`, `unwrap` panics on a singular
  matrix.
- `inv_view` — view-to-world for directions; the transpose suffices because the shader
  passes `w = 0.0`.
- The OpenGL-to-wgpu z remap is gone; it distorted the sky.

Add the same three fields to `Camera` in `shader.wgsl`, `light.wgsl` and `sky.wgsl`.

### 13.19 Decoding HDR and building the cubemap

```rust
let hdr_loader = resources::HdrLoader::new(&device);
let sky_bytes = resources::load_binary("pure-sky.hdr").await?;
let sky_texture = hdr_loader.from_equirectangular_bytes(
    &device,
    &queue,
    &sky_bytes,
    1080,
    Some("Sky Texture"),
)?;
```

- `HdrLoader::new` — builds the compute pipeline once.
- `load_binary` — reads `OUT_DIR/res/pure-sky.hdr` natively, fetches it on the web.
- `1080` — edge length of each cube face.
- `?` — decode and GPU work can fail.

### 13.20 The compute pipeline

```rust
let equirect_to_cubemap =
    device.create_compute_pipeline(&wgpu::ComputePipelineDescriptor {
        label: Some("equirect_to_cubemap"),
        layout: Some(&pipeline_layout),
        module: &module,
        entry_point: Some("compute_equirect_to_cubemap"),
        compilation_options: Default::default(),
        cache: None,
    });
```

- `layout` — one bind group: source texture and destination storage texture.
- `entry_point` — names the kernel.
- No vertex/fragment state, no attachments.

The layout declares `binding: 0` as `Texture` (not filterable) and `binding: 1` as
`StorageTexture { access: WriteOnly, format: Rgba32Float, view_dimension: D2Array }`.

### 13.21 The cube texture and its two views

```rust
let dst = texture::CubeTexture::create_2d(
    device,
    dst_size,
    dst_size,
    self.texture_format,
    1,
    wgpu::TextureUsages::STORAGE_BINDING | wgpu::TextureUsages::TEXTURE_BINDING,
    wgpu::FilterMode::Nearest,
    label,
);
```

- `depth_or_array_layers: 6` — one layer per face.
- `STORAGE_BINDING` — written by compute.
- `TEXTURE_BINDING` — read by the sky and reflections.

`CubeTexture` makes a `Cube` view for sampling. The compute pass needs layers, so it makes a
second view:

```rust
let dst_view = dst.texture().create_view(&wgpu::TextureViewDescriptor {
    label,
    dimension: Some(wgpu::TextureViewDimension::D2Array),
    ..Default::default()
});
```

- `D2Array` — a storage texture cannot be viewed as `Cube`.
- Both views alias the same six layers; no copy.

### 13.22 Dispatching the conversion

```rust
let mut pass = encoder.begin_compute_pass(&wgpu::ComputePassDescriptor {
    label,
    timestamp_writes: None,
});

let num_workgroups = (dst_size + 15) / 16;
pass.set_pipeline(&self.equirect_to_cubemap);
pass.set_bind_group(0, &bind_group, &[]);
pass.dispatch_workgroups(num_workgroups, num_workgroups, 6);

drop(pass);
queue.submit([encoder.finish()]);
```

- `(dst_size + 15) / 16` — one workgroup per 16×16 block, rounded up.
- `6` — z selects the face.
- `drop(pass)` — releases the encoder borrow.
- `submit` — conversion runs once, at startup.

### 13.23 The conversion shader

```wgsl
@compute
@workgroup_size(16, 16, 1)
fn compute_equirect_to_cubemap(
    @builtin(global_invocation_id) gid: vec3<u32>,
) {
    if gid.x >= u32(textureDimensions(dst).x) {
        return;
    }

    let dst_dimensions = vec2<f32>(textureDimensions(dst));
    let cube_uv = vec2<f32>(gid.xy) / dst_dimensions * 2.0 - 1.0;

    let face = FACES[gid.z];
    let spherical = normalize(face.forward + face.right * cube_uv.x + face.up * cube_uv.y);
```

- `gid` — texel and layer to write.
- The bounds check — dispatch rounds up past the edge.
- `cube_uv` — `-1..1` across the face.
- `spherical` — direction from the face's basis.

```wgsl
    let inv_atan = vec2(0.1591, 0.3183);
    let eq_uv = vec2(atan2(spherical.z, spherical.x), asin(spherical.y)) * inv_atan + 0.5;
    let eq_pixel = vec2<i32>(eq_uv * vec2<f32>(textureDimensions(src)));

    var sample = textureLoad(src, eq_pixel, 0);
    textureStore(dst, gid.xy, gid.z, sample);
```

- `0.1591`, `0.3183` — `1/(2π)` and `1/π`.
- `textureLoad` — no derivatives in compute, so no `textureSample`.
- `textureStore(dst, coords, layer, value)` — writes one texel of one face.

`FACES` order: +X, −X, +Y, −Y, +Z, −Z, matching the layer order.

### 13.24 The sky pipeline and bind group

```rust
let sky_pipeline = {
    let layout = device.create_pipeline_layout(&wgpu::PipelineLayoutDescriptor {
        label: Some("Sky Pipeline Layout"),
        bind_group_layouts: &[Some(&camera_bind_group_layout), Some(&environment_layout)],
        immediate_size: 0,
    });
    let shader = wgpu::include_wgsl!("sky.wgsl");
    create_render_pipeline(
        &device,
        &layout,
        hdr.format(),
        Some(texture::Texture::DEPTH_FORMAT),
        &[],
        wgpu::PrimitiveTopology::TriangleList,
        shader,
    )
};
```

- group 0 — camera uniform, for the inverse matrices.
- group 1 — environment cubemap and sampler.
- `hdr.format()` — drawn before tonemapping.
- depth — `LessEqual` at the far plane, so geometry wins.

The scene pipeline layout grows a fourth group so the lit shader can sample the sky:

```rust
bind_group_layouts: &[
    Some(&texture_bind_group_layout),
    Some(&camera_bind_group_layout),
    Some(&light_bind_group_layout),
    Some(&environment_layout),
],
```

- Order must match WGSL: `@group(3)` is the environment.

### 13.25 The sky shader

```wgsl
@vertex
fn vs_main(@builtin(vertex_index) id: u32) -> VertexOutput {
    let uv = vec2<f32>(vec2<u32>(id & 1u, (id >> 1u) & 1u));
    var out: VertexOutput;
    out.clip_position = vec4(uv * 4.0 - 1.0, 1.0, 1.0);
    out.frag_position = out.clip_position;
    return out;
}
```

- `uv` — `(0,0)`, `(1,0)`, `(0,1)`.
- `* 4.0 - 1.0` — twice the screen size, edges off-screen.
- `z = 1.0` — far plane.

```wgsl
let view_pos_homogeneous = camera.inv_proj * in.clip_position;
let view_ray_direction = view_pos_homogeneous.xyz / view_pos_homogeneous.w;
var ray_direction = normalize((camera.inv_view * vec4(view_ray_direction, 0.0)).xyz);
let sample = textureSample(env_map, env_sampler, ray_direction);
```

- `inv_proj * clip` — unprojects the pixel to view space.
- `/ w` — undoes the perspective divide.
- `w = 0.0` — direction, not position; translation is ignored.
- `textureSample` on a cube — hardware picks the face.

### 13.26 Reflections in the lit shader

```wgsl
let world_tangent = normalize(in.world_tangent - dot(in.world_tangent, in.world_normal) * in.world_normal);
let world_bitangent = cross(in.world_normal, world_tangent);

let TBN = mat3x3(world_tangent, world_bitangent, in.world_normal);
let tangent_normal = object_normal.xyz * 2.0 - 1.0;
let world_normal = TBN * tangent_normal;
```

- Gram-Schmidt — tangent perpendicular to the normal.
- `cross(normal, tangent)` — right-handed basis.
- `* 2.0 - 1.0` — decodes `0..1` to `-1..1`.

```wgsl
let world_reflect = reflect(-view_dir, world_normal);
let reflection = textureSample(env_map, env_sampler, world_reflect).rgb;
let shininess = 0.1;

let result = (diffuse_color + specular_color) * object_color.xyz + reflection * shininess;
```

- `-view_dir` — `reflect` wants the incoming direction.
- `reflection` — sky along the reflected ray.
- `shininess` — constant weight; real PBR uses roughness.

All lighting is in world space; mixing spaces misaligns the reflection.

## Putting it together

Startup:

```
load pure-sky.hdr
  └─ decode to Rgba32Float 2D texture
  └─ compute pass, 6 layers  ──▶ cube texture (Rgba32Float)
  └─ environment bind group (Cube view + sampler)

State::new
  └─ HDR texture + tonemap pipeline
  └─ scene pipeline targeting hdr.format()
  └─ sky pipeline targeting hdr.format()
```

Every frame:

```
render()
 ├─ acquire surface image
 ├─ scene pass  ──▶ hdr.texture   (models, light, sky, depth test)
 └─ hdr.process ──▶ surface view  (fullscreen ACES tonemap)
 └─ present
```

## Run it

```sh
cargo run
```

The models reflect the sky, and the sun and clouds keep their shape instead of turning
white.

| Symptom | Likely cause |
|---|---|
| Output too dark | Surface view is not sRGB, or the pipeline targets the non-sRGB format. |
| All white sky | HDR decode failed; check the asset path. |
| Black sky, bright models | Sky pipeline or environment bind group missing from the pass. |
| `Texture format is not filterable` | Filtering sampler on `Rgba32Float`; use `NonFiltering`. |
| Sky hidden behind everything | Depth compare is `Less`, or `z` is not 1.0. |
| Reflection offset from the surface | Shader mixes tangent-space and world-space vectors. |

## Web notes

- Backend is `BROWSER_WEBGPU`; no WebGL fallback, because WebGL2 has no compute.
- HDR decoding on wasm uses `read_image_native()`.
- The sRGB view workaround matters most on WebGPU, which cannot use an sRGB surface format.
- Assets are fetched over HTTP instead of the filesystem.

## Exercises

1. **Exposure.** Multiply `hdr.rgb` by 2.0 before `aces_tone_map`; then make it a uniform.
2. **Compare curves.** Swap ACES for Reinhard (`c / (1.0 + c)`). Which keeps more detail?
3. **Stronger reflections.** Raise `shininess`, lower the diffuse term. Where does it stop
   looking like metal?
4. **Bloom.** Threshold into a half-resolution `Rgba16Float` texture, blur horizontally and
   vertically, add before tonemapping.

## Where next

The upstream showcase continues with mipmaps, text, stencil and compute particles. Start
from the [index](../index.md).

---

[← Previous: A Better Camera](12-camera.md) · [Back to the index](../index.md)
