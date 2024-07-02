* A **Directed Graph** G is a pair (V,E) where V is a finite set and E is a binary relation on V. Edges are represented by arrows.
  * edges have directions
  * a directed graph with no self-loops is called **simple**
* An **Undirected Graph** E consists of unordered pairs of vertices, rather than ordered pair. 
  * edges have no directions
  * self loops are forbidden.
* If (u,v) is an edge in a directed graph, 
  * (u,v) is incident from or leaves u 
  * (u,v) is incident to or enters v
  * v is adjacent to u (in undirected graphs this relation is symmetric)
* The **degree of a vertex** in an undirected graph is the number of edges incident on it (number of edges that leave the vertex)
* A vertex is **isolated** if its degree is 0 (has no edges that enter it)
* In Directed graphs we talk about out-degree and in-degree for edges that leaves and enter a vertex respectively.
* **A path of length k** from vertex u to u' in E is a sequence of vertices ( $v_0$, $v_1$, ..., $v_k$ ) such that $v_0$ = u and $v_k$ = u' and where all the vertices in the sequence are in E. 
* **The length of a path** is the number of vertices in the path
* **A path is simple** if all vertices in the path are distinct.
* **A undirected graph path is simple** if it contains no simple cycle (all vertices in the path are different excluding the starting and ending)
* **An undirected graph is connected** if every vertex is reachable from all other vertices
* A **component** is a connected subgraph of an undirected graph that is not part of a larger connected subgraph.
* **The connected components of an undirected graph** are the equivalence classes of vertices under the "is reachable from" relation.
* **A undirected graph is connected** if it has exactly one connected component.
* **The edges of a component** are those that are incident on only the vertices of the component
* A directed graph is **strongly connected** if every two vertices are reachable from each other.
* The **strongly connected components** of a directed graph are the equivalence classes of vertices under the "are mutually reachable" relation.
* A directed graph is **strongly connected** if it has only one strongly connected component.
* **Two graphs are isomorphic** if we can relabel the vertices of G to be vertices of G' maintaining the corresponding edges in G and G'.
* **A forest** is an undirected graph in which any two vertices are connected by at most one path. 
* Equivalently, a forest is an undirected acyclic graph, all of whose connected components are trees; in other words, the graph consists of a disjoint union of trees.