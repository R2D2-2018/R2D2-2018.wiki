Trello link: https://trello.com/c/ckiZElea/65-pathfinding-module

# Pathfinding
This module will find a path from a start position to a destination position.
Given a starting position, the destination and the roadmap, it will find a path from A to B.
An extra parameter can be passed to determine whether the safest path or the fastest path should be chosen.
This module should be able to recognize unaccessable spots on the roadmap and take this concept into consideration when calculating a path.

## Functionalities:
- Load map into memory provided by an external source
- Calculate path from source to destination
- Select algorithm

## Class Diagram
![Pathfinding Class Diagram](img/pathfinding-class-diagram.png)

# Development Log

## Sprint 1
Completed cards:
- [Created classes](https://trello.com/c/qenioaMD/8-create-mock-classes)
- [Programmable map](https://trello.com/c/HhnOh1sm/14-programming-a-map)
## Sprint 2:
Completed cards:
- [Node Datatype](https://trello.com/c/HhnOh1sm/14-vs1-node-datatype-3)
- [BFS](https://trello.com/c/qzItScyp/33-vs1-breadth-first-search-algorithm-3)

# Research Summary
In our research we found that the best way of changing from 2d map without edges and waypoints to a map usable for a pathfinding algorithm. Is a polygonal map combined with edge movement. The best pathfinding algorithm to go from a single start waypoint to a single destination waypoint is the A* algorithm, because it finds the shortest path the quickest. If you want to go from a single starting waypoint to multiple destination waypoints Dijkstra should be used. Because it is faster for finding multiple paths to destinations.

Full research: https://drive.google.com/open?id=1OyJS0S9BCHFEy3T-DO8l6Lx9GXlpzbkKvEKSrfv_P2Y
## Software Advice
The A* algorithm works the fastest when looking for the fastest path.
Make a polygon map with the object as the polygons.
Use edge movement to move around the objects.
