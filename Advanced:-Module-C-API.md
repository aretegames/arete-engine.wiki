## Overview

Every module compiled for Arete, whether dynamically or statically, must expose a set of functions which allow Arete to load the module and execute its systems. These functions conform to the C ABI. This allows different languages to all work with Arete.

**Users are not expected to manually implement this API!** Typically, tooling for specific languages will generate functions for the C API automatically, each time the module is built.

### Components

Arete defines components to be a data structure with a set size and alignment. This is typically represented as a struct in most languages, but because components are type-erased by the time they reach Arete, this is not a requirement.

**Components are required to be POD types.**

In C++ terms, this means that structs must be [trivially copyable](https://en.cppreference.com/w/cpp/named_req/TriviallyCopyable).

In Rust terms, structs must implement `Copy`.

In the future we also plan to allow modules to depend on other modules, including accessing their components. This further requires that types be [standard layout](https://en.cppreference.com/w/cpp/named_req/StandardLayoutType). This is not technically required yet, but our tooling enforces this preemptively anyways.

### Resources

Just like with components, Arete defines resources to be a data structure with a set size and alignment.

**Resources differ from components in that they are not required to be trivially copyable.** They are global resources which are initialized in-place when the module is loaded, and are never moved. This allows resources to store more complex types, like heap-allocated containers.

### Identifying Components and Resources

Components and resources are identified uniquely in two ways.

#### String ID

Components and resources are statically assigned a unique string identifier.

Our convention has been to have identifiers (CamelCase) namespaced by their module (snake case), so that the complete string ID is: `module_name::ComponentName`.

#### Integer ID

String identifiers would be too slow for identifying components and resources at runtime, so they are additionally assigned a unique, 16-bit integer ID. This ID cannot be determined statically, so it is set by the engine when it loads the module.

How this ID is stored in the module is implementation-dependent. For our C++ and Rust codegen, the ID is stored in a global variable and assigned at module load-time (see `set_component_id`).

### API

#### `uint32_t arete_target_version()`

Returns the version of Arete which the module was compiled for. The version is encoded into 32 bits where:

```
MSB [   7   |   10  |   15  ] LSB 
    [ major | minor | patch ]
```

#### `const char* component_string_id(size_t index)`

Returns the unique string identifier of each **component and resource** declared in the module. `index` specifies the identifier to be returned, starting from 0 and ascending. The order of identifiers is unimportant. `NULL` should be returned for `index` greater than the number of identifiers.

#### `size_t component_size(const char* string_id)`

Returns the size of the specified component or resource, in bytes. Only the identifiers returned by `component_string_id` are requested. The module may abort or allow UB if this is not the case.

#### `size_t component_align(const char* string_id)`

Returns the alignment of the specified component or resource, in bytes. Only the identifiers returned by `component_string_id` are requested. The module may abort or allow UB if this is not the case.

#### `ComponentType component_type(const char* string_id)`

Returns the type of the component or resource, as defined in:

```
enum ComponentType {
    ComponentTypeComponent,
    ComponentTypeResource,
};
```

**Suggestion:** This function is a good place to statically enforce that components are trivially-copyable. For example, our C++ codegen inserts `static_assert(std::is_trivially_copyable_v<Component>)` for each component.

#### `void set_component_id(const char* string_id, uint16_t id)`

This function assigns the 16-bit integer ID for each component or resource. It is called at module load-time, before any systems processing occurs. Typically the module will store the ID in a global variable for each component, so that it may be simply accessed from anywhere.

**It is important to set the ID for _any_ component or resource used by the module, not only the ones defined by the module.** This includes engine-provided components like `Transform`. Without doing so, calling functions such as `engine.spawn()` with externally-defined components like `Transform` would result in UB. Our Rust and C++ codegen solves this by simply setting the entity ID for every engine-provided component, in addition to module-defined components.
