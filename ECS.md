## What is ECS?
ECS or “Entity Component System” is a game-programming paradigm that allows potentially massive performance increases over the classic object-oriented game-programming paradigm used by many engines.

Rather than tightly coupling game object data and behavior, as you would by using an OOP class, ECS splits up data and behavior into separate “Components” and “Systems”. “Entities” are composed of a collection of components, and systems process entities with specific sets of components.

For an introduction to ECS and how it is used in Arete, see [this page](https://github.com/aretegames/arete-engine/wiki/Basics:-ECS).

## ECS and Data-Oriented Design
Unlike with classic object-oriented programming, ECS allows game engines to have much more control over how data is stored and processed. When done properly, this can result in huge performance improvements, especially when large entity counts are involved.

<p align="center">
  <img src="https://static.wixstatic.com/media/99c35e_0ad57dc25a1e47c8840c6f9be787aa67~mv2.png" alt="load balancing.png" width="800"  />
</p>

Arete takes this data-oriented design to a new level, providing massive performance increases in all scenarios, even in more general cases with lower entity counts.

## Is Arete strictly an ECS engine?
For now, the only way to build games with Arete is with ECS. But we know that ECS is overkill for many situations, and nothing about the internal design of Arete limits the API to ECS. In the future we plan to add more ways to create games with Arete.