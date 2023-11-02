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

### Entities

Spawning entities in Arete is done via the `Engine` struct.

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

In C++, `Engine::spawn()` is a variadic function which can take any number of components.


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
