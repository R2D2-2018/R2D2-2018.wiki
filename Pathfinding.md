## Description

This module is designed for pathfinding. A map is loaded into this module's own memory, the map is constructed using commands that link nodes together. Then an algorithm is selected via a command. Once these preconditions are set up correctly, a command can be run that contains a source and destination node. After the path has or hasn't been found, the information about the path is returned. Commands are sent via a library interface. This library interface turns the commands into I2C signals sent to a dedicated Arduino-based controller.

## Functionality

### Target functionality

The functionalities of this module are expressed in commands that look much like function calls. In early stages of development these commands will be ran on the host machine. In further versions of these module it is gladly seen that these these commands will propagate into I2C commands that use a slave microcontroller to do the calculations.

`calculatePath(source: NodeId, dest: NodeId, algorithm: AlgorithmId): Path`<br>
Calculates a path from source to dest using algorithm

`addNode(id: NodeId)`<br>
Adds a node to the graph with id

`removeNode(id: NodeId)`<br>
Removes a node with id from the graph

`addEdge(node0: NodeId, node1: NodeId)`<br>
Adds a bidirectional edge between node 0 and node 1 in the graph

`removeEdge(node0: NodeId, node1: NodeId)`<br>
Removes an edge between node 0 and node 1 in the graph. Even if the edge is unidirectional.

`addWeakEdge(node0: NodeId, node1: NodeId)`<br>
Adds a weak/unidirectional edge from node 0 to node 1 in the graph

`removeWeakEdge(node0: NodeId, node1: NodeId)`<br>
Removes an edge pointing from node 0 to node 1 from the graph. Even if the edge is bidirectional.

`Path(maxSize: size_t)`<br>
Creates a Path object with the size of maxSize.

### Current functionality

`calculatePath(source: NodeId, dest: NodeId, algorithm: AlgorithmId)`<br>
Calculates a path from source to dest using the BFS algorithm.

`addNode(id: NodeId)`<br>
Adds a node to the graph with id

`removeNode(id: NodeId)`<br>
Prints "Removed Node {id}"

`addEdge(node0: NodeId, node1: NodeId)`<br>
Adds a bidirectional edge between node 0 and node 1 in the graph

`removeEdge(node0: NodeId, node1: NodeId)`<br>
Print "Removed Edge between Node {node0} and Node {node1}"

`addWeakEdge(node0: NodeId, node1: NodeId)`<br>
Adds a weak/unidirectional edge from node 0 to node 1 in the graph

`removeWeakEdge(node0: NodeId, node1: NodeId)`<br>
Print "Removed Weak Edge between Node {node0} and Node {node1}"

### Nodes
Nodes are the backbone of pathfinding. In this module it is decided to use nodes, graphs and proven algorithms to run onto these graphs. In the current implementation, nodes have a reference to an external array of edges, which are located in dynamically allocated memory. Edges internally are nothing more than a `Node*`. Which allows for much simplicity. When enough nodes are chained together, a network will start to exist, called a graph.

### Object Pool
The object pool is a data structure that, in a way, tries to allow dynamic memory allocation within really limited parts of the memory. Since it is discouraged to use dynamic memory in embedded environments because it is inherently unstable and when a device runs for years, it may cause crashes sooner or later. This datatype is a much more managed way of allocating dynamic memory and is deemed to be much more reliable. The data that is hosted in this pool is meant to be information-only, which means no technical data, like return addresses or branch-influencing variables.<br>
The true purpose of the object pool inside the pathfinding module is to hold arrays of edges of nodes. Since a node has references to other nodes in the form of edges. Edges are required to be dynamically allocated since it is not known at compile time how many edges a node may have, or even how many nodes there are. 

## Required Hardware

This part describes what hardware is necessary to implement the module. It should also describe all choices made that lead to that specific piece of hardware. Potential replacements and expansions should also be mentioned.

### Pin Layout Diagram

This part describes how the hardware should be wired to the microcontroller controlling it, ideally using a Fritzing diagram. If the hardware you're using is not available on Fritzing, it should be noted that there are a lot of third party resources for Fritzing models. Using this diagram, everyone should be able to get the module up and running without any modifications - the diagram should be concise and clear. If the module you're describing runs in a desktop/laptop environment, this parahraph should not be necessary.

## Software dependencies

This part describes what extra software is necessary to use the module, i.e. OpenCV, but should also describe which version of the Build Environment should be used (Arduino, PC, etc.).

### Install and user Guide

