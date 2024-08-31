We can model the problem of optimally wiring together the pins of several electrical components using a **connected** (each pair of vertices are connected by a path of distinct edges), **undirected** (edges have no direction) **graph** G = (V,E), 
* where V is the set of pins, 
* E is the set of possible interconnections, 
* and for each edge (u,v) $\in$ E, we have a weight w(u,v) specifying the cost (amount of wire needed) to connect u and v. 

We then **wish to find an acyclic subset T $\subseteq$ E** that connects all of the vertices and whose total weight w(T) is minimized.


$$
w(T) = \sum_{(u,v) \in T} w(u,v)
$$

Since T is acyclic and connects all of the vertices, it must form a tree (called spanning tree since it spans the graph G). **The problem of determining T is called the minimum-spanning-tree problem**.

Two famous algorithm to solve this problem are **Krushkal's algorithm and Prim's** algorithm.

## Growing a minimum spanning tree
Assume a **CUG** (connected, undirected graph) G = (V,E) with a weight function w:E->R, and we wish to find a MST for G. A generic algorithm can use a greedy strategy to grow the MST one edge at a time. The generic method manages a set of edges A, maintaining the following loop invariant:

```
Prior to each iteration, A is a subset of some minimum spanning tree.
```

At each step, we determine an edge (u,v) that we can add to A without violating this invariant, in the sense that A $\cup$ {(u,v)} is also a subset of a MST. We call such an edge **a safe edge for A**.

```
GenericMST(G, w)
    A = {}
    while A does not form a spanning tree, 
        find an edge (u,v) safe for A
        A = A U {(u,v)}
    return A
```

## Recognizing safe edges
* A **cut** (S, V-S) of an undirected graph G = (V,E) is a partition of V. 
* We say that an edge (u,v) $\in$ E **crosses** the cut (S,V-S) if one of its endpoints is in S and the other is in V-S.
* We say that a cut **respects** a set A of edges if no edge in A crosses the cut. 
* An edge is a **light edge** crossing a cut if its weight is the minimum of any edge crossing the cut.
* w is a real-valued weight function

## Theorem
* Let G = (V,E) be a CUG with a weight function w defined on E. 
* Let A $\subset$ E that is included in some MST for G
* let (S,V-S) be any cut of G that respects A
* let (u,v) be a light edge crossing (S,V-S).
  * Then, edge (u,v) is safe for A.

Proof:
* Let T be a MST that includes A, and assume it does not contain the light edge (u,v)
* Let's built T' another MST that includes A U {(u,v)} to show that it is a safe edge for A.
* (u,v) forms a cycle with the edges on the unique simple path p from u to v in T. 
* Since u and v are on opposite side of the cut, at least one edge in T lies on p from u to v. 
* Since u and v are on opposite sides of the cut, at least one edge (x,y) in T lies on p and also crosses the cut. 
  * (x,y) must not be in A because the cut respects A. 
  * (x,y) is on p from u to v in T so removing (x,y) breaks T into two components (a connected subgraph of an undirected graph that is not part of a larger connected subgraph). 
