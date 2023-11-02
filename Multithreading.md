## Overview

Gone are the days of manually grouping code into separate tasks or jobs. Arete ensures that all game code is run optimally across all available cores, automatically and race-condition free.

## Arete's Concurrency Model

Arete's ECS API was designed to give the engine as much control over concurrency as possible, while not compromising on ergonomics or flexibility. The result is an API that allows you to write simple, seemingly single-threaded code, which will then be parallelized automatically by the engine.
​
At startup, Arete analyzes data dependencies between systems and builds a graph describing the order in which systems may be run. Systems which do not share data dependencies are run in parallel, and queries within systems which need to iterate more than a few entities are further split up and parallelized. This results in gameplay code that scales automatically to run on all available cores, with no need for manual "jobifying" or hands-on parallelization.