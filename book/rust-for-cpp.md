# Rust for C++

The Rust this tutorial uses, for readers who already know C++.

## Bindings are immutable by default

```rust
let x = 5;        // const auto x = 5;
let mut y = 5;    // auto y = 5;
y += 1;

let x = "five";   // shadowing: a new binding, new type, same name
```

No uninitialized variables: a value is required before first use, and use-after-move is a
compile error. Shadowing is a new, scoped binding, not assignment.

## Types, integers, casts

| Rust | C++ |
|---|---|
| `i8 i16 i32 i64 isize` | `int8_t … int64_t`, `ptrdiff_t` |
| `u8 u16 u32 u64 usize` | `uint8_t … uint64_t`, `size_t` |
| `f32 f64` | `float`, `double` |
| `bool`, `char` | `bool`, `char32_t` (a `char` is 4 bytes, a Unicode scalar) |
| `(f32, u32)` | `std::tuple<float, uint32_t>` / `std::pair` |
| `[T; N]` | `std::array<T, N>` |
| `Vec<T>` | `std::vector<T>` |
| `&[T]` | pointer + length, or `std::span<const T>` |
| `Option<&T>` | `T*` that may be null |
| `String`, `&str` | `std::string`, `std::string_view` |

Conversions are explicit:

```rust
let a: u32 = 7;
let b: u64 = a as u64;   // no implicit widening
let c = a as f32;
```

Integer overflow panics in debug builds and wraps in release; use `checked_*`/`wrapping_*`
when it matters.

## Ownership, moves, borrows

```rust
let s = String::from("hi");
let t = s;            // move: s is no longer usable
// println!("{s}");   // error: borrow of moved value

let u = t.clone();    // explicit deep copy
println!("{t} {u}");  // both usable
```

- Assignment moves unless the type is `Copy` (integers, floats, `bool`, `char`, and tuples
  of those).
- Passing by value moves too. If you want to keep the value, pass a reference.
- `&T` is a shared borrow: read-only, any number at once.
- `&mut T` is a unique borrow: mutation allowed, but no other borrow may be alive.
- **Aliasing XOR mutation** is enforced at compile time. Two `&mut` to the same value, or a
  `&` and a `&mut` alive together, do not compile.

```rust
fn add_one(v: &mut u32) { *v += 1; }   // * dereferences
let mut n = 1;
add_one(&mut n);
```

The parameter list says what a function may do: `&self` reads, `&mut self` writes.

> **C++ habit that does not translate:** returning a reference to a local. In Rust the
> compiler rejects it. Return the value (it moves, cheaply) or allocate it in an `Arc`.

## Lifetimes

Inferred; written only when a function or struct stores a borrow:

```rust
fn longest<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() > b.len() { a } else { b }
}

struct Parser<'a> {
    input: &'a str,
}
```

`'static` means valid for the whole program; literals are `&'static str`. Graphics code
avoids stored borrows by using owned handles.

## Structs, enums, and matching

```rust
struct Camera { eye: [f32; 3], fov: f32 }

enum Light {
    Directional { direction: [f32; 3] },
    Point { position: [f32; 3], intensity: f32 },
    Off,
}
```

An `enum` is a tagged union; variants carry different data. `Option` and `Result` are
ordinary enums.

`match` destructures and must be exhaustive:

```rust
match light {
    Light::Directional { direction } => use_dir(direction),
    Light::Point { position, .. } => use_point(position),
    Light::Off => {}
}
```

- `..` ignores the remaining fields.
- `_` is the catch-all.
- No fallthrough, no `break`, and arms are expressions.
- `if let Some(x) = opt { }` is a one-arm match; `let Some(x) = opt else { return };` is
  the same for early exit.

There is no `nullptr`: `Option` is the null, and the compiler makes you handle `None`.

## Methods and `impl`

```rust
impl Camera {
    pub fn new(eye: [f32; 3]) -> Self { Self { eye, fov: 45.0 } }
    pub fn eye(&self) -> [f32; 3] { self.eye }
    pub fn move_by(&mut self, d: [f32; 3]) { /* ... */ }
}
```

