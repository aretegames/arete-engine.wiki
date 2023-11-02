## Overview

This article describes how an Arete project is structured, and how Arete expects resources and modules to be stored.

## Arete client

Fundamentally, all you need to run an Arete project is the following:

* `arete/` (the name of this directory may be changed for shipping)
    * `game_client` (the name of this binary may be changed for shipping, i.e. to the name of your game)
    * `modules/`
    * `res/`

When distributing a game, this is all you need. Other directories, such as `game-rust/` or `game-cpp/`, are only needed for development.

### `game_client`

`game_client` is the Arete runtime. This is the executable which launches Arete.

### `modules/`

On startup, `game_client` will search the `modules/` directory for any dynamic library files (`.so` on Linux, `.dylib` on macOS, and `.dll` on Windows). The names of the dynamic library files are unimportant – if it has a dynamic library extension, Arete will load it.

Typically, this directory will contain a single dynamic library, which is the result of compiling your game code.

### `res/`

The `res/` directory contains any assets needed by your project. You may create additional directories within `res/` and structure assets within this directory as you see fit.

`res/` is the root directory for any asset paths in your game code. For example, the path `"meshes/cube.glb"` in code references an asset at `res/meshes/cube.glb`.