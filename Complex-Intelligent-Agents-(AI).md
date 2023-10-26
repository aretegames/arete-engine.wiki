Arete is undergoing early exploration of environment-based intelligent agents at significant scale through our ECS architecture and AI-System API. Intelligent Agents (aka AI NPCs) are programs that act autonomously in a given environment through making queries in the world. As artificial intelligence systems, IAs require the processing of massive amounts of data. This requires that data be laid out efficiently in a database.

Currently, intelligent agents are limited to chat-based (eg. ChatGPT) systems that lack the requisite sophistication needed to actually learn and adapt to the game environment. This is because for OOP engines data cannot be generically queried and data is allocated unpredictably, making queries slow. In Arete, all component data is publicly queryable in a database and data is allocated in fast-queryable layouts (similar data is predictably laid out adjacent to each other).

<p align="center">
  <img src="https://static.wixstatic.com/media/d87172_81da6d6eadb84bf9bf9980e4756b9b15~mv2.png" alt="AI ECS.png"/>
</p>