- Data and behavior are separate: the struct holds fields, `impl` blocks hold methods.
- `fn new()` has no `self` and is called `Camera::new(...)` — a static member.
- `&self` / `&mut self` / `self` correspond to const / non-const / by-value.
- No overloading, no default arguments, no constructors. `new` is a convention.
- `Self` is the type of the `impl` block.

`Drop` is the destructor trait; RAII works as in C++.

## Traits and generics

A trait is a set of methods — a C++20 concept plus an interface. Rust has no inheritance.

```rust
trait Shape {
    fn area(&self) -> f32;
    fn describe(&self) -> String { format!("area {}", self.area()) } // provided
}

impl Shape for Circle {
    fn area(&self) -> f32 { 3.14159 * self.r * self.r }
}

fn print_area(s: &impl Shape) { println!("{}", s.area()); } // static dispatch
fn print_dyn(s: &dyn Shape) { println!("{}", s.area()); }   // dynamic dispatch
```

- Generic bounds (`<T: Shape>`, `impl Shape`) are monomorphized like templates, but
  checked at the definition, not at instantiation.
- `dyn Trait` is the vtable case.
- Traits can be implemented for types you did not write, including standard types. That is
  how `wgpu` integrates with `bytemuck`, `raw-window-handle` and friends.

## `Option`, `Result`, and `?`

```rust
fn load(path: &str) -> anyhow::Result<Model> {
    let text = std::fs::read_to_string(path)?;   // early return on Err
    let model = parse(&text)?;
    Ok(model)
}
```

- `Result<T, E>` is `Ok(T)` or `Err(E)`; there are no exceptions.
- `?` returns `Err(e.into())` from the enclosing function when the value is `Err`. It only
  compiles in functions returning `Result` (or `Option`).
- `.unwrap()` panics on `Err`; `.expect("msg")` panics with your message. Both are "this
  cannot fail" assertions, not error handling.
- `anyhow::Result<T>` erases the error type for application code; `thiserror` is the usual
  choice for libraries.
- `panic!` unwinds (or aborts) and is for bugs. It is not catchable in any useful sense.

## Modules, crates, visibility

```rust
use std::sync::Arc;            // like #include + using, but no textual inclusion
use winit::{event::*, window::Window};

mod camera;                    // declares a module (src/camera.rs or src/camera/mod.rs)
pub use camera::Camera;        // re-export
```

- A **crate** is a compilation unit: a library (`src/lib.rs`) or a binary (`src/main.rs`).
- `mod` builds the module tree; `use` only creates aliases.
- Items are private by default; `pub` is per item, including per field.
- Paths: `crate::` for the current crate, `super::` for the parent module, `self::` for
  this module.
- A binary is a separate crate depending on its package's library, hence
  `use tutorial1_window::run;` in `main.rs`.

## Strings and collections

```rust
let owned: String = String::from("hello");   // std::string
let view: &str = &owned;                     // std::string_view (borrowed)
let s = format!("{owned} world");            // no printf, arguments are checked

let mut v: Vec<u32> = vec![1, 2, 3];
v.push(4);
let m: std::collections::HashMap<&str, u32> = HashMap::from([("a", 1)]);
```

- UTF-8, not null-terminated; no byte indexing (use `chars()`, `bytes()`, careful slicing).
- `Vec<T>` grows; `[T; N]` is fixed-size; `&[T]` is a borrowed slice.
- `wgpu` APIs take `&[u8]` for buffer data and `&str` for labels.

## Iterators and closures

```rust
let sum: u32 = v.iter().filter(|x| **x > 1).map(|x| *x * 2).sum();

let mut count = 0;
let mut bump = || count += 1;   // closure capturing count by &mut
bump();
```

Iterators are lazy and compile to plain loops. Closures are `Fn`/`FnMut`/`FnOnce` by
capture; `move` forces by-value capture.

