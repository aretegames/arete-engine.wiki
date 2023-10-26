## Overview
We’re proud of what Arete has already achieved, but it’s an understatement to say that this is just the beginning. We have a long list of things we’re excited to build that we think will further evolve the game engine meta. The following are some examples.

## Full-frame task graphs
Render graphs revolutionized how render engines were able to handle a variety of workloads with state-of-the-art performance. We envision extending this concept to the entire frame, spanning both CPU and GPU tasks. No longer will simulation tasks be a black box to render tasks, and vice-versa. The work for a whole frame can be represented by a single directed acyclic graph, from input handling to pixel shading.
 
This feature fits naturally with Arete’s unified memory architecture, and further supports features like automatic multithreading and load balancing by opening up a world of parallelization opportunities.

<p align="center">
  <img src="https://static.wixstatic.com/media/99c35e_4a433c6b3e2e4ab3b717c5fdeffa3684~mv2.png" alt="task graph.png"/>
</p>



## Cross-compiled CPU/GPU code
In order to fully realize the potential of full-frame task graphs and load balancing, it is important that tasks can be run on both the CPU and the GPU. Arete supports this today, but requires that tasks be written and compiled separately for the CPU (ECS API) and the GPU (compute shaders), which is tedious and error-prone. We eventually plan to support code that can be written once and compiled for both CPU and GPU processing, either by leveraging the exciting work being done on projects like rust-gpu, or a custom scripting language.

## C#
C# runtime coming soon!

## Asynchronous AI API
The state-of-the-art for AI in games today is essentially chatbots which cannot truly experience and interact with the game world. We see this as a stepping stone to true autonomous agents which can experience and learn from the game world, but it will take more than just innovations in AI to get there. In order for AI to experience the world like the player, it needs to be able to “see” the world by making queries about the state of the world – i.e. what history does the player have with its faction, what objects on the floor can it use as a weapon, etc. These queries can quickly become complex, especially in larger open-world games.

This leads to two problems. The first is that these queries need to be made efficient, so that they finish in a reasonable time. ECS is a natural fit for this problem. Components make data easily queryable, and data is laid out in a predictable and efficient manner. The second problem is that, even when efficient, queries can take an unpredictable amount of time to run, and if the AI model is reasonably complex it will be running asynchronously in its own process or even on the cloud. Queries need access to the game state at arbitrary intervals in order to execute, but pausing the world to allow this would result in game-breaking frame stuttering. 

Arete already solves the first problem neatly, simply by way of utilizing a data-oriented architecture. The second problem is more challenging, but Arete was designed with this type of problem in mind – it is also an issue for the parallel execution of fixed-timestep systems like physics and networking. We plan to expand on this feature and expose a dedicated API designed to take asynchronous queries and neatly execute them, all while maintaining game performance and frame timing.