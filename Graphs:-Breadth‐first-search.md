Given a graph G = (V,E) and a distinguished source vertex s, BFS systematically explores the edges of G to 
* discover any vertex that is reachable from s
* computes the distance from s to each reachable vertex.\
* produces a BF tree with root s that contains all reachable vertices.  
  * For any vertex v reachable from s, the simple path in the BF tree from s to v corresponds to a shortest path from s to v in G, that is, a path containing the smallest number of edges. 
* Works on directed and undirected graphs

BFS is so named because it expands the frontier between discovered and undiscovered vertices uniformly across the breadth of the frontier. That is, the algorithm discovers all vertices at distance k from s before discovering any vertices at distance k+1

To keep track of progress, BFS colors each vertex white, gray, or black. All vertices start out white and may later become gray and then black. A vertex is discovered the first time it is encountered during the search, at which time it becomes nonwhite. If (u,v) is in E and u is black, then v is either gray or black; that is, all vertices adjacent to black vertices have been discovered. Gray vertices may have some adjacent white vertices; they represent the frontier between discovered and undiscovered vertices. 

BFS constructs a BF tree, initially containing only its root, which is the source vertex s. Whenever the search discovers a white vertex v in the course of scanning the adjacency list of an already discovered vertex u, the vertex v and the edge (u,v) are added to the tree. We say that u is the predecessor or parent of v in the BF tree. Since a vertex is discovered at most once, it has at most one parent. 

```
// G expressed as adjacency list
// G.p parent/predecessor
// G.d distance from s
// Note that the running time is O(V) for the initialization + O(E) to explore the adjacency
BFS(G, s)
    for u in G.V - {s}
        u.color = WHITE
        u.d = max
        u.p = nil

    s.color = GRAY
    s.d = 0
    s.p = nil
    
    let q be a FIFO queue
    q.add(s)

    while !q.isEmpty()
        u = q.poll()
        for each v in G.Adj[u]
            if v.color == WHITE
                v.color = GRAY
                v.d = u.d + 1
                v.p = u
                q.add(v)
        u.color = BLACK

// runs in linear time in the number of vertices in the path printed,
// since each recursive call is for a path one vertex shorter
printPath(G, s, v)
    if v == s
        print s
    elseif v.p == nil
        print "no path from " s " to " v "exists"
    else printPath(G, s, v.p)

```

## Shortest Path
Define the shortest-path distance $\delta(s,v)$ from s to v as the minimum number of edges in any path from vertex s to vertex v; if there is no path this distance is max. We call a shortest path any path of length $\delta(s,v)$ from s to v.

## Breath-first trees
The procedure BFS builds a BF tree as ait searches the graph. The tree corresponds to the p attributes. More formally. for a graph G = (V,E) with source s, we define the predecessor subgraph of G as 
$$G_p = (V_p, E_p)$$

Where 

* $V_p$ = { $v \in V : v.p \neq nil$ } U {s}
* $E_p$ = { $(v.p,v) : v \in V_p$ - {s}}

The predecessor subgraph $G_p$ is a BF tree if $V_p$ consists of the vertices reachable from s and, for all v in $V_p$ the subgraph $G_p$ contains a unique simple path from s to v that is also a shortest path from s to v in G. A BF tree is in fact a tree, since it is connected and | ${E_p}$ | = | $V_p$ | - 1.