## Smart pointers and interior mutability

| Rust | C++ |
|---|---|
| `Box<T>` | `std::unique_ptr<T>` |
| `Rc<T>` | `std::shared_ptr<T>` without atomics, single-threaded |
| `Arc<T>` | `std::shared_ptr<T>` |
| `Weak<T>` | `std::weak_ptr<T>` |
| `RefCell<T>` | runtime-checked `&mut` inside a shared borrow |
| `Mutex<T>` | `std::mutex` + the data it guards |

`Arc` owns the window in this tutorial. `RefCell`/`Mutex` move the aliasing check to
runtime for shared mutation.

## Threads and `Send`/`Sync`

```rust
let data = Arc::new(vec![1u32, 2, 3]);
let clone = Arc::clone(&data);
std::thread::spawn(move || println!("{:?}", clone));
```

- `Send` means a value can move to another thread; `Sync` means `&T` can be shared.
- Most wgpu handles (`Device`, `Queue`, `Buffer`) are `Send + Sync`, so you can record
  command buffers on worker threads.
- The compiler rejects sharing non-thread-safe types, which is why `Rc` cannot cross a
  thread boundary.

## Async

```rust
async fn make_device() -> anyhow::Result<Device> {
    let adapter = instance.request_adapter(&options).await?;
    let (device, queue) = adapter.request_device(&desc).await?;
    Ok(device)
}
```

- `async fn` returns a future; nothing runs until it is polled (`.await`, or an executor
  like `pollster::block_on`).
- No runtime in std; `pollster` blocks on native, the browser drives it on the web.
- `async` is not threads. `.await` yields to the executor, it does not spawn.

## Macros and attributes

- `println!`, `format!`, `vec!`, `assert!` are macros; the `!` is part of the name.
- `#[derive(Debug, Clone, Copy)]` generates trait impls — the closest thing to a
  compiler-generated boilerplate section.
- `#[cfg(target_arch = "wasm32")]` is `#ifdef`, evaluated per item.
- `#[repr(C)]` matters when a struct is uploaded to the GPU or passed to C.
- `#[allow(dead_code)]` silences specific lints; lints are compiler warnings with names.

## C++ habits that will not compile

| Habit | Rust |
|---|---|
| `T* p = nullptr;` | `Option<Box<T>>` / `Option<&T>`; no null pointers |
| `new` / `delete` | `Box::new`, `Arc::new`; drop is automatic |
| Header + source split | one file per module, no declarations |
| Function overloading | differently named functions |
| Default arguments | builder methods or a config struct |
| Implicit numeric conversion | `as` casts |
| `switch` fallthrough | `match`, no fallthrough |
| Returning a local by reference | return by value, or `Arc`/`Box` |
| Mutable global state | pass `&mut` explicitly, or `Mutex`/`OnceLock` |
| Exceptions | `Result` + `?` |
| `const` methods only | `&self` vs `&mut self` enforcement |

## One-page cheat sheet

| Concept | Rust | C++ |
|---|---|---|
| Immutable binding | `let x = 1;` | `const auto x = 1;` |
| Mutable binding | `let mut x = 1;` | `auto x = 1;` |
| Fallible | `Result<T, E>` | exceptions / `expected<T,E>` |
| Propagate | `expr?` | `try`/`catch` rethrow |
| Interface | `trait` | abstract class / concept |
| Implement | `impl Trait for T` | `class T : public Trait` |
| Const method | `fn f(&self)` | `void f() const` |
| Mutating method | `fn f(&mut self)` | `void f()` |
| Static method | `Type::new()` | `Type::make()` |
| Branch + destructure | `match` | `switch` + `std::visit` |
| Import | `use path::Item;` | `#include` + `using` |
| Conditional compile | `#[cfg(...)]` | `#ifdef` |
| Destructor | `impl Drop` | `~T()` |
| Cast | `x as u32` | `static_cast<uint32_t>(x)` |
| Namespace | `mod` | `namespace` |
