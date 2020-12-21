### EdgeData

This class we implements the interface - edge_data.  
The functions:

| Name | Description |
|------|-------------|
| EdgeData(int src,int dest,Double weight) | constructor that get src node dest node and weight |
| getSrc() | The id of the source node of this edge |
| getDest() | The id of the destination node of this edge |
| getWeight() | the weight of this edge (positive value) |
| getInfo() | Returns the remark (meta data) associated with this edge |
| setInfo(String s) | Allows changing the remark (meta data) associated with this edge |
| getTag() | Temporal data |
| setTag(int t) | This method allows setting the "tag" value for temporal marking an edge |