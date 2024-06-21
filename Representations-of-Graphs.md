There are two standard ways of representing a graph G = (V,E):
* as a collection of adjacency lists
* as an adjacency matrix.

Because the adjacency-list representation provides a compact way to represent sparse graphs (those for which $|E|$ << | $V^2$ |) it is usually the method of choice. Conversely, we prefer the adjacency matrix when the graph is dense or when we need to tell quickly if there is an edge between two vertices.