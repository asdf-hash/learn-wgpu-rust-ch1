# Model Loading

**Code:** [upstream crate](https://github.com/sotrh/learn-wgpu/tree/master/code/beginner/tutorial9-models) · **Upstream chapter:** [Model Loading](https://sotrh.github.io/learn-wgpu/beginner/tutorial9-models/)

## What this chapter adds

Geometry stops being hardcoded. The crate gains a `model.rs` module (vertex type, mesh,
material, loading, drawing), a `resources.rs` module (file access), a build script that
copies assets into Cargo's output directory, and a `Model` loaded from `cube.obj`. Each material
brings its own texture and bind group. When you are done, the 10×10 grid shows textured
cubes instead of quads.

## Before you start

- **`State` owns geometry directly.** The hardcoded `Vertex` struct, `vertex_buffer`,
  `index_buffer`, `num_indices` and the single `diffuse_bind_group` are replaced here.
- **`texture::Texture`** from chapter 5: `from_bytes` decodes an image and uploads it, and
  `texture_bind_group_layout` already describes a texture plus sampler.
- **Instancing** put the instance buffer at vertex slot 1 and exposed
  `InstanceRaw::desc()`.
- **The depth buffer** from chapter 8 stays as it is; a loaded mesh needs it more than the
  quads did.

## Theory

### 9.1 What a mesh file contains

An `.obj` file stores three flat arrays and faces that index into them:

```text
v  -1.0  1.0  1.0        positions: [x, y, z,  x, y, z,  ...]
vt  0.0  0.0             texcoords: [u, v,  u, v,  ...]
vn  0.0  1.0  0.0        normals:   [x, y, z,  ...]
f  1/1/1  2/2/1  3/3/1   face: three vertices, each (position/uv/normal) index
```

A file may hold several objects and several materials. The `.mtl` file next to it names
texture files per material. The loader expands this into one vertex per unique
position/UV/normal combination and a `u32` index list per mesh.

![A mesh file parsed into a model of meshes, each with a material that becomes a bind group.](../assets/diagrams/ch9-model.svg){ .diagram }

<span class="figure-caption">The file becomes a model of meshes; each mesh draws with its material's bind group.</span>

### 9.2 Meshes and materials are separate lists

A **mesh** is geometry: a vertex buffer, an index buffer, and the number of indices. A
**material** is appearance: a texture and the bind group that exposes it.

They are stored in two `Vec`s because several meshes can share one material, and one
model can contain several meshes. `Mesh::material` is an index into the material list, not
a copy of the material.

### 9.3 The vertex layout changes

The old vertex had position and color. A model vertex has position, UV and normal:

| Attribute | Location | Offset | Format | Bytes |
|---|---|---|---|---|
| position | 0 | 0 | `Float32x3` | 12 |
| tex_coords | 1 | 12 | `Float32x2` | 8 |
| normal | 2 | 20 | `Float32x3` | 12 |

The stride is 32 bytes, the sum of the three. Normals are loaded now and used in chapter
10; declaring them here keeps the layout stable across chapters.

`Vertex` also stops being a struct and becomes a **trait**. A pipeline can then ask any
vertex type for its layout with `V::desc()`, which matters once there is more than one
vertex type in the same program.

### 9.4 Where files are at runtime

`include_bytes!` needs a file name known at compile time, which a model's textures are not.
Reading a relative path depends on the working directory: `cargo run` and a double-clicked
binary disagree.

The crate solves both with a build script that copies `res/` into Cargo's output directory
and a path built from `OUT_DIR`, which is baked into the binary at compile time:

```text
res/cube.obj ──build.rs──▶ $OUT_DIR/res/cube.obj ◀── Path::new(env!("OUT_DIR"))/res/cube.obj
```

### 9.5 Drawing belongs to the render pass

`Mesh` holds buffers, not behavior. Instead of methods on `Model`, the crate adds a trait
implemented for `wgpu::RenderPass`, so a pass can call `draw_model_instanced(&model, ...)`.
The trait borrows the model for as long as the pass lives; that is what the lifetime
parameters express.

## The code, in order

`// ...` marks unchanged code.

### 9.6 Dependencies and the build script

```toml
[dependencies]
tobj = { version = "3.2", default-features = false, features = ["async"] }

[build-dependencies]
anyhow = "1.0"
fs_extra = "1.2"
glob = "0.3"
```

- Only the new entries are shown; the dependencies from chapters 1-8 stay.
- `tobj` parses `.obj`/`.mtl`; the `async` feature allows an async material loader, which
  the web build needs.
- `build-dependencies` are compiled for the host and run before the crate.
- `glob` is listed upstream but the build script below does not use it.

`build.rs`, next to `Cargo.toml`, with `anyhow::*`, `fs_extra` and `std::env` imported:

```rust
fn main() -> Result<()> {
    println!("cargo:rerun-if-changed=res/*");

    let mut copy_options = CopyOptions::new();
    copy_options.overwrite = true;
    let paths_to_copy = vec!["res/"];

    let out_dir = env::var("OUT_DIR")?;
    copy_items(&paths_to_copy, out_dir, &copy_options)?;

    Ok(())
}
```

- `rerun-if-changed` makes Cargo rerun the script when an asset changes.
- `OUT_DIR` — the profile-specific build directory, read while building.
- `copy_items` and `CopyOptions` come from `fs_extra`.
- `main` returns `Result`, so `?` works; the script is an ordinary Rust program.

### 9.7 Reading text and bytes

`resources.rs` exposes two functions with one shape. The text one:

```rust
pub async fn load_string(file_name: &str) -> anyhow::Result<String> {
    #[cfg(not(target_arch = "wasm32"))]
    let txt = {
        let path = std::path::Path::new(env!("OUT_DIR")).join("res").join(file_name);
        std::fs::read_to_string(path)?
    };
    #[cfg(target_arch = "wasm32")]
    let txt = { /* HTTP request, see Web notes */ };

    Ok(txt)
}
```

- `async` although the native read blocks: the signature must match the web build, and
  `load_model` awaits it.
- `env!("OUT_DIR")` is expanded at compile time into a string literal.
- `join` builds the path portably; `read_to_string` reads the whole file.
- The binary variant returns `Vec<u8>` from `std::fs::read`.
- The two `let txt` bindings are compiled one at a time by `#[cfg]`, so there is no
  duplicate name.

### 9.8 The model vertex

```rust
pub trait Vertex {
    fn desc() -> wgpu::VertexBufferLayout<'static>;
}

#[repr(C)]
#[derive(Copy, Clone, Debug, bytemuck::Pod, bytemuck::Zeroable)]
pub struct ModelVertex {
    pub position: [f32; 3],
    pub tex_coords: [f32; 2],
    pub normal: [f32; 3],
}
```

- `trait Vertex` — one method, no data; each vertex type describes its own layout.
- `'static` on the layout: the attribute slice it returns is a static array.
- `#[repr(C)]` — fields laid out in declaration order, which the offsets below rely on.
- `Pod`/`Zeroable` — the type may be reinterpreted as bytes safely, which
  `bytemuck::cast_slice` needs.
- `normal` is loaded but unread by the shader until lighting.

### 9.9 Describing the layout

```rust
impl Vertex for ModelVertex {
    fn desc() -> wgpu::VertexBufferLayout<'static> {
        use std::mem;
        wgpu::VertexBufferLayout {
            array_stride: mem::size_of::<ModelVertex>() as wgpu::BufferAddress,
            step_mode: wgpu::VertexStepMode::Vertex,
            attributes: &[
                wgpu::VertexAttribute {
                    offset: 0,
                    shader_location: 0,
                    format: wgpu::VertexFormat::Float32x3,
                },
                // tex_coords: offset 12, location 1, Float32x2
                // normal:     offset 20, location 2, Float32x3
                // ...
            ],
        }
    }
}
```

- `array_stride` — 32 bytes from `size_of`, not a hand-counted constant.
- `step_mode: Vertex` — advance once per vertex; instances use `Instance`.
- `offset: 0` for position; the other two use `size_of::<[f32; 3]>()` and
  `size_of::<[f32; 5]>()` so the numbers follow the struct.
- `shader_location` must match `@location(n)` in WGSL. Instance attributes keep their
  locations 5–8, so nothing collides.

### 9.10 Model, mesh, material

```rust
pub struct Model { pub meshes: Vec<Mesh>, pub materials: Vec<Material> }

pub struct Material {
    pub name: String,
    pub diffuse_texture: texture::Texture,
    pub bind_group: wgpu::BindGroup,
}

pub struct Mesh {
    pub name: String,
    pub vertex_buffer: wgpu::Buffer,
    pub index_buffer: wgpu::Buffer,
    pub num_elements: u32,
    pub material: usize,
}
```

- `Vec` for both lists: a file can contain several of each.
- `bind_group` — built once per material from the shared texture layout.
- `num_elements` — the count passed to `draw_indexed`, not a byte length.
- `material: usize` — index into `Model::materials`; `String` names are for debugging.

### 9.11 Loading a texture by name

```rust
pub async fn load_texture(
    file_name: &str,
    device: &wgpu::Device,
    queue: &wgpu::Queue,
) -> anyhow::Result<texture::Texture> {
    let data = load_binary(file_name).await?;
    texture::Texture::from_bytes(device, queue, &data, file_name)
}
```

- The name comes from the `.mtl` at runtime, so `include_bytes!` cannot be used.
- `from_bytes` is the chapter 5 path: decode with `image`, create the texture, upload.
- The label is the file name, which is what shows up in validation messages.

### 9.12 Parsing the file

```rust
let (models, obj_materials) = tobj::load_obj_buf_async(
    &mut obj_reader,
    &tobj::LoadOptions {
        triangulate: true,
        single_index: true,
        ..Default::default()
    },
    |p| async move {
        let mat_text = load_string(&p).await.unwrap();
        tobj::load_mtl_buf(&mut BufReader::new(Cursor::new(mat_text)))
    },
)
.await?;
```

- The reader wraps the OBJ text in a `BufReader`.
- `triangulate` turns quads and n-gons into triangles.
- `single_index` builds one combined index buffer, instead of separate position/UV/normal indices per face corner.
- The closure loads the referenced `.mtl` through the same `load_string`, which is why it
  is async.
- The returned material list is itself a `Result`; it is unwrapped with `?` below.

### 9.13 Materials become bind groups

```rust
for m in obj_materials? {
    let diffuse_texture = load_texture(&m.diffuse_texture, device, queue).await?;
    let bind_group = device.create_bind_group(&wgpu::BindGroupDescriptor {
        layout,
        entries: &[
            wgpu::BindGroupEntry {
                binding: 0,
                resource: wgpu::BindingResource::TextureView(&diffuse_texture.view),
            },
            wgpu::BindGroupEntry {
                binding: 1,
                resource: wgpu::BindingResource::Sampler(&diffuse_texture.sampler),
            },
        ],
        label: None,
    });
    materials.push(model::Material { name: m.name, diffuse_texture, bind_group });
}
```

- `obj_materials?` — the `.mtl` load may fail; `?` returns that error from `load_model`.
- One bind group per material, all sharing the texture layout from chapter 5.
- Bindings 0 and 1 match the layout and `@binding(0/1)` in the shader.
- The texture is stored in the material so it outlives the bind group.

### 9.14 Meshes become buffers

```rust
let vertices = (0..m.mesh.positions.len() / 3)
    .map(|i| ModelVertex {
        position: [
            m.mesh.positions[i * 3],
            m.mesh.positions[i * 3 + 1],
            m.mesh.positions[i * 3 + 2],
        ],
        tex_coords: [
            m.mesh.texcoords[i * 2],
            1.0 - m.mesh.texcoords[i * 2 + 1],
        ],
        normal: if m.mesh.normals.is_empty() {
            [0.0; 3]
        } else {
            [m.mesh.normals[i * 3], m.mesh.normals[i * 3 + 1], m.mesh.normals[i * 3 + 2]]
        },
    })
    .collect::<Vec<_>>();
```

- `positions.len() / 3` — the flat array holds three floats per vertex.
- `1.0 - v` — OBJ's V axis points up, the texture's points down.
- Missing normals become zero, which leaves lighting flat in chapter 10 until a model
  supplies them.
- `create_buffer_init` then uploads `vertices` and `m.mesh.indices`, with `VERTEX` and
  `INDEX` usage.
- `num_elements: m.mesh.indices.len() as u32` and
  `material: m.mesh.material_id.unwrap_or(0)` finish the `Mesh`.

### 9.15 Drawing the model

The two methods used at draw time live in
`impl<'a, 'b> DrawModel<'b> for wgpu::RenderPass<'a> where 'b: 'a`.
The first draws one mesh with one material:

```rust
fn draw_mesh_instanced(
    &mut self,
    mesh: &'b Mesh,
    material: &'b Material,
    instances: Range<u32>,
    camera_bind_group: &'b wgpu::BindGroup,
) {
    self.set_vertex_buffer(0, mesh.vertex_buffer.slice(..));
    self.set_index_buffer(mesh.index_buffer.slice(..), wgpu::IndexFormat::Uint32);
    self.set_bind_group(0, &material.bind_group, &[]);
    self.set_bind_group(1, camera_bind_group, &[]);
    self.draw_indexed(0..mesh.num_elements, 0, instances);
}
```

- `DrawModel` is an extension trait: it adds methods to `RenderPass`, a foreign type.
- `'b: 'a` — the borrowed mesh, material and bind group must outlive the pass.
- Slot 0 is the mesh's vertex buffer; slot 1 stays the instance buffer, set by the caller.
- `IndexFormat::Uint32` — OBJ indices are 32-bit, unlike the `Uint16` pentagon.
- Bind group 0 is per material, group 1 is the camera.
- `draw_indexed(0..num_elements, 0, instances)` — base vertex 0, the instance range.

The loop over meshes is a second method on the same trait:

```rust
fn draw_model_instanced(
    &mut self,
    model: &'b Model,
    instances: Range<u32>,
    camera_bind_group: &'b wgpu::BindGroup,
) {
    for mesh in &model.meshes {
        let material = &model.materials[mesh.material];
        self.draw_mesh_instanced(mesh, material, instances.clone(), camera_bind_group);
    }
}
```

- `instances.clone()` — `Range<u32>` is `Clone` but not `Copy`, and it is consumed per
  mesh.
- The trait also has non-instanced `draw_mesh` and `draw_model` wrappers that pass `0..1`.

### 9.16 Wiring it into `State`

```rust
let obj_model =
    resources::load_model("cube.obj", &device, &queue, &texture_bind_group_layout)
        .await
        .unwrap();
```

```rust
render_pass.set_vertex_buffer(1, self.instance_buffer.slice(..));
render_pass.set_pipeline(&self.render_pipeline);
render_pass.draw_model_instanced(
    &self.obj_model,
    0..self.instances.len() as u32,
    &self.camera_bind_group,
);
```

- Load after `texture_bind_group_layout` exists; the loader needs it for materials.
- The render pass no longer sets a diffuse bind group; each mesh's material does.
- `draw_model_instanced` loops every mesh, so one call draws the whole model N times.
- `use model::{DrawModel, Vertex};` must be in scope: trait methods need the trait imported.

### 9.17 Spacing the cubes

```rust
const SPACE_BETWEEN: f32 = 3.0;
let x = SPACE_BETWEEN * (x as f32 - NUM_INSTANCES_PER_ROW as f32 / 2.0);
```

- A cube is much larger than the old quad; 3.0 units keeps neighbors from intersecting.
- The subtraction recenters the grid on the origin.

## Putting it together

```text
cube.obj ──tobj──▶ meshes ──▶ vertex/index buffers ─┐
     │                                               ├─▶ Model ──▶ render_pass.draw_model_instanced()
     └──.mtl──▶ materials ──▶ texture + bind group ─┘                     │
                                                                  per mesh:
                                                                    slot 0 vertex buffer
                                                                    index buffer
                                                                    bind group 0 = material
                                                                    bind group 1 = camera
                                                                    draw_indexed(.., 0..N)
```

## Run it

Run the upstream crate from its directory; it needs `res/` and `build.rs`:

```sh
git clone https://github.com/sotrh/learn-wgpu
cd learn-wgpu/code/beginner/tutorial9-models
cargo run
```

You should see the 10×10 grid, each cube textured with the diffuse map, correctly
occluded by the depth buffer.

| Symptom | Cause |
|---|---|
| `No such file or directory` for `cube.obj` | `res/` missing, or `build.rs` not beside `Cargo.toml` |
| Happy-tree texture on the cubes | Still binding the old diffuse bind group instead of the material's |
| Cube faces inside-out or invisible | Back-face culling and triangle winding disagree; check `front_face` |
| Model invisible, camera view fine | `num_elements` or the index format is wrong |
| Panic while loading `.mtl` | Texture path in the `.mtl` is relative and missing from `res/` |

## Web notes

- No filesystem: `load_string`/`load_binary` use `reqwest` to fetch from the page's
  origin, built by `format_url`. That is why both are `async`.
- `OUT_DIR` is not used by the web path; the files are served from `res/`.
- Extra dependencies: `reqwest` and the `web-sys` `Location` feature.
- Everything after loading — buffers, materials, drawing — is unchanged.

## Exercises

1. **Load the other model.** `happy-cube.obj` is in `res/`. Swap the file name; the crate
   should render it with no other changes.
2. **Log the meshes.** Add `log::info!("Mesh: {}", m.name)` while building each mesh and
   run with `RUST_LOG=info`; check how many objects the loader produced.
3. **Flip V back.** Remove the `1.0 - v` and compare. Which texture looks upside down, and
   why does the crate flip it?
4. **Draw one mesh.** Replace `draw_model_instanced` in `render` with
   `draw_mesh_instanced(&self.obj_model.meshes[0], &self.obj_model.materials[0], ...)` and
   describe what changes for a multi-mesh model.

## What's next

Chapter 10 gives the normal attribute a job: a light uniform, Lambert diffuse, and
per-fragment shading, which is the first chapter where normals affect the image.

[← Previous: The Depth Buffer](08-depth.md) · [Next: Working with Lights →](../intermediate/10-lighting.md)
