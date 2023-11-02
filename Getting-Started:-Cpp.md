## Setup

1. Make sure [CMake](https://cmake.org/download/) and a valid C++20 compiler is installed.

2. Download the [latest release](https://github.com/aretegames/arete-engine/releases) of Arete.

3. Extract the release and open the `game-cpp/` folder in your preferred IDE. This contains a number of folders:
    * `src/`: this folder contains `game.cpp`, which is where all gameplay code will live, and where a starter example is provided.
    * `include/`: this folder contains `arete_public.hpp`, which defines all the types, components, and resources provided by Arete.

5. Run `run-*.sh` (mac/linux) or `run-win.bat` (windows) to automatically build and run the project.


## ECS Example

ECS programming with Arete is simple. We’ll show first how to spawn a simple cube mesh, and then how to manipulate it.

We want to start with a clean slate, so open `game-cpp/src/game.cpp` and delete everything so that we're left with just:

```C++
#include <arete_public.hpp>


// TODO: our code will go here
```

To get started, we’ll create a system to spawn the cube. Systems are declared with either the `SYSTEM` macro or the `SYSTEM_ONCE` macro, which specify a system which will run once per frame, or just once at startup, respectively.

We want to spawn the cube just once, at startup, so we create a system with the `SYSTEM_ONCE` macro.

```C++
SYSTEM_ONCE(init_world) {}
```

In order to spawn entities, we need access to the `Engine` resource. Arete works with a form of dependency injection: simply specify the inputs you need access to as parameters, and Arete will do the rest.

```C++
SYSTEM_ONCE(init_world, const Engine& engine) {
    // spawn cube

    Transform cube_transform{};
    DynamicStaticMesh static_mesh{ engine.load_asset("cube.glb") };

    engine.spawn(cube_transform, static_mesh);
}
```

There are a couple of things happening here. First, we create and initialize two components (structs which were declared with the `COMPONENT` macro): a `Transform` and a `DymamicStaticMesh`. These components can be found in `arete_public.hpp`, and are the minimum components required to render a static mesh. Then, we pass these components to `engine.spawn()`. This tells the engine to spawn an entity composed of these two components, which effectively spawns our cube.

We can run this now, but if we want to see our cube we need a camera. We do that by spawning a second entity with a `Transform` and a `Camera` component.

```C++
SYSTEM_ONCE(init_world, const Engine& engine) {
    // spawn cube

    Transform cube_transform{};
    DynamicStaticMesh static_mesh{ engine.load_asset("cube.glb") };

    engine.spawn(cube_transform, static_mesh);

    // spawn camera

    Transform camera_transform{
        .position = { 0.f, 0.f, 10.f }
    };

    engine.spawn(camera_transform, Camera{});
}

```

At this point, if we ran the engine we would be able to see our cube. But let’s make it do something! Adding behavior is as simple as adding a new system.

```C++
SYSTEM(move_cube, Query<Transform&, const DynamicStaticMesh&> query) {}
```

We’ve declared this with the `SYSTEM` marcro, which means it will run once per frame. We’ve also added a `Query` input, which specifies `<Transform&, const DynamicStaticMesh&>` as inputs of its own.

Queries are how we access entities in the world. Queries specify a set of components, which tells Arete how to match entities with the query. A query will match every entity that has _at least_ the set of input components. In this case, the set of `Transform` and `DynamicStaticMesh` match only the cube we spawned. If the query was simply `Query<Transform&>`, without `DynamicStaticMesh`, the query would match both the cube _and_ the camera, which we don't want.

`Query` exposes a number of functions, but in this case we just want to iterate everything that the query matched. To do this, we call `query.for_each()`, which takes a callable with parameters matching `Q`, where `Q` is the query inputs in `Query<Q>`.

```C++
SYSTEM(move_cube, Query<Transform&, const DynamicStaticMesh&> query) {
    query.for_each([](Transform& transform, const DynamicStaticMesh&) {
        transform.position.x += 1.f;
    });
}
```

This works, but if we ran it now, the cube would move very quickly, because we are not scaling its movement by the frame rate. To do this, we once again leverage dependency injection and simply ask for the frame delta time, contained in the `FrameConstants` resource.

```C++
SYSTEM(move_cube, Query<Transform&, const DynamicStaticMesh&> query, const FrameConstants& constants) {
    query.for_each([&](Transform& transform, const DynamicStaticMesh&) {
        transform.position.x += constants.delta_time;
    });
}
```

Note that we need to capture `constants` in the lambda with `[&]`, in order to access it.


At this point, our cube moves at a nice steady rate of one unit per second. This is a very simple example, but hopefully it shows how easy it is to write ECS code with Arete!