## Overview

Gone are the days of manually grouping code into separate tasks or jobs. Arete ensures that all game code is run optimally across all available cores, automatically and race-condition free.

Arete's ECS API was designed to give the engine as much control over concurrency as possible, while not compromising on ergonomics or flexibility. The result is an API that allows you to write simple, seemingly single-threaded code, which will then be parallelized automatically by the engine.

At startup, Arete analyzes data dependencies between systems and builds a graph describing the order in which systems may be run. Systems which do not share data dependencies are run in parallel, and queries within systems which iterate more than a few entities are further split up and parallelized. This results in gameplay code that scales automatically to run on all available cores, with no need for manual "jobifying" or hands-on parallelization.

## Arete's Concurrency Model

Arete's concurrency model is strongly based on that of Rust's. Rather than using lock-based concurrency, Arete analyzes data dependencies and builds an execution graph based on mutable and immutable data accesses. Multiple threads may immutably access shared data simultaneously, but only one thread may mutably access data.

If you have two systems, and each of them immutably access the same data, they may be run in parallel.

```rust
// system_a and system_b execute in parallel

#[system]
fn system_a(res: &MyResource) {}

#[system]
fn system_b(res: &MyResource) {}
```

If one or both of the systems access the same data mutably, the systems must run serially.

```rust
// system_a must execute before system_b

#[system]
fn system_a(res: &MyResource) {}

#[system]
fn system_b(res: &mut MyResource) {}
```

### Takeaway: only access mutably if necessary!

In order to facilitate as much parallelization as possible, is important to request mutable system inputs only if they are actually being mutated. This applies equally to Rust and C++ (use `const` references). Requesting system inputs as mutable when not necessary can negatively impact performance.