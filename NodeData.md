### NodeData

This class we implements the interface - node_data.  
The functions:

| Name | Description |
|------|-------------|
| NodeData() | Default constructor |
| NodeData(int key) | Constructor that getting the key |
| NodeData(NodeData n) | Constructor that get NodeData and do deep copy |
| int getKey() | Returns the key (id) associated with this node |
| getLocation() | Returns the location of this node |
| setLocation(geo_location p) | Allows changing this node's location |
| getWeight() | Returns the weight associated with this node |
| setWeight(double w) | Allows changing this node's weight |
| getInfo() | Returns the remark (meta data) associated with this node |
| setInfo(String s) | Allows changing the remark (meta data) associated with this node |
| getTag() | Temporal data |
| setTag(int t) | Allows setting the "tag" value for temporal marking an node |