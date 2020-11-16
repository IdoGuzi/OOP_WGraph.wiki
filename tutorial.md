welcome to the WGraph tutorial page!


### node_info
node_info is an interface that represent a vertex in a graph.  
this interface doesn't have an open implementation in this project,  
and accessing a node is done only through a graph.

### weighted_graph
weighted_graph is an interface representing a undirectional weighted graph.
WGraph_DS is the class that implements it, using the interface is recommended.

the methods of this interface (see javaDoc for the full documentation):
* getNode - to get a node from the graph
* addNode - to add node to the graph
* hadEdge - to know if a edge between 2 vertices exist
* getEdge - to get the edge
* connect - to add an edge
* getV - to get all the vertices in the graph
* getV(int) - to get the neighbors of a specific vertex
* removeNode - to remove a node from the graph
* removeEdge - to remove an edge from the graph
* nodeSize - to get the number of vertices in the graph
* edgeSize - to get the number of edges in the graph 
* getMC - to get the number of changes in the graph

to contract an graph object:
```java
weighted_graph g = new WGraph_DS();
```
to create a deep copy of an already existing graph
```java
weighted_graph g1 = new WGraph_DS(g);
```
examples:
```java
weighted_graph g = new WGraph_DS();
g.addNode(2);
g.addNode(5);
g.addNode(8);
g.connect(2,8,6.3); // connecting node with key of 2 to the node with key 8 with an edge with weight 6.3
int nodes = g.nodeSize(); //nodes will be initialized with the Integer 3.
g.removeNode(5);
```


### weighted_graph_algorithms
weighted_graph_algorithms is an interface that can hold an weighted graph object and perform 
"basic" graph theory algorithms such as:
* is Connected - is there a path from **every** vertex to **every** vertex in the graph 
* shortest path - to get the shortest path from one node to another.
* shortest path distance - to get the distance of the shortest path from one node to another.

the implementing class is WGraph_Algo, just like the graph itself use the interface for simplicity.
More of the interface methods:
* init - to assign new graph to graph algorithms object
* copy - to create a deep copy of the assigned graph.
* getGraph - to get the graph
* save - to save the assigned graph to a file (using json format)
* load - to assign new graph to the object from a file (json format)

examples:
```java
weighted_graph_algorithms ga = new WGraph_Algo(g); //g some already existing graph
List<node_info> path = ga.shortestPath(2,8); 
double dist = ga.shortestPathDist(2,8);
boolean connectivity = ga.isConnected();
ga.save("file.txt");
```