## Overview

This article gives a high-level introduction to ECS, and shows how ECS is used with Arete's API.

## ECS Basics

ECS is an acronym standing for Entity Component System. It is an alternative game programming paradigm, working alongside or replacing other paradigms such as traditional OOP.

With OOP, a **class** encapsulates both the data and functionality of a game object. A class stores properties, such as color, velocity, or health, and also contains functions (typically some sort of `update()` function) to give the game object a behavior.

With ECS, there is no such tight coupling of data and functionality. Rather, data and functionality is separated into **components** and **systems**, respectively.

### Components

Components can be thought of most simply as plain data structs. Components may store as many or as few fields as you would like.

Some examples of common components:

```C++
struct Health {
    int hitpoints;
};

struct Transform {
    float3 position;
    float3 rotation;
    float3 scale;
};

struct Velocity {
    float3 value;
};

struct Bounds {
    float3 position;
    float3 dimensions;
};
```

### Entities

An entity represents an object within the game world. Unlike OOP, an entity itself has no data. It is simply a unique identifier for a game object.

The magic happens when you associate an entity with a set of components. An entity may be assigned any number of components. For example, a player entity may be given a `Transform` and a `Health` component, a static mesh entity a `Transform` and a `Bounds` component, and a projectile a `Transform` and a `Velocity` component.

Entities are wholly defined by their set of components.

Spawning entities with ECS APIs typically looks something like:

```C
Entity entity = spawn_entity();
entity.add_component(Transform);
entity.add_component(Velocity);
```

### Systems

We now know how to create entities and describe them with sets of components. The last step is to give entities some behavior. This is where systems come in.

Systems are the most unintuitive part of ECS. With OOP, you would typically write an `update()` function in each game object class, which describes the behavior of that game object:

```C++
class Projectile {
    float3 position;
    float3 velocity;

    void update() {
        position += velocity;
    }
};
```

With ECS, there are no classes, and so you cannot write such a function. Instead, systems are free functions which operate on specific sets of components.

```C
void apply_velocity_system(Transform& transform, Velocity& velocity) {
    transform.position += velocity.value;
}
```

If this function is registered as a system in an ECS engine, it will operate over _every entity_ in the world which has a `Transform` component and a `Velocity` component.

## ECS with Arete

Now that we understand how ECS works, let's take a look at how it works with Arete's Rust and C++ APIs.

### Components

To declare components in Rust, create a struct which derives the `Component` trait:

```rust
#[derive(Component)]
struct Health {
    hitpoints: i32,
}
```

In C++, use the `COMPONENT` macro:

```C++
COMPONENT(Health) {
    int hitpoints;
};
```

### Resources

Arete (and many other ECS engines) provides a second type of data building block in addition to components: "resources". They are declared just like components, but there always exists one global instance of the resource, and resources may **not** be assigned to entities.

Resources can be thought of as safe global variables.

In Rust:

```rust
#[derive(Resource)]
struct GameState {
    score: i32,
}
```

In C++:

```C++
RESOURCE(GameState) {
    int score;
};
```

### Entities

Spawning entities in Arete is done via the `Engine` resource.

In Rust, `Engine::spawn()` takes a slice of component references, which is created via the `bundle!()` macro:

```rust
// spawn an entity with a Transform and Velocity component
let transform = Transform::default();
let velocity = Velocity::default();
engine.spawn(bundle!(&transform, &velocity));

// alternatively...
engine.spawn(bundle!(
    &Transform::default(),
    &Velocity::default(),
));
```

In C++, `Engine::spawn()` is a variadic function which can take any number of components:


```C++
// spawn an entity with a Transform and Velocity component
Transform transform{};
Velocity velocity{};
engine.spawn(transform, velocity);

// alternatively...
engine.spawn(
    Transform{},
    Velocity{},
);
```

### Systems

Arete provides two types of systems:
* **system**, a function which runs once per frame.
* **system once**, a function which runs only once, when the engine starts.

#### Declaring systems

In Rust, functions are interpreted as systems when tagged with the `#[system]` and `#[system_once]` attributes.

```rust
#[system]
fn my_system() {}

#[system_once]
fn my_startup_system() {}
```

In C++, use the `SYSTEM` and `SYSTEM_ONCE` macros, which declare functions when expanded.

```C++
SYSTEM(my_system) {}

SYSTEM_ONCE(my_startup_system) {}
```

#### System inputs

Arete's tooling is set up to work like dependency injection: simply declare any desired system inputs as parameters, and the tooling will provide the correct inputs at runtime.

```rust
#[system]
fn my_system(engine: &Engine, game_state: &mut GameState) {
    // We now have access to Engine and GameState!
    // Because we asked for &mut GameSate, we may modify it
}
```

```C++
SYSTEM(my_system, const Engine& engine, GameState& game_state) {
    // We now have access to Engine and GameState!
    // Because we asked for non-const GameSate, we may modify it
}
```

**Systems may only take resource references and queries as input.**

### Queries

Queries are how systems access entities and their components. They are only ever valid as system inputs.

Queries specify a set of components, which determines the entities they will access.

In Rust:

```rust
#[system]
fn system_a(my_query: Query<&Transform>) {
    my_query.for_each(|transform| {
        // runs for each entity with a transform component
    });
}

#[system]
fn system_b(my_query: Query<(&mut Transform, &Velocity)>) {
    my_query.for_each(|transform, velocity| {
        // runs for each entity with a transform and a velocity component
        // we may modify the transform
    });
}
```

```C++
SYSTEM(system_a, Query<const Transform&> my_query) {
    my_query.for_each([](const Transform& transform) {
        // runs for each entity with a transform component
    });
}

SYSTEM(system_b, Query<Transform&, const Velocity&> my_query) {
    my_query.for_each([](Transform& transform, const Velocity& velocity) {
        // runs for each entity with a transform and a velocity component
        // we may modify the transform
    });
}
```

**The mutability/const-ness of system and query inputs is important**, and helps Arete to build the system execution graph (including parallel system execution, see [multithreading](https://github.com/aretegames/arete-engine/wiki/Multithreading)).