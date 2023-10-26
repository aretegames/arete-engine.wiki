## Overview
Though the engine is not released yet, we do want to give a sample of what it’s like to code with Arete! We’ll show first how to spawn a simple static mesh, and then how to manipulate it.

## Example
Note: `Any language with C ABI compatibility is supported (C/C++/Swift/etc, and C# support on the way)`, but here we will use Rust.

Arete uses [ECS](https://create.editorx.com/html/editor/web/renderer/render/document/af371229-c015-4b59-b758-61a1bae8b3c2/ecs) for its game programming API. To get started, we’ll create a system that will run just once, at startup.

```rust
#[system_once]
fn init_world() {}
```

With our Rust tooling, systems are simple free functions with either the `#[system]` attribute or the `#[system_once]` attribute, which will run each frame or just once at startup, accordingly.

In order to spawn entities, we need access to the Engine resource. Arete works with a form of dependency injection: simply specify the components or resources you need access to as parameters, and Arete will do the rest.

```rust
#[system_once]
fn init_world(engine: &mut Engine) {
    // spawn cube

    let transform = &Transform::default();

    let mesh = &StaticMesh {
        asset_id: engine.load_asset(c_str!("cube.glb")),
    };

    engine.spawn(&[transform, mesh]);
}
```

There are a couple of things happening here. First, we create and initialize two components: a Transform and a StaticMesh. These are the minimum components required to render a static mesh. Lastly, we call the `engine.spawn()` function and pass the two components to the function. This tells the engine to spawn an entity composed of those two components, which effectively spawns our cube.

We also need to spawn a camera to render the world, so we do that by spawning a second entity with the Camera component.

```rust
#[system_once]
fn init_world(engine: &mut Engine) {
    // spawn cube

    let transform = &Transform::default();

    let mesh = &StaticMesh {
        asset_id: engine.load_asset(c_str!("cube.glb")),
    };

    engine.spawn(&[transform, mesh]);

    // spawn camera

    let camera = &Camera::default();

    engine.spawn(&[camera]);
}
```

At this point, if we ran the engine we would be able to see our cube. But let’s make it do something! Adding behavior is as simple as adding a new system.

```rust
#[system]
fn move_tank(transform: &mut Transform) {
    transform.position.x += 1.0;
}
```

We’ve tagged this function with `#[system]`, which means it will run every frame. We’ve also added Transform as an input, which tells Arete that this system will iterate every entity that has at least a Transform component.

This works, but if we ran it now, the cube would move very quickly, because we are not scaling its movement by the frame time. To do this, we once again leverage dependency injection and simply ask for the frame delta time, contained in the FrameConstants resource.

```rust
#[system]
fn move_cube(transform: &mut Transform, frame_constants: &FrameConstants) {
    transform.position.x += frame_constants.delta_time;
}
```


At this point, our cube moves at a nice steady rate of one unit per second. This is a very simple example, but hopefully it shows how simple it is to write ECS code with Arete!