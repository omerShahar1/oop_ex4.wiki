represent the graph and its components (nodes, edges and location in space).

## graph class:
* in the graph class we created one constructors that build the graph from given json file string.
* we used hash map to store the nodes information (key is the node id and the value is the Node itself).
* we used hash map to store the Edges information (key is the String made from the edge src id, comma and the edge dest id. The value is the Edge).
* integer MC will be use to count changes in the graph.
* we used hash map inside hash map to store the out edges inforamtion (first key is the src id and the second is the dest id).
* we used hash map inside hash map to store the in edges inforamtion (first key is the src id and the second is the dest id).
* we used hash map to store changes of specific node outEdges (key is node id and value is amout of changes we made in edges coming out of the node).
* in order to remove a node from the graph we will use the edges iterator who will go over all the edges and remove them if the src or dest values mach with the selected node.
then we will delete the node from the hash map by using its id number.
* in order to remove an edge we will remove it from the 3 hash map in the graph. (edges hash map, out edges hash map and in edges hash map).


## Location class
* implementation for 3 dimension point in space
* each object has 3 Doubles (the x value, y value and z value)
* double distance function receive another point in space and return the distance.




## Node class
* Implements node on a graph.
* each object has Integer "id", Double "weight" and Location object "location" represent its location in our space.


## Edge class
* Implements the edge of the graph.
* each object has two Integers "src" and "dest" representing the id's of the source node and destination node, Double "weight", String "info" and Integer "tag".