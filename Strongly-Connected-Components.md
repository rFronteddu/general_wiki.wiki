A classic application of DFS is to decompose a **directed graph** into its **strongly connected components**.
* A **connected component** of a graph A is a subgraph in which each pair of nodes is connected with each other via a path (does not require bidirectionality)
* A **strongly connected component** of a directed graph G = (V,E) is a maximal set of vertices C $\subseteq$ V such that for every pair of vertices u and v in C, we have both u->v and v->u; that is, vertices u and v are reachable form each other (requires bidirectionality). 

* This algorithm for finding SCC uses the transpose of G, defined to be $G^T=(V,E^T)$, where $E^T$={(u,v) : (v,u) $\in$ E}. 
* That is $E^T$ consists of the edges of G with their directions reversed.

```
stronglyConnectedComponents(G)
    DFS(G) to compute finishing times u.f for each vertex u
    compute G^T
    DFS(G^T), in the main loop consider the vertices in order of decreasing u.f
    output vertices of each tree in the DF forest formed in the previous step as a separate strongly connected component.
```

* Suppose that G has strongly connected components $C_1$, $C_2$,..., $C_k$ . 
* The vertex set $V^{scc}$ is { $v_1$ , $v_2$ ,..., $v_k$}, and it contains a vertex $v_i$ for each SCC $C_i$ of G.
* There is an edge ($v_i$, $v_j$) $\in$ $E^{scc}$ if G contains a directed edge (x,y) for some x $\in$ $C_i$ and some y $\in$ $C_j$.
* Looked at another way, by contracting all edges whose incident vertices are within the same SCC of G we get $G^{scc}$.
* $G^{scc}$ is called **condensation** of a directed graph G and it is a directed graph where:
  * each vertex represents a distinct SCC of G
  * There is a directed edge from vertex $C_i$ to vertex $C_j$ in $G^{scc}$ if and only if there is a directed edge in G from some vertex in the SCC represented by $C_i$ to some vertex in the SCC represented by $C_j$

![example g](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e1/Scc-1.svg/440px-Scc-1.svg.png)

The condensation of $G^{scc}$ of this graph would look like 4 nodes:
* abe -> cd and fg
* fg -> h
* cd -> fg and h

Note that the component graph is a dag!

Let C and $C^i$ be distinct strongly connected components in directed graph G = (V,E), let u,v $\in$ C, let u',v' $\in$ C', and suppose that G contains a path u->u'. Then G cannot also contain a path v'->v.

* If that wasn't true, C and C' would be the same SCC and the vertex would be condensed together.
* If U $\subseteq$ V, then we define d(U) = min{u.d} and f(U) = max(u.f) for  u $\in$ U.
* That is,  d(U) and f(U) are the earliest discovery time and the latest finishing times of any vertex in U.
* Let C and C' be distinct SCC in G. Suppose that there is an edge (u,v) $\in$ E, where u $\in$ C and  v $\in$ C'. Then f(C) > f(C').
* Let C and C' be distinct SCC in G. Suppose that there is an edge (u,v) $\in$ $E^T$, where u $\in$ C and  v $\in$ C'. Then f(C) < f(C').
* We get to this result by observing that since (u,v) $\in$ $E^T$, we have (v,u) $\in$ E. Because the SCC of G and $G^T$ are the same, the previous lemma implies f(C) < f(C').

* This final corollary explains why the algorithm works. 
* When we do the second DFS on $G^T$ we start with the SCC C whose finishing time f(C) is maximum. 
* The search starts from some vertex x $\in$ C, and it visits all vertices in C. 
* From the previous corollaries and lemmas, $G^T$ contains no edges from C to any other SCC, and so the search from x will not visit vertices in any other component. 
* It follows that the tree rooted at x contains exactly the vertices of C. 
* Completed this search, we select as root a vertex from another SCC C' whose finishing time f(C') is maximum over all SCC other than C. 
* From the previous corollaries, when the DFS of $G^T$ visits any SCC, any edges out of that component must be to components that the search already visited. 
* Each DF tree, therefore, will be exactly one SCC.