Johnson's algorithm finds shortest paths between all pairs in $O(V^2lgV + VE)$ time. Johnson's uses both Dijkstra and BF as subroutines. It uses the technique of reweighting, which works as follows. If all edge weights w in a graph G=(V,E) are nonnegative, we can find shortest path between all pairs of vertices by running Dijkstra once from each vertex; with the Fibonacci-heap min-priority queue, the running time of this all-pairs algorithm is $O(V^2lgV + VE)$. If G has negative-weight edges but no negative cycles, we simply compute a new set of nonnegative edge weights that allows us to use the same method. The new set of edge weights $w^*$ must satisfy two important properties:
* For all pairs of vertices u,v $\in$ V, a path p is a shortest path from u to v using weight function w if and only if p is also a shortest path from u to v using $w^*$
* For all edges (u,v), the new weight $w^*$(u,v) is nonnegative. 

We can process $w^*$ in O(VE) time.

## Lemma: Reweighting does not change shortest paths
Given a weighted, directed graph G and a weight function w : E -> R, let h : V -> R be any function mapping vertices to real numbers. For each edge (u,v) $\in$ E, define

$w^*$(u,v) = w(u,v) + h(u) - h(v)

Let p = { $v_0, v_1, ..., v_k$ ) be any path from $v_0$ to $v_k$ . Then p is a shortest path from $v_0$ to $v_k$ with weight function w if and only if it is a shortest path with weight function $w^*$. 

That is, w(p) = $\delta (v_0, v_k)$ if and only if $w^* (p)$ = $\delta^* (v_0, v_k)$. Furthermore, G has a negative-weight cycle using weight function w if and only if G has a negative-weight cycle using weight function $w^*$.