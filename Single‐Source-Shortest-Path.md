**Problem Definition**
Given a weighted, directed graph G = (V, E) with a weight function w: E→R that maps edges to real numbers, the goal is to find the shortest path from a source vertex s to all other vertices. The weight of a path p = ${v_0, v_1,\ldots,v_k}$


Given a road map of the US on which the distance between each pair of adjacent intersections is marked, we want to determine the shortest route from Phoenix to Indianapolis.

In a shortest-paths problem (s-p), we are given a weighted, directed graph G=(V,E), with weight function w:E->R mapping edges to real-valued weights. The weight w(p) of path p = { $v_0$, $v_1$, ..., $v_k$} is the sum of the weights of its constituent edges:

$$
w(p) = \sum_{i=1}^{k} w(v_{i-1}, v_i)
$$


We define the s-p weight $\delta(u,v)$ from u to v by

$$
\delta(u,v) = min(w(p) : u\text{->}v\text{ in p if there is a path from u to v or infinite})
$$

In the previous example, we can model the road map as a graph: 
* vertices represent intersections, 
* edges road segments between intersections, 
* and edge weights represent road distances. 

The goal becomes to find a shortest path from a  given intersection In Phoenix to a given intersection in Indianapolis.

Edge weights can represent other metrics such as time, cost, penalties, loss, or any other quantity that accumulates linearly along a path and that we would want to minimize. 

Observe that the [BF-S](https://github.com/rFronteddu/general_wiki/wiki/Graphs:-Breadth%E2%80%90first-search) is a shortest-path algorithm that works on unweighted graphs, that is graphs in which each edge has unit weight.

## Variants
The single-source shortest-paths problem can solve many other problems including:
* **Single-destination shortest-paths problem:** Find the s-p to a given destination vertex t from each vertex v. By reversing the direction of each edge in the graph, we can reduce this problem to a single-source problem (**ssp**).
* **Single-pair shortest-path problem:** Find a s-p from u to v for given vertices u and v. If we solve the **ssp** with source vertex u, we solve this problem also. 
* **All-pairs shortest-paths problem:** Find a s-p from u to v for every pair of vertices u and v. Although we can solve this problem by running a single source algorithm once from each vertex, we usually can solve it faster.

## Optimal Substructure of a shortest path
s-p algorithms typically rely on the property that a s-p between two vertices contains other s-p within it. Note that this is also a condition for greedy and dynamic programming algorithms.

* **Lemma:** Sub-paths of s-p are s-p: Given a weighted directed graph G, with a weight function w, and a shortest path p = { $v_0$, $v_1$, ..., $v_k$}, any sub path between vertex i and j in p must be a shortest-path between i and j. Otherwise, there would be a path shorter than p which would contradict the hypothesis of this lemma.

## Negative-weight edges
If G=(V,E) contains no negative-weight cycles reachable from the source s, then for al v $\in$ V, the s-p-weight remains well defined, even if it has a negative value. If there is a negative cycle, no path from s to a vertex on the cycle can be a s-p since we can always find a path with lower weight by following the proposed s-p and going through the cycle.

## Cycles
* Without loss of generality, we can assume that when we are finding shortest paths, they have no cycles, i.e. they are simple paths since as long as a s-p has 0 weight cycles we can repeatedly remove these cycles form the path until we have a s-p that is cycle-free.
* Since any acyclic path in a graph G contains at most |V| distinct vertices, it also contains at most |V|-1 edges. Thus, we can restrict our attention to shortest paths of at most |V|-1 edges.

## Representing shortest paths
We represent s-p similarly to how we represent breadth-first trees. Given a graph, we maintain for each vertex v $\in$ V a predecessor v.p that is either another vertex or nil. 

Note that in the midst of executing a s-p algorithm, the p values might not indicate shortest paths. As in breadth-first search, we shall be interested in the predecessor subgraph $G_p = (V_p, E_p)$ induced by the p values. Note that $G_p$ is defined as the vertices in the s-p with non nil parents between s and v plus the source s (which being the first in the path has no parent).

To be precise, let G = (V,E) be a weighted, directed graph with weight function w:E->R, and assume that G contains no negative-weight cycles reachable from the source vertex s $\in$ V, so that shortest paths are well defined. A s-p tree rooted at s is a directed subgraph G'=(V',E'), where V' $\subseteq$ V and E' $\subseteq$ E, such that:
* V' is the set of vertices reachable from s in G
* G' forms a rooted tree with root s, and
* for each v $\in$ V', the unique simple path from s to v in G' is a s-p from s to v in G.

## Relaxation
For each vertex v $\in$ V, we maintain an attribute v.d. which is an upper bound on the weight of a s-p from source s to v. We call v.d a s-p estimate. We initialize estimate and predecessors using a O(V) procedure:

```
INIT_SINGLE_SOURCE(G,s)
    for v in G.V
        v.d = max
        v.p = nil
    s.d = 0
```

The process of **relaxing** an edge (u,v) consists of testing whether we can improve the s-p to v found so far by going through u and, if so, updating v.d and v.p.

```
RELAX(u, v, w)
    if v.d > u.d + w(u,v)
        v.d = u.d + w(u,v)
        v.p = u
```

Dijkstra and the s-p algorithm for directed acyclic graphs relax each edge exactly once. Bellman-Ford relaxes each edge |V|-1 times.

## Properties of shortest paths and relaxation
* **Triangle Inequality:** For each edge $\in$ E we have $\delta(s,u)\leq\delta(s,u)+w(u,v)$
* **Upper Bound Property:** $v.d\geq \delta(s,v)$ for each v $\in$ V and once v.d achieves $\delta(s,v)$ it never changes.
* **No path property**: If there is no path from s to v, then v.d = $\delta(s,v)$ = max
* **Convergence Property:** If the path from s to u plus the simple path from u to v is a s-p in G, and u.d = $\delta(s,u)$ at any time prior to relaxing edge (u,v) then v.d = $\delta(s,v)$ at all times afterwards.
* **Path Relaxation Property**: if p is a shortest pat from $v_0=s$ to $v_k$, after the relaxation $v_k.d=\delta(s,v_k)$ regardless of any other relaxation that happens during the algorithm.
* **Predecessor-subgraph property:** Once v.d=$\delta(s,v)$ for all v $\in$ V, the predecessor subgraph is a s-p tree rooted at s.
 
Dijkstra has a lower running time than Bellman Ford but requires non-negative edge weights. The following algorithms assume that the graph G is stored in the adjacency-list representation. Additionally, stored with each edge is its weight, so that as we traverse each adjacency list, we can determine the edge weights in O(1) time per edge.

* [Bellman Ford](https://github.com/rFronteddu/general_wiki/wiki/Bellman%E2%80%90Ford-Algorithm)
* [SSP In DAGS](https://github.com/rFronteddu/general_wiki/wiki/Single%E2%80%90source-Shortest-paths-in-directed-acyclic-graphs)
* [Dijkstra's Algorithm](https://github.com/rFronteddu/general_wiki/wiki/SSP:-Dijkstra's-Algorithm)
* [Difference-Constraints-And-Shortest-Path](https://github.com/rFronteddu/general_wiki/wiki/Difference-Constraints-And-Shortest%E2%80%90Path)