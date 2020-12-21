### DW_Graph_Algo

This class we implements the interface - dw_graph_algorithms.  
The functions:

| Name | Description |
|------|-------------|
| DW_Graph_Algo() | Default constructor |
| init(directed_weighted_graph g) | Init the graph on which this set of algorithms operates on |
| getGraph() | Return the underlying graph of which this class works |
| copy() | Return a deep copy of this weighted graph |
| isConnected() | Returns true if there is a valid path from each node to each other node using BFS algorithm |
| shortestPathDist(int src, int dest) | Return the weight with the shortest Path between src and dest nodes |
| shortestPath(int src, int dest) | Return the list with the shortest Path between src and dest nodes |
| save(String file) | Saves this weighted (directed) graph to the given file name to json file |
| load(String file) | Load a graph to this graph algorithm from json file |
| loadFromString(String js) | Load a graph to this graph algorithm from json string |
| reverseGraph(directed_weighted_graph g) | Reverse all the edges direction of a graph |
| bfs(directed_weighted_graph g, int src) | BFS algorithm |
| dijkstra(int src) | Dijkstra algorithm |