This subparagraph should describe how and where this extra software should be installed, and how it should be set up to work with the module. If this requires special interaction with the build environment (i.e. different commands to generate the build files) this should be mentioned here as well.

## Class Diagram

![Pathfinding Class Diagram](img/pathfinding-class-diagram.png)

| Element       | Description   |
| :-----------: |---------------|
| Pathfinding Namespace | This is the top level layer of this module. All external communications are received through the functions defined in this namespaces. All other classes are internal and not meant for direct invocations from external modules. |
| Path Class | Currently this class is unimplemented. The purpose of this class will be to contain a list of nodes. The challenge of this class is that the length of the path found is variable. Which is why it is currently unimplemented. |
| Graph Class | This is the internal component that holds a list of nodes and a list of edges. Nodes referred to via pointers and are not physically part of instances of this class. |
| Node Class | The node class is a node inside a bigger graph. A node can refer to different edges which are basically pointers to other nodes. A node has a state and a parent. The parent of a node is used for tracing back the found path calculated by algorithms like Breadth First Search. |
| PathfindingAlgorithm Interface | This is an interface with only a function declaration `findPath(begin: Node&, end: Node&, path: Node**, len: uint, travelled: uint*): SuccessState` Implementations of this interface must implement the findPath function in order to function correctly. |
| AStar Class | Unimplemented |
| BestFirstSearch Class | Unimplemented |
| BreadthFirstSearch Class | Implemented and tested |
| Queue Class | Header only class due to its simplicity. The queue is a embedded-friendly implementation of a queue datatype. |

## Tests

This paragraph showcases all tests that prove that the current fuctionality works. For hardware tests, this could mean photos and/or videos, as can be seen on [the Temperature wiki page.](https://github.com/R2D2-2018/R2D2-2018/wiki/Temperature#evaluation). For logic tests, code snippets and links to Travis logs should be enough.

## Development Log

## Sprint 6
This sprint has been mostly about figuring out how to progress the algorithms. We found that the current node & edge system might not be the best solution in terms of the algorithms (primarily focused on a* right now) and it would make it way more complicated then it should be. This is why we recommend a small rework of the nodes system where the distances to each node and the bordering nodes are saved in the nodes themselves, not in the edges. This however would not be smart to pull through in the final days of the project, as it would also cause a disruption for the other modules using the same code. We would also have no time to discuss this in depth with the other teams as we came to this realization at too late a time.
- Vector class is in progress, but scrapped in favor of building it internally, WIP
- [A star algorithm] has been researched, but due to reasons above not further developed due to time constraints.
- Module now builds and runs on an arduino by converting the current PC demo template to the arduino template.

## Sprint 5
- No finished cards. However, there has been a start at the following VS.
- [A star algorithm](https://trello.com/c/ZLwhPCs5/29-vs4-find-path-with-varying-algorithm)
- A start has been made for a Path class and a Vector class. The Vector class was to replace the std::vector, in order to make the Path class of changable size. This idea is cancelled, because it ended up being too difficult too complete.
- [Vector class](https://trello.com/c/xNW7zarL/44-vs5-save-path)

## Sprint 3
Completed cards:
- [Library interface](https://trello.com/c/e6DtfMHJ/40-vs2-library-interface-1)
- [Path Source Selection](https://trello.com/c/3pmoNwzl/34-vs2-path-source-selection-1)

## Sprint 2
Completed cards:
- [Node Datatype](https://trello.com/c/HhnOh1sm/14-vs1-node-datatype-3)
- [BFS](https://trello.com/c/qzItScyp/33-vs1-breadth-first-search-algorithm-3)

## Sprint 1
Completed cards:
- [Created classes](https://trello.com/c/qenioaMD/8-create-mock-classes)
- [Programmable map](https://trello.com/c/HhnOh1sm/14-programming-a-map)

## Research Summary
In our research we found that the best way of changing from 2d map without edges and waypoints to a map usable for a pathfinding algorithm. Is a polygonal map combined with edge movement. The best pathfinding algorithm to go from a single start waypoint to a single destination waypoint is the A* algorithm, because it finds the shortest path the quickest. If you want to go from a single starting waypoint to multiple destination waypoints Dijkstra should be used. Because it is faster for finding multiple paths to destinations.

Full research: https://drive.google.com/open?id=1OyJS0S9BCHFEy3T-DO8l6Lx9GXlpzbkKvEKSrfv_P2Y
### Software Advice
The A* algorithm works the fastest when looking for the fastest path.  
Make a polygon map with the object as the polygons.  
Use edge movement to move around the objects.
