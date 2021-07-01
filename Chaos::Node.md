## Description
Nodes in Chaos Engine are like entities in other engines, originally Chaos Engine followed a similar approach to Unreal and Unity opting for an Entity Component type structure. However, this proved to encourage using an over-engineered solution for storing entities and their components. Also the more they developed, components seemed to take on the same functions as entities. This is why I have decided to use a node-based system instead, where nodes can have children of the same type as themselves. Godot happens to use a similar system, however, it's much more in-depth than this one is. There is simply a 2D array of node pointers on a level object that contains the root node at [x][0] and all its children after that. Some optimizations will need to be made in terms of memory layout so all the node data is stored in one big block of memory.

## Functions
[to be complete later]

## Variables
[to be complete later]

## Binary Data Layout 
Nodes are saved in level files as binary objects. The data layout of each type of node will differ, due to this, there is a base function for saving a node as binary chars. This can be overridden by derived nodes in order to save them inside the level correctly

The base node layout in the order they appear is as follows 

### Version 0

| Data        | Description | Data type   | Size (bytes)|
| ----------- | ----------- | ----------- | ----------- |
| Version  | Used to determine how a node should be loaded back in later | uint32_t | 4 |
| Type | Used to determine which type of node to initialise on load | uint32_t | 4 |
| Name Size | The length of the string used to store the display name of the node | size_t |  8 |
| Name   | The string for the name of the node itself | char[] | Name Size (variable) |
| ID | The ID corresponds to the x position in the level node array | uint32_t | 4 |
| Sub ID | The Sub ID corresponds to the y position in the level node array, also used as the node child index | uint32_t | 4 |
| Child Count | Number of child nodes a node has | size_t | 8 |
| Transform | Local position, scale and rotation data relative to parent node | float[16] | 64 |
| Global Transform | Global position, scale and rotation data using world coordinates | float[16] | 64 |
| Enabled | If the node should be loaded in the enabled state | bool | 1 |