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

This function should ignore calls with unknown string ids.

#### `int32_t resource_init(const char* string_id, void* val)`

This function default-initializes resources in-place. You may assume that `val` points to a properly sized and aligned piece of uninitialized memory.

This function returns 0 on success, or non-zero on error.

#### `size_t systems_len()`

Returns the number of systems declared in the module.

#### `bool system_is_once(size_t system_index)`

Returns true if a system is a "system once", which means it should only run once at module load-time, after the module is initialized.

#### `system_fn_ptr system_fn(size_t system_index)`

Returns a function pointer to a system function, where `system_fn_ptr` is:

```
typedef int32_t (*system_fn_ptr)(void**);
```

System function pointers should be returned in their desired run order. This order **must be consistent** with the `system_index` parameter for all `system_arg_*` functions as well.

The function pointed to by `system_fn_ptr` takes an array of pointers as its argument, and returns 0 if the function executed successfully.

The array of pointers corresponds to the system's inputs, in their declared order (see `system_arg_*` functions). Each pointer in the array is either a pointer to a resource, or a query handle. These are the only two kinds of inputs which systems are allowed to take.

#### `size_t system_args_len(size_t system_index)`

Returns the number of arguments for a given system.

#### `ArgType system_arg_type(size_t system_index, size_t arg_index)`

Returns the type of argument for the given system input, as defined by:

```
enum ArgType {
    ArgTypeDataAccessMut, // mutable access to a component/resource
    ArgTypeDataAccessRef, // const access to a component/resource
    ArgTypeQuery,         // a query
};
```

Systems may not take pointers to components as input. Returning `ArgTypeDataAccessMut` or `ArgTypeDataAccessRef` assumes access to a resource.

**The mutablility of resource data accesses must be accurate and respected by systems.** Not doing so will result in UB, and lead to an incorrect determination of system execution ordering/dependencies inside Arete.

#### `const char* system_arg_component(size_t system_index, size_t arg_index)`

Returns the resource string identifier for the given system input.

This function will _not_ be called for query input types.

#### `size_t system_query_args_len(size_t system_index, size_t arg_index)`

Returns the number of arguments for the given system query input.

This function will _not_ be called for data access input types.

#### `ArgType system_query_arg_type(size_t system_index, size_t arg_index, size_t query_index)`

Returns the type of argument for a given query input.

Queries may only take pointers to components as input. Queries may not take pointers to references or specify additional queries. `ArgTypeDataAccessMut` and `ArgTypeDataAccessRef` are the only valid return types for this function, which are assumed to be accesses to a component.

**The mutablility of component data accesses must be accurate and respected by queries.** Not doing so will result in UB, and lead to an incorrect determination of system execution ordering/dependencies inside Arete.

#### `const char* system_query_arg_component(size_t system_index, size_t arg_index, size_t query_index)`

Returns the component string identifier for the given query's input.

#### `void set_callback_fn(CallbackType callback_type, const void* callback)`

This function provides all the engine callback functions to the module. `callback` is the function pointer for the given `callback_type`.

This function is called for each callback function at module load-time, before any systems processing occurs. Typically the module will store the function pointers in global variables, so that they may be simply accessed from anywhere.

The callback function types and definitions are listed exhaustively here. For each query callback, the first parameter is the `void*` query handle passed to system functions, as part of their input array of pointers.

```C
enum CallbackType {
    CallbackTypeQueryGetFn,
    CallbackTypeQueryGetMutFn,
    CallbackTypeQueryGetFirstFn,
    CallbackTypeQueryGetFirstMutFn,
    CallbackTypeQueryForEachFn,
    CallbackTypeQueryParForEachFn,
};


/// Gets the requested component for an entity in this query (read-only).
/// Returns the pointer to the requested component. If the lookup failed (i.e. the entity
/// does not exist in this query), the pointer will be null.
const void* (*QueryGetFn)(const void*, EntityId, ComponentId);

/// Gets the requested component for an entity in this query (writable).
/// Returns the pointer to the requested component. If the lookup failed (i.e. the entity
/// does not exist in this query), the pointer will be null.
void* (*QueryGetMutFn)(void*, EntityId, ComponentId);

/// Gets the requested component for the first entity in query (read-only). This can be useful
/// when the query covers only a single entity.
/// Returns the pointer to the requested component. If the lookup failed (i.e. the entity
/// does not exist in this query), the pointer will be null.
const void* (*QueryGetFirstFn)(const void*, ComponentId);

/// Gets the requested component for the first entity in query (writable). This can be useful
/// when the query covers only a single entity.
/// Returns the pointer to the requested component. If the lookup failed (i.e. the entity
/// does not exist in this query), the pointer will be null.
void* (*QueryGetFirstMutFn)(void*, ComponentId);

/// Iterates over all entities in this query by calling the QueryForEachCallback function
/// pointer once per entity.
///
/// Callbacks will be called sequentially on the same thread as the calling thread.
///
/// The third parameter is an optional pointer to user data, and is passed to the query callback. 
void (*QueryForEachFn)(void*, QueryForEachCallback, void*);

/// This function works exactly like system function pointers, with the addition of user data.
/// The first parameter is an array of pointers to components.
typedef int (*QueryForEachCallback)(void**, void*);

/// Iterates over all entities in this query by calling the QueryParForEachCallback function
/// pointer once per entity.
///
/// This version of for-each will be run in parallel and can provide significant performance improvements.
///
/// The third parameter is an optional pointer to user data, and is passed to the query callback.
/// User data *must not* be mutated, unless done so atomically. This will result in a data race!
void (*QueryParForEachFn)(void*, QueryParForEachCallback, const void*);

/// This function works exactly like system function pointers, with the addition of user data.
/// The first parameter is an array of pointers to components.
typedef int (*QueryParForEachCallback)(void**, const void*);
```