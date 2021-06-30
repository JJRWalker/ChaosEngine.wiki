Listed here are the binary file layouts for level data saved by Chaos Engine.

## Version 0

| Data        | Description | Data type   | Size (bytes)|
| ----------- | ----------- | ----------- | ----------- |
| Node Count  | Number of root nodes in the level. Does not include children as each root node will have a different number of children | size_t | 8 |
| Child Count | for each root node in the level we store a child count before the root node binary data | size_t |  8 |
| Node Size   | for the root and each child, just before the binary data itself there is the size in bytes for the node we are about to read in |size_t|  8 |
| Node data   | actual node data to be loaded into nodes | void*|  Node Size (variable) |