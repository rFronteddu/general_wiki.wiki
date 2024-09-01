* Depth-first search explores edges out of the most recently discovered vertex v that still has unexplored edges leaving it.
* Once all of v's edges have been explored, the search "backtracks" to explore edges leaving the vertex from which v was discovered. 
* This process continues until we have discovered all the vertices that are reachable form the original source vertex. 
* If any undiscovered vertices remain, then depth-first search selects one of them as a new source, and it repeats the search from that source. 
* The algorithm repeats this entire process until it has discovered every vertex.

Unlike breadth-first search, whose predecessor subgraph forms a tree, the predecessor subgraph produced by a depth-first search may be composed of several trees, because the search may repeat from multiple sources.

We define the predecessor subgraph differently:
* $G_p=(V,E_p)$
* $E_p$={(v.p,v) : v $\in$ V and v.p $\neq$ NIL}
* The predecessor subgraph of a depth-forest search forms a **depth-first forest** comprising several depth-first trees. 
* The edges in $E_p$ are tree edges.

* Depth-first search also timestamps each vertex. 
* Each vertex v has two timestamps: 
  * the first timestamp v.d records when v is first discovered (and grayed), 
  * and the second timestamp v.f records when the search finishes examining v's adjacency list (and blackens v).
* These timestamps are integers between 1 and 2|V|. 
* Since there is one discovery event and one finishing event for each of the |V| vertices u.d < u.f for each u. 
* Note that u is white before u.d, gray between u.d. and u.f, and black after u.f

## Algorithm
```
// Again the cost is O(V+E)
DFS(G)
    for each vertex u in G.V
        u.color = WHITE
        u.p = nil
    global time = 0
    for each vertex u in G.V
        if u.color == WHITE
            DFS-VISIT(G, u)

DFS-VISIT(G, u)
    u.d = ++time
    u.color = GRAY
    for each v in G.Adj[u]
        if v.color == WHITE
            v.p = u
            DFS-VISIT(G,v)
    u.color = BLACK
    u.f = ++time
``` 

* An important property of depth-first search is that discovery and finishing times have parenthesis structure,
  * if we represent the discovery of vertex u with a left parenthesis "(u" and its finishing with "u)" 
  * then the history of discoveries and finishing makes a well-formed expression in the sense that the parentheses are properly nested.

## Parenthesis theorem
In any DFS of a graph G = (V,E), for any two vertices u and v, exactly one of the following holds:
* [u.d, u.f] and [v.d, v.f] are entirely disjoint, and neither u nor v is a descendant of the other in the depth-first forest
* [u.d, u.f] is contained entirely within [v.d, v.f], and u is a descendant of v in a depth-first tree, or
* [v.d, v.f] is contained entirely within [u.d, u.f] and v is a descendant of u in a depth-first tree

## Classification of Edges
We can define four edge types in terms of the DF forest $G_p$ produced by a DFS on G:
* **Tree edges** are edges in the DF forest $G_p$. Edge (u,v) is a tree edge if v was first discovered by exploring edge (u,v)
* **Black edges** are those edges (u,v) connecting a vertex u to an ancestor v in a DF tree. We consider self-loops, which may occur in directed graphs, to be back edges.
* **Forward edges** are those nontree edges (u,v) connecting a vertex u to a descendant v in a DF tree.
* **Cross edges** are all other edges. They can go between vertices in the same DF tree, as long as one vertex is not an ancestor of the other, or they can go between vertices in different DF trees.

The DFS algorithm has enough information to classify some edges as it encounters them. The key idea is that when we first explore an edge (u,v), the color of the  vertex v tells us something about the edge:
* WHITE indicates a tree edge,
* GRAY indicates a black edge, and
* BLACK indicates a forward or cross edge.

Note that in a DFS of an undirected graph G, every edge of G is either a tree edge or a black edge.