## Overview
Render graphs revolutionized how render engines were able to handle a variety of workloads with state-of-the-art performance. We envision extending this concept to the entire frame, spanning both CPU and GPU tasks. No longer will simulation tasks be a black box to render tasks, and vice-versa. The work for a whole frame can be represented by a single directed acyclic graph, from input handling to pixel shading.
 
This feature fits naturally with Arete’s unified memory architecture, and further supports features like automatic multithreading and load balancing by opening up a world of parallelization opportunities.

<p align="center">
  <img src="https://static.wixstatic.com/media/99c35e_4a433c6b3e2e4ab3b717c5fdeffa3684~mv2.png" alt="task graph.png"/>
</p>