* adding (u,v) reconnects them to form a new spanning tree T' = T - {(x,y)} U {(u,v)}
* Since (u,v) is a light edge crossing the cut, and (x,y) also crosses this cut
  * w(u,v) <= w(x,y) => w(T') = w(T) - w(x,y) + w(u,v) <= w(T)
* T is MST, so w(T') must be a MST
* A $\subseteq$ T' since  A $\subseteq$ T and (x,y) $\notin$ A, thus, A U {(u,v)} $\subseteq$ T'
* Since T' is a MSP, (u,v) is safe for A

This theorem gives us a better understanding of the GenericMST method. As the method proceeds, the set A is always acyclic; otherwise, a MST including A would contains a cycle, which is a contradiction. at any point in the execution, the graph $G_A$=(V,A) is a forest, and each of the connected components of $G_A$ is a tree. Moreover, any safe edge (u,v) for A connects distinct components of $G_A$ since A $\cup$ {(u,v)} must be acyclic.

The while loop executes |V|-1 times because it finds one of the |V|-1 edges of a MST in each iteration. Initially, when A is empty, there are |V| trees in $G_A$, and each iteration reduces that number by 1. When the forest contains only a single tree, the method terminates.

## Corollary
Consider the following corollary:

* Let G=(V,E) be a CUG with a weight function w defined on E. 
* Let A be a subset of E that is included in some MST for G, and let C = ($V_C$, $E_C$) be a connected component in the forest $G_A$=(V,A). 
* if (u,v) is a light edge connecting C to some other component in $G_A$, then (u,v) is safe for A.

Note that since the cut respects A, and (u,v) is a light edge for this cut, (u,v) must be safe for A.

## Kruskal and Prim
* In Kruskal's algorithm, the set A is a forest whose vertices are all those of the given graph. 
* The safe edge added to A is always a least-weight edge in the graph that connects two distinct components.
* In Prim's algorithm, the set A forms a single tree. 
* The safe edge added to A is always a least-weight edge connecting the tree to a vertex not in the tree.

### Kruskal
* [Kruskal](https://github.com/rFronteddu/general_wiki/wiki/Kruskal) finds a safe edge to add to the growing forest by finding, of all the edges that connect any two trees in the forest, an edge (u,v) of least weight.

Let $C_1$ and $C_2$ denote the two trees that are connected by (u,v). 
* Since (u,v) must be a light edge connecting $C_1$ to some other tree, from the previous corollary we have that this edge is a safe for $C_1$.

```
MST-KRUSKAL(G,w)
    A = {}
    for each v in G.V
        MAKE-SET(V)
    sort G.E in nondecreasing order by weight w
    
    for each (u,v) in G.E, taken in nondecreasing order by weight
        // check whether u,v belong to the same tree i.e. whether we would add a cycle
        if FIND_SET(u) != FIND_SET(v) // FIND_SET returns a representative element from the set that contains u
            add (u,v) to A
            // UNION separates vertices into clusters to determine whether two vertices belong 
            // to the same cluster and hence if adding an edge will produce a cycle
            UNION(u,v) 
    return A
```

* The first 3 lines initialize the set A to the empty set and create |V| trees, one containing each vertex.
* The for loop examines edges in order of weight, from lowest to highest. 
* The loop checks for each edge whether its endpoints belong to the same tree. 
  * If they do, the edge is discarded. 
  * Otherwise, the edge is added to A and the vertices of the two trees are merged.
* Running time depends on the disjoint-set data structure implementation. 
  * Assume to use disjoint-set-forest with union-by-rank and path-compression since it is the asymptotically fastest implementation known.
    * Initializing the set is O(1), 
    * sort is O(E lg E). 
    * The for performs O(E) FIND-SET and UNION, along with |V| MAKE-SET, these take a total of O((V+E) + $\alpha$ * (V)). 
    * Since we assumed that G is connected, we have |E|>=|V|-1 and so the disjoint-set operation takes O(E $\alpha$ (V)). 
    * Moreover, since  $\alpha$ |V| == O (lg V) = O(lg E) the total running time is O (E lg E). 
    * Observing that |E| < $|V|^2$, we have lg |E| = O (lg V) 
    * => we can rewrite the running time as O (E lg V)

### Prim's
![Prim Algorithm Demo](https://upload.wikimedia.org/wikipedia/commons/9/9b/PrimAlgDemo.gif)

* Prim's operates much like Dijkstra's algorithm for finding shortest paths in a graph.
* Prim's algorithms has the property that the edges in A always form a single tree.
* The tree starts from an arbitrary root vertex r and grows until the tree spans all the vertices in V.
* Each step adds to A a light edge that connects A to an isolated vertex (one on which no edge of A is incident).
* By the MST corollary this rule only adds edges safe for A
* In order to implement Prim's efficiently we need a fast way to select an edge to add to the tree formed by the edges in A.
* All vertices that are not in the tree reside in a min-priority queue Q based on a key attribute w,
  * w is the minimum weight of any edge connecting v to a vertex in the tree (inf if there is no such edge).
* The algorithm implicitly maintains the set A from GenericMST as A = {(v, v.p) : v in V - {r} - Q}
* Once Q is empty, A becomes the MST: A = {(v, v.p) : v in V - {r}}

```
MST-Prim(G, w, r) {
    for u in G.V
        u.w = max
        u.p = nil
    r.w = 0
    Q = G.V
    while Q not empty
        u = ExtractMin(Q)
        for v in G.Adj[u]
            if v in Q and w(u,v) < v.w
                v.p = u
                v.w = w(u,v)
}
```

* [Prim's java implementation](https://github.com/rFronteddu/general_wiki/wiki/Prim's-Java-Code)

* first we set the key to each v to max, except the root r, whose key is set to 0 so that it will be the first vertex processed. 
* We also set the parent of each vertex to nil, and initialize the min priority queue Q to contain all the vertices.
* In the loop we maintain 3 invariants:
  * A = {(v, v.p} : v in V - {r} - Q}
  * The vertices already in A are those in V - Q
  * For v in Q, if v.p != nil, then v.w < inf and v.w is the weight of a light edge (v,v.p) connecting v to some vertex already placed in the MST A.
* Whenever we extract from Q, we get a vertex u in Q incident on a light edge that crosses the cut (V-Q, Q), which we add to the set V - Q of vertices in the tree, this adding (u, u.p) to A.
* Running times depends on the implementation of the priority queue, if implemented as binary min heap, we can do the first 5 steps in O(V) (using build min heap), the body of the while executes |V| times and since extract-min takes O (lg V) the total RT for all calls to extract-min is O(v lg v)
* The nested for executes O (E times) since the sum of the length of all adjacency lists is 2|E|. Within this loop, we can implement the test for membership in Q in constant time by keeping a bit for each vertex from Q. 
* The last line includes a decrease key taking O(lg V)
* The total RT is thus O(V lg V + E lg v) = O (E lg V), note that it is asymptotically the same of Kruskal 
* RT can be improved through fibonacci heaps.
