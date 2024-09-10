There are two standard ways of representing a graph G = (V,E):
1. **Adjacency List**: Efficient for sparse graphs (when |E| << $|V|^2$
2. **Adjacency Matrix**: Useful for dense graphs or when we need to quickly check if an edge exists between two vertices.

Because the adjacency-list representation provides a compact way to represent sparse graphs (those for which $|E|$ << $|V^2|$) it is usually the method of choice. Conversely, we prefer the adjacency matrix when the graph is dense or when we need to tell quickly if there is an edge between two vertices.

## Adjacency-list representation
The adjacency-list representation of a graph G = (V,E) consists of an array Adj of |V| lists, one for each vertex in V. for each u in V, the adjacency list Adj[u] contains all the vertices v such that there is an edge (u,v) in E. That is, Adj[u] consists of all the vertices adjacent to u in G (or pointers to that vertices).

* If G is a **directed graph**, the sum of the lengths of all the adjacency lists is |E|, since an edge of the form (u,v) is represented by having v appear in Adj[u].
* If G is an **undirected graph**, the sum of the length of all the adjacency lists is 2|E|, since if (u,v) is an undirected edge, then u appears in v's adjacency list and vice versa.

The adjacency list is quite robust in that we can modify it to support many graph variants (such as weighted graphs, that is, graphs for which each edge has an associated weight)

A disadvantage of the adjacency-list is that we have to search in a list to determine whether a given edge (u,v) is present in the graph. The adjacency-matrix fixes this at the cost of using asymptomatically more memory.

## Adjacency-matrix representation
For the adjacency-matrix representation of a graph G = (V,E), we assume that the vertices are numbered 1,2,..,|V| in some arbitrary manner. Then the representation consists of a |V|x|V| matrix A = ( $a_{ij}$ ) such that:

* $a_{ij}$ = 1 if (i,j) is in E and 0 otherwise

* This representation requires O( $V^2$ ) memory, independent of the number of edges in the graph. 
* In an undirected graph, since (u,v) and (v,u) represent the same edge, A = $A^T$, in some applications we can use this to store only half of the entries.
* To represent a weighted graph, we can store the weight in a cell or max if there is no edge between u and v