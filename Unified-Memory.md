## Concept
Unified memory is a hardware concept in which the CPU and the GPU share the same pool of main memory, or RAM. Almost all modern platforms implement some sort of unified memory: mobile phones, VR headsets, many laptops, and even consoles. The only major exception to this are desktop PCs, in which GPUs have their own onboard "discrete" memory, separate from system RAM.

Despite the widespread adoption of unified memory platforms, game engines have done little to take advantage of the new possibilities offered by these systems. That changes with Arete.

## Arete's Approach

Arete was built from day one to support unified memory as a first-class target, while maintaining performance dominance on discrete memory systems. This results in the elimination of significant per-frame overhead, and opens up entirely new optimization opportunities. This is one of Arete's most important innovations.

Traditional game engine architecture requires that each processor maintains its own copy of the state of the world -- even on unified memory platforms. With Arete, when built for a unified memory platform, data is stored in a single memory location accessible by both the CPU and the GPU. This eliminates the CPU -> GPU copying that needs to happen every frame. For smaller scenes with few objects, this cost isn't significant, but it becomes a real bottleneck in more complex scenes with lots of moving objects.

<p align="center">
  <img src="https://static.wixstatic.com/media/99c35e_d35302edeb9c4be38f1f2ef657f4a5cb~mv2.png" alt="Traditional Architecture vs Unified Memory Architecture"/>
</p>

## Load Balancing (in development)
One of the main optimization opportunities that arises from a unified memory architecture is load balancing, i.e. the ability to move work between the CPU and the GPU dynamically, even on a frame-to-frame basis. Because data is in a location and layout that both processors can access, it is trivially possible to have either processor run tasks that operate on the data. With traditional engines, this is not possible, because the CPU or the GPU may not have access to all the data required to run certain tasks.

An example of this is already implemented in Arete with render culling, a task which determines which objects are visible on screen and need to be drawn. Arete allows this task to run either on the CPU or the GPU, depending on whatever the current system bottleneck is. If the CPU is the current system bottleneck, Arete will move culling to the GPU, thus better balancing system load and increasing overall FPS. Arete even allows culling to be balanced on discrete memory systems.

<p align="center">
  <img src="https://static.wixstatic.com/media/99c35e_b0e8deb415744fda8ed15027f02ad22b~mv2.png" alt="load balancing.png"/>
</p>

​​On platforms with a fixed hardware configuration, like consoles, this feature is less important, because developers can accurately determine a balanced task distribution between the CPU and the GPU. But on other platforms, like custom-built PCs and the massive Android market, hardware varies wildly and it is impossible to predict where the system bottleneck will be. That's where this feature really shines. **Arete's load balancing effectively solves hardware fragmentation, allowing game developers to simply write code and not worry about how it will run.**