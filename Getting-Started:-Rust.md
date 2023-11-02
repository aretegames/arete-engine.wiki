## Setup

1. [Install Rust](https://www.rust-lang.org/tools/install) (if not already installed).

2. Install VS Code and add the [rust-analyzer extension](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer) for code completion.

3. Download the [latest release](https://github.com/aretegames/arete-engine/releases) of Arete.

4. Extract the release and open the `game-rust/game-module/` folder in VS Code. This is a Rust workspace containing a few different crates:
    * `game_module`. This is the crate where all gameplay code will live, and where a starter example is provided.
    * `arete_public`. **Read-only.** This crate defines all the types, components, and resources provided by Arete.
    * `game_module_macro`. **Read-only.** This crate provides the macros to derive `Component` and `Resource`, as well as the system attributes.

5. Run `run-*.sh` (mac/linux) or `run-win.bat` (windows) to automatically build and run the project.


## ECS Example

ECS programming with Arete is simple. We’ll show first how to spawn a simple cube mesh, and then how to manipulate it.

We want to start with a clean slate, so open `game_module/src/lib.rs` and delete everything so that we're left with just:

```rust
use arete_public::*;
use c_str_macro::c_str;
use game_module_macro::*;


// TODO: our code will go here


include!(concat!(env!("OUT_DIR"), "/ffi.rs"));

```

To get started, we’ll create a system to spawn the cube. Systems are simple free functions with either the `#[system]` attribute or the `#[system_once]` attribute, which specify the function as a system which will run once per frame, or just once at startup, respectively.

We want to spawn the cube just once, at startup, so we create a function and tag it with `#[system_once]`.

```rust
#[system_once]
fn init_world() {}
```

In order to spawn entities, we need access to the `Engine` resource. Arete works with a form of dependency injection: simply specify the inputs you need access to as parameters, and Arete will do the rest.

```rust
#[system_once]
fn init_world(engine: &Engine) {
    // spawn cube

    let transform = Transform::default();

    let mesh = DymamicStaticMesh {
        asset_id: engine.load_asset(c_str!("cube.glb")),
    };

    engine.spawn(bundle!(&transform, &mesh));
}
```

There are a couple of things happening here. First, we create two components (structs which implement `Component`): a `Transform` and a `DymamicStaticMesh`. These components can be found in the `arete_public` crate, and are the minimum components required to render a static mesh. We pass these components to the `bundle!()` macro, which takes a set of component references and converts them into the input required by `Engine::spawn()`. Finally, we call `engine.spawn()`. This tells the engine to spawn an entity composed of these two components, which effectively spawns our cube.

We can run this now, but if we want to see our cube we need a camera. We do that by spawning a second entity with a `Transform` and a `Camera` component.

```rust
#[system_once]
fn init_world(engine: &Engine) {
    // spawn cube

    let transform = Transform::default();

    let mesh = DynamicStaticMesh {
        asset_id: engine.load_asset(c_str!("cube.glb")),
    };

    engine.spawn(bundle!(&transform, &mesh));

    // spawn camera

    let transform = Transform {
        position: Vec3::new(0.0, 0.0, 10.0),
        ..Default::default()
    };

    engine.spawn(bundle!(&transform, &Camera::default()));
}
```

At this point, if we ran the engine we would be able to see our cube. But let’s make it do something! Adding behavior is as simple as adding a new system.

```rust
#[system]
fn move_cube(mut query: Query<(&mut Transform, &DynamicStaticMesh)>) {}
```

We’ve tagged this function with `#[system]`, which means it will run once per frame. We’ve also added a `Query` input, which specifies `(&mut Transform, &DynamicStaticMesh)` as inputs of its own.

Queries are how we access entities in the world. Queries specify a set of components, which tells Arete how to match entities with the query. A query will match every entity that has _at least_ the set of input components. In this case, the set of `Transform` and `DynamicStaticMesh` match only the cube we spawned. If the query was simply `Query<&mut Transform>`, without `DynamicStaticMesh`, the query would match both the cube _and_ the camera, which we don't want.

`Query` exposes a number of functions, but in this case we just want to iterate everything that the query matched. To do this, we call `query.for_each()`, which takes a closure with parameters matching `Q`, where `Q` is the query inputs in `Query<Q>`.

```rust
#[system]
fn move_cube(mut query: Query<(&mut Transform, &DynamicStaticMesh)>) {
    query.for_each(|(transform, _)| {
        transform.position.x += 1.0;
    });
}
```

This works, but if we ran it now, the cube would move very quickly, because we are not scaling its movement by the frame rate. To do this, we once again leverage dependency injection and simply ask for the frame delta time, contained in the `FrameConstants` resource.

```rust
#[system]
fn move_cube(mut query: Query<(&mut Transform, &DynamicStaticMesh)>, constants: &FrameConstants) {
    query.for_each(|(transform, _)| {
        transform.position.x += constants.delta_time;
    });
}
```


At this point, our cube moves at a nice steady rate of one unit per second. This is a very simple example, but hopefully it shows how easy it is to write ECS code with Arete!