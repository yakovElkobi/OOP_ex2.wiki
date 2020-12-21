### DWGraph_DS

This class we implements the interface - directed_weighted_graph.  
The functions:

| Name | Description |
|------|-------------|
| DWGraph_DS() | default constructor |
| getNode(int key) | Returns the node_data by the node_id |
| getEdge(int src, int dest) | Returns the data of the edge (src,dest), null if none |
| addNode(node_data n) | Adds a new node to the graph with the given node_data |
| connect(int src, int dest, double w) | Connect the src and dest nodes with wighted given |
| getV() | Returns a pointer for the all nodes in graph |
| getE(int node_id) | Returns a pointer for the all the edges getting out of the given node |
| removeNode(int key) | Remove the given node by key |
| removeEdge(int src, int dest) | Remove the edge from the graph between the tow nodes |
| nodeSize() | Returns the number of nodes in the graph |
| edgeSize() | Returns the number of edges in the graph |
| getMC() | Returns the Mode Count |