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
Calculates a path from source to dest using the BFS or A* algorithm.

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

### AStar Algorithm
The A* algorithm is a best-first search algorithm. It is used with weighted graphs to determine the path with the least cost from a given starting node to a given end node. The algorithm slowly extends the path from the starting node, picking the "next best" node based on the cost between the current node and the potential next one, and a heuristic function that estimates the cost of the path from the potential next node as a whole. Ideally, the heuristic function used is admissible to the specific problem that is being solved, meaning that it does not overestimate the actual cost. For this algorithm each node has 2 scores, a G score and an H score. The G score is set by the user, the H score is determined by the used heuristic function.

The implementation used in this module is one consisting of a closed set and an open set of Node *'s. As long as the open set still contains nodes we check all the open nodes, and pick the one with the lowest total score. If, at this point, the node with the lowest score is the end node, the algorithm stops. Otherwise, we add the current node to the closed set and remove it from the open set. We then loop through all the current Node*'s neighbours and check if they're in the open set. If one is, we set its parent to the current node, and update it's G score to the total cost of the path so far, plus 10. If a neighbour is not in the open set we add it after setting it's parent to the current node and updating the G score and H Score. When the open set is empty we have either found a path, or there is no path available, or the heuristic function was not admissible.

## Required Hardware

This module only requires an Arduino that is capable of running the code. It has been tested to work on a Arduino Due.

## Software dependencies
- BMPTK++ Arduino build environment

### Install and user Guide
This module uses the default BMPTK++ build environment for Arduino, see the [Development Workflow](https://github.com/R2D2-2018/R2D2-2018/wiki/Development-Workflow) page for more info.

## Class Diagram

![Pathfinding Class Diagram](img/pathfinding-class-diagram.png)

| Element       | Description   |
| :-----------: |---------------|
| Pathfinding Namespace | This is the top level layer of this module. All external communications are received through the functions defined in this namespaces. All other classes are internal and not meant for direct invocations from external modules. |
| Path Class | Currently this class is unimplemented. The purpose of this class will be to contain a list of nodes. The challenge of this class is that the length of the path found is variable. Which is why it is currently unimplemented. |
| Graph Class | This is the internal component that holds a list of nodes and a list of edges. Nodes referred to via pointers and are not physically part of instances of this class. |
| Node Class | The node class is a node inside a bigger graph. A node can refer to different edges which are basically pointers to other nodes. A node has a state and a parent, along with a G score and an H score. The parent of a node is used for tracing back the found path calculated by algorithms like Breadth First Search. The G and H scores are used by the A* algorithm|
| PathfindingAlgorithm Interface | This is an interface with only a function declaration `findPath(begin: Node&, end: Node&, path: Node**, len: uint, travelled: uint*): SuccessState` Implementations of this interface must implement the findPath function in order to function correctly. |
| AStar Class | Implemented and tested |
| BestFirstSearch Class | Unimplemented |
| BreadthFirstSearch Class | Implemented and tested |
| Queue Class | Header only class due to its simplicity. The queue is a embedded-friendly implementation of a queue datatype. |

## Tests
The module is a bit inconsistent when it comes to successfully running it. It can compile and run on travis, as shown [here](https://travis-ci.org/R2D2-2018/PATHFINDING/builds/397689059) and on Julian's laptop(The original creator), as shown in the following image.
[[img/pathfinding_unit_tests.png]]

This is because it won't run on gcc version 6, 7 and 8. It will run on version 5 on Linux. Other versions haven't been tested.

### AStar
The tests run for the A* algorithm have been done with basic weighted graphs. In all cases strong edges were used. The tests showed that the lack of a heuristic function at this moment is very noticeable. Often the algorithm breaks early, because the path it has taken is not the correct one. The addition of an admissible Heuristic Function will change this drastically. In the cases where the algorithm did complete, the path taken was the right one.

## Development Log

### Extra Sprint
In this extra sprint the A* algorithm has been implemented into the earlier working code. The aforementioned rework did not need to take place. Nodes have been updated to include a G and H score. Currently the maximum path length that the A* algorithm can handle is 64 nodes. Any more than that and the algorithm will cancel and return an error. 
- Currently there is no heuristic formula implemented for calculating the H score. It will always be set to 0.
- Recommend rework from the ground up before using on the currently decided upon hardware. The risk of information loss is too high with a maximum path length. 

### Sprint 6
This sprint has been mostly about figuring out how to progress the algorithms. We found that the current node & edge system might not be the best solution in terms of the algorithms (primarily focused on a* right now) and it would make it way more complicated then it should be. This is why we recommend a small rework of the nodes system where the distances to each node and the bordering nodes are saved in the nodes themselves, not in the edges. This however would not be smart to pull through in the final days of the project, as it would also cause a disruption for the other modules using the same code. We would also have no time to discuss this in depth with the other teams as we came to this realization at too late a time.
- Vector class is in progress, but scrapped in favor of building it internally, WIP
- [A star algorithm] has been researched, but due to reasons above not further developed due to time constraints.
- Module now builds and runs on an arduino by converting the current PC demo template to the arduino template.

### Sprint 5
- No finished cards. However, there has been a start at the following VS.
- [A star algorithm](https://trello.com/c/ZLwhPCs5/29-vs4-find-path-with-varying-algorithm)
- A start has been made for a Path class and a Vector class. The Vector class was to replace the std::vector, in order to make the Path class of changable size. This idea is cancelled, because it ended up being too difficult too complete.
- [Vector class](https://trello.com/c/xNW7zarL/44-vs5-save-path)

### Sprint 3
Completed cards:
- [Library interface](https://trello.com/c/e6DtfMHJ/40-vs2-library-interface-1)
- [Path Source Selection](https://trello.com/c/3pmoNwzl/34-vs2-path-source-selection-1)

### Sprint 2
Completed cards:
- [Node Datatype](https://trello.com/c/HhnOh1sm/14-vs1-node-datatype-3)
- [BFS](https://trello.com/c/qzItScyp/33-vs1-breadth-first-search-algorithm-3)

### Sprint 1
Completed cards:
- [Created classes](https://trello.com/c/qenioaMD/8-create-mock-classes)
- [Programmable map](https://trello.com/c/HhnOh1sm/14-programming-a-map)

### Research Summary
In our research we found that the best way of changing from 2d map without edges and waypoints to a map usable for a pathfinding algorithm. Is a polygonal map combined with edge movement. The best pathfinding algorithm to go from a single start waypoint to a single destination waypoint is the A* algorithm, because it finds the shortest path the quickest. If you want to go from a single starting waypoint to multiple destination waypoints Dijkstra should be used. Because it is faster for finding multiple paths to destinations.

Full research: https://drive.google.com/open?id=1OyJS0S9BCHFEy3T-DO8l6Lx9GXlpzbkKvEKSrfv_P2Y
#### Software Advice
The A* algorithm works the fastest when looking for the fastest path.  
Make a polygon map with the object as the polygons.  
Use edge movement to move around the objects.
