# Normal Mapping

**Code:** [upstream crate](https://github.com/sotrh/learn-wgpu/tree/master/code/intermediate/tutorial11-normals) · **Upstream chapter:** [Normal Mapping](https://sotrh.github.io/learn-wgpu/intermediate/tutorial11-normals/)

## What this chapter adds

The bricks light like smooth stone because the model has one normal per vertex and almost no geometry. A normal map stores a normal per texel, so a flat quad can light like a brick wall. You sample that map in the fragment shader and use it in place of the interpolated vertex normal.

The catch is coordinate space: the sampled normal points along the surface, not the world. You build a tangent-space basis per vertex, then transform the light and the eye into that space so the dot products line up.

## Before you start

- Lighting: `light_bind_group`, `camera_bind_group`, and the ambient + diffuse + specular computation in `shader.wgsl`.
- Model loading: `ModelVertex`, `Material`, and `load_model` in `resources.rs`.
- Textures: `Texture::from_bytes`, the sampler, and the bind group layout at group 0.
- Instancing: `InstanceRaw` carries a `normal` matrix used to rotate normals into world space.

## Theory

### 11.1 A normal map is data, not color

Each texel stores a normal vector in its red, green and blue channels. A normal that points straight out of the surface is `(0, 0, 1)`; stored in an 8-bit texture that becomes `(0.5, 0.5, 1.0)`, which is why normal maps look blue. Decode with `xyz * 2.0 - 1.0` to get the vector back.

The vector length should be 1, but 8-bit quantisation and texture filtering both move it off the unit sphere. Normalize before any lighting dot product.

### 11.2 Tangent space

Vertex normals are stored in model space and rotated into world space by the instance normal matrix. Normal-map texels are in **tangent space**: a frame attached to the surface, with `+Z` along the surface normal, `+X` along increasing `u`, and `+Y` along increasing `v`.

This is what makes one brick map reusable on any wall at any orientation: the map says "up and to the right relative to this surface", not "north in the world".

### 11.3 Tangent, bitangent, normal

Three unit vectors form the basis:

```
            N  (surface normal, +Z)
            │
            │        B  (+V, bitangent)
            │      ╱
            │    ╱
            └──╱──────────  T  (+U, tangent)
```

- **T** — tangent, perpendicular to `N`, pointing along `+u`.
- **B** — bitangent (binormal), perpendicular to both, pointing along `+v`.
- **N** — the vertex normal you already have.

OBJ files do not store T and B, so you derive them from the geometry. glTF and some FBX files do store them.

![A tangent-space normal decoded from a texture and rotated into world space by the TBN basis.](../assets/diagrams/ch11-tbn.svg){ .diagram }

<span class="figure-caption">A direction stored in a texture, rotated into the space the lighting math uses.</span>

### 11.4 Which direction to transform

The matrix with `T`, `B`, `N` as columns maps tangent space into world space. Its transpose maps world space into tangent space.

The shader uses the transpose and pushes the light position and eye position into tangent space. The alternative — transforming every sampled normal into world space — needs the same matrix, but the inverse-transpose of the model matrix too. Staying in tangent space reuses one per-vertex matrix and one interpolated vector.

### 11.5 Deriving tangents from triangles

For a triangle with positions `p0,p1,p2` and UVs `uv0,uv1,uv2`, the edges satisfy

```
dp1 = duv1.x * T + duv1.y * B
dp2 = duv2.x * T + duv2.y * B
```

Solving that 2×2 system gives `T` and `B`. A vertex is shared by several triangles, so each triangle contributes its result and the code averages at the end. Averaging keeps the basis smooth across the mesh instead of faceted.

### 11.6 Normal maps are linear data

Color textures are stored as sRGB and the GPU converts them to linear when sampled. A normal map is not color; the conversion would bend the vectors. Create normal textures with `Rgba8Unorm` and keep the sRGB format for diffuse textures.

## The code, in order

### 11.7 Two more vertex attributes

```rust
#[repr(C)]
#[derive(Copy, Clone, Debug, bytemuck::Pod, bytemuck::Zeroable)]
pub struct ModelVertex {
    pub position: [f32; 3],
    pub tex_coords: [f32; 2],
    pub normal: [f32; 3],
    pub tangent: [f32; 3],
    pub bitangent: [f32; 3],
}
```

- `tangent`, `bitangent` — filled in after loading, not by the OBJ parser.
- `#[repr(C)]` — the struct is uploaded raw; field order is the memory layout.

```rust
                wgpu::VertexAttribute {
                    offset: mem::size_of::<[f32; 8]>() as wgpu::BufferAddress,
                    shader_location: 3,
                    format: wgpu::VertexFormat::Float32x3,
                },
                wgpu::VertexAttribute {
                    offset: mem::size_of::<[f32; 11]>() as wgpu::BufferAddress,
                    shader_location: 4,
                    format: wgpu::VertexFormat::Float32x3,
                },
```

- Offsets 8 and 11 floats — after position, UV and normal, so 32 and 44 bytes into each vertex.
- `shader_location: 3` / `4` — must match `@location(3)` and `@location(4)` in the shader.
- `array_stride` stays `size_of::<ModelVertex>()`, now 56 bytes.

### 11.8 The material holds a second texture

```rust
pub struct Material {
    pub name: String,
    pub diffuse_texture: texture::Texture,
    pub normal_texture: texture::Texture,
    pub bind_group: wgpu::BindGroup,
}
```

- `normal_texture` — owns its own view and sampler, like the diffuse texture.
- `Material::new` builds the bind group; it gains a parameter for the normal texture.

```rust
                wgpu::BindGroupEntry {
                    binding: 2,
                    resource: wgpu::BindingResource::TextureView(&normal_texture.view),
                },
                wgpu::BindGroupEntry {
                    binding: 3,
                    resource: wgpu::BindingResource::Sampler(&normal_texture.sampler),
                },
```

- Bindings 0 and 1 stay diffuse view and sampler.
- Bindings 2 and 3 — the normal map and its sampler, same group 0, so no new bind group is bound at draw time.

### 11.9 The layout needs matching entries

```rust
        wgpu::BindGroupLayoutEntry {
            binding: 2,
            visibility: wgpu::ShaderStages::FRAGMENT,
            ty: wgpu::BindingType::Texture {
                multisampled: false,
                sample_type: wgpu::TextureSampleType::Float { filterable: true },
                view_dimension: wgpu::TextureViewDimension::D2,
            },
            count: None,
        },
        wgpu::BindGroupLayoutEntry {
            binding: 3,
            visibility: wgpu::ShaderStages::FRAGMENT,
            ty: wgpu::BindingType::Sampler(wgpu::SamplerBindingType::Filtering),
            count: None,
        },
```

- The layout, the bind group, and the shader declarations must agree entry by entry; a mismatch is a validation error naming the binding.
- `visibility: FRAGMENT` — only `fs_main` reads these; the vertex stage is not allowed to.

### 11.10 Loading the map as linear data

```rust
    for m in obj_materials? {
        let diffuse_texture = load_texture(&m.diffuse_texture, false, device, queue).await?;
        let normal_texture = load_texture(&m.normal_texture, true, device, queue).await?;

        materials.push(model::Material::new(
            device,
            &m.name,
            diffuse_texture,
            normal_texture,
            layout,
        ));
    }
```

- `m.normal_texture` — the path from the `.mtl` file, `map_Bump` in most OBJ exports.
- `load_texture` takes an `is_normal_map` flag and passes it to `Texture::from_bytes`, then `from_image`.
- The flag only selects the texture format:

```rust
    let format = if is_normal_map {
        wgpu::TextureFormat::Rgba8Unorm
    } else {
        wgpu::TextureFormat::Rgba8UnormSrgb
    };
```

- `Rgba8Unorm` — sampled as-is, no gamma conversion.
- `Rgba8UnormSrgb` — the diffuse behavior from chapter 5.

### 11.11 Computing tangents

The vertex list starts with zeroed tangents:

```rust
            let mut vertices = (0..m.mesh.positions.len() / 3)
                .map(|i| model::ModelVertex {
                    position: [
                        m.mesh.positions[i * 3],
                        m.mesh.positions[i * 3 + 1],
                        m.mesh.positions[i * 3 + 2],
                    ],
                    tex_coords: [m.mesh.texcoords[i * 2], 1.0 - m.mesh.texcoords[i * 2 + 1]],
                    normal: [
                        m.mesh.normals[i * 3],
                        m.mesh.normals[i * 3 + 1],
                        m.mesh.normals[i * 3 + 2],
                    ],
                    // We'll calculate these later
                    tangent: [0.0; 3],
                    bitangent: [0.0; 3],
                })
                .collect::<Vec<_>>();

            let indices = &m.mesh.indices;
            let mut triangles_included = vec![0; vertices.len()];
```

- `tex_coords` — `1.0 - v` flips the OBJ UVs to match wgpu's texture coordinates.
- `tangent`, `bitangent` — zeroed here; the loop below fills them.
- `triangles_included` — per vertex, how many triangles contributed, used for the average.
- `indices` is the triangle list: every three entries are one triangle.

```rust
        for c in indices.chunks(3) {
            let v0 = vertices[c[0] as usize];
            let v1 = vertices[c[1] as usize];
            let v2 = vertices[c[2] as usize];

            let pos0: cgmath::Vector3<_> = v0.position.into();
            let pos1: cgmath::Vector3<_> = v1.position.into();
            let pos2: cgmath::Vector3<_> = v2.position.into();

            let uv0: cgmath::Vector2<_> = v0.tex_coords.into();
            let uv1: cgmath::Vector2<_> = v1.tex_coords.into();
            let uv2: cgmath::Vector2<_> = v2.tex_coords.into();

            let delta_pos1 = pos1 - pos0;
            let delta_pos2 = pos2 - pos0;
            let delta_uv1 = uv1 - uv0;
            let delta_uv2 = uv2 - uv0;
```

- `chunks(3)` — walks the index buffer one triangle at a time.
- `.into()` — converts `[f32; 3]` / `[f32; 2]` into `cgmath::Vector3` / `Vector2`, which implement subtraction.
- `delta_*` — the two edges in position and in UV space.

```rust
            let r = 1.0 / (delta_uv1.x * delta_uv2.y - delta_uv1.y * delta_uv2.x);
            let tangent = (delta_pos1 * delta_uv2.y - delta_pos2 * delta_uv1.y) * r;
            let bitangent = (delta_pos2 * delta_uv1.x - delta_pos1 * delta_uv2.x) * -r;
```

- `r` — reciprocal of the UV-space determinant; a degenerate UV triangle divides by zero.
- `tangent`, `bitangent` — the solved basis vectors for this triangle.
- The negation on `bitangent` — flips it so right-handed normal maps match wgpu's texture coordinate system.

```rust
            vertices[c[0] as usize].tangent =
                (tangent + cgmath::Vector3::from(vertices[c[0] as usize].tangent)).into();
            // ... c[1] and c[2], and the same three lines for bitangent

            triangles_included[c[0] as usize] += 1;
            triangles_included[c[1] as usize] += 1;
            triangles_included[c[2] as usize] += 1;
```

- Every vertex of the triangle accumulates the triangle's basis.
- `triangles_included` records how many contributions each vertex received.

```rust
        for (i, n) in triangles_included.into_iter().enumerate() {
            let denom = 1.0 / n as f32;
            let v = &mut vertices[i];
            v.tangent = (cgmath::Vector3::from(v.tangent) * denom).into();
            v.bitangent = (cgmath::Vector3::from(v.bitangent) * denom).into();
        }
```

- `denom` — `1 / count`, so the sum becomes an average.
- `&mut vertices[i]` — one mutable borrow at a time; no aliasing.

### 11.12 The shader's vertex interface

```wgsl
struct VertexInput {
    @location(0) position: vec3<f32>,
    @location(1) tex_coords: vec2<f32>,
    @location(2) normal: vec3<f32>,
    @location(3) tangent: vec3<f32>,
    @location(4) bitangent: vec3<f32>,
}

struct VertexOutput {
    @builtin(position) clip_position: vec4<f32>,
    @location(0) tex_coords: vec2<f32>,
    @location(1) tangent_position: vec3<f32>,
    @location(2) tangent_light_position: vec3<f32>,
    @location(3) tangent_view_position: vec3<f32>,
}
```

- Locations 3 and 4 — the attributes added in 11.7.
- `tangent_position` — this vertex, in tangent space.
- `tangent_light_position`, `tangent_view_position` — the light and eye, transformed in the vertex shader and interpolated; moving them is cheaper than transforming the normal per fragment.

### 11.13 Building the tangent matrix

```wgsl
    let world_normal = normalize(normal_matrix * model.normal);
    let world_tangent = normalize(normal_matrix * model.tangent);
    let world_bitangent = normalize(normal_matrix * model.bitangent);
    let tangent_matrix = transpose(mat3x3<f32>(
        world_tangent,
        world_bitangent,
        world_normal,
    ));
```

- `normal_matrix` — the per-instance 3×3 rotation from `InstanceRaw`; it rotates the basis out of model space.
- `mat3x3<f32>(a, b, c)` — arguments are **columns**, so this matrix maps tangent space to world space.
- `transpose(...)` — inverts a rotation, so the result maps world space to tangent space.

### 11.14 Transforming what the fragment shader needs

```wgsl
    let world_position = model_matrix * vec4<f32>(model.position, 1.0);

    var out: VertexOutput;
    out.clip_position = camera.view_proj * world_position;
    out.tex_coords = model.tex_coords;
    out.tangent_position = tangent_matrix * world_position.xyz;
    out.tangent_view_position = tangent_matrix * camera.view_pos.xyz;
    out.tangent_light_position = tangent_matrix * light.position;
    return out;
```

- `world_position` — still needed for the clip-space position.
- `tangent_position` — the vertex moved into the surface's frame.
- `tangent_view_position`, `tangent_light_position` — the same transformation applied to the two points the lighting needs.
- A `mat3x3` applies rotation only. The light and eye go through the same rotation, so the differences used for lighting stay consistent.

### 11.15 Sampling the normal

```wgsl
@group(0) @binding(2)
var t_normal: texture_2d<f32>;
@group(0) @binding(3)
var s_normal: sampler;
```

- Must match the layout from 11.9 and the bind group from 11.8.

```wgsl
    let object_color: vec4<f32> = textureSample(t_diffuse, s_diffuse, in.tex_coords);
    let object_normal: vec4<f32> = textureSample(t_normal, s_normal, in.tex_coords);

    let tangent_normal = object_normal.xyz * 2.0 - 1.0;
    let light_dir = normalize(in.tangent_light_position - in.tangent_position);
    let view_dir = normalize(in.tangent_view_position - in.tangent_position);
    let half_dir = normalize(view_dir + light_dir);
```

- `object_normal` — the raw texel, channels in `[0, 1]`.
- `* 2.0 - 1.0` — decodes to `[-1, 1]`, the actual vector.
- `light_dir`, `view_dir` — computed in tangent space, matching the normal's space.
- `half_dir` — the Blinn-Phong halfway vector, also in tangent space.

```wgsl
    let diffuse_strength = max(dot(tangent_normal, light_dir), 0.0);
    let specular_strength = pow(max(dot(tangent_normal, half_dir), 0.0), 32.0);
```

- Both dot products now measure the perturbed normal, so brick grooves go dark and raised areas catch the highlight.
- `tangent_normal` is normalized only if the map's vectors are unit length; with filtering they drift, so `normalize(tangent_normal)` is the safe form.

## Putting it together

```
cube.obj + .mtl ─▶ load_model ─┬─ diffuse.png  ─▶ Rgba8UnormSrgb ─┐
                               ├─ normal.png   ─▶ Rgba8Unorm     ├─▶ Material::bind_group (group 0)
                               └─ tangents per vertex ────────────┘
                                          │
                        instance normal matrix ─▶ VS: TBN transpose
                                          │
             VS outputs: tangent_position, tangent_light_position, tangent_view_position
                                          │
                        FS: sample normal → decode → dot with tangent-space light/view
```

- One draw call, one material bind group; the extra cost is two vertex attributes and one texture fetch.
- The tangent basis is computed once at load time.

## Run it

The brick cubes should light like rough brick: dark mortar lines, highlights on the raised faces, and the effect follows the bricks as the cubes rotate.

Common failures:

| Symptom | Cause |
|---|---|
| Lighting looks inverted or the surface faces the wrong way | Bitangent sign; check the `-r` and the UV `1.0 - v` flip. |
| Validation error naming binding 2 or 3 | Bind group layout, bind group and shader declarations disagree. |
| Normal map looks washed out or too harsh | The texture was created as sRGB instead of `Rgba8Unorm`. |
| Everything is black | Tangents are all zero; the tangent loop did not run or indices are empty. |
| Fine detail shimmers at distance | No mipmaps; the map is sampled at full resolution. |

## Web notes

- Nothing in this chapter is platform-specific; the normal map loads through the same `load_texture` path as the diffuse texture.
- On wasm, `resources.rs` fetches the image with `reqwest` instead of `std::fs`; the `cfg` blocks are already there and unchanged.
- WebGL2 (`Backends::GL`) supports the same texture formats; no feature flag is needed.

## Exercises

1. **Debug view.** Return `vec4<f32>(tangent_normal * 0.5 + 0.5, 1.0)` from the fragment shader to see the decoded normal as color.
2. **Normalize.** Wrap `tangent_normal` in `normalize(...)` and compare the specular highlight on a large flat wall.
3. **Swap materials.** This chapter's crate bundles a cobblestone diffuse and normal map; build a `Material` from `res/cobble-*.png` and draw with `draw_model_instanced_with_material`.
4. **Break it on purpose.** Set `bitangent` to zero in the vertex shader and describe what happens to the lighting.

## What's next

The camera still only moves forward, back and sideways. [Chapter 12](12-camera.md) tracks mouse motion, so you can look around.

---

[← Previous: Working with Lights](10-lighting.md) · [Next: A Better Camera →](12-camera.md)
