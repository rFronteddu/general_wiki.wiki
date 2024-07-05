Given a road map of the US on which the distance between each pair of adjacent intersections is marked, how can on determine the shortest route from Phoenix to Indianapolis?

In a shortest-paths problem, we are given a weighted, directed graph G=(V,E), with weight function w:E->R mapping edges to real-valued weights. The weight w(p) of path p = { $v_0$, $v_1$, ..., $v_k$} is the sum of the weights of its constituent edges:

$$
w(p) = \sum_{i=1}^{k} w(v_{i-1}, v_i)
$$


We define the shortest-path weight $\delta(u,v)$ from u to v by

$$
\delta(u,v) = min(w(p) : u\text{->}v\text{ in p if there is a path from u to v or infinite})
$$

In the previous example, we can model the road map as a graph: vertices represent intersections, edges road segments between intersections, and edge weights represent road distances. The goal becomes to find a shortest path from a  given intersection In Phoenix to a given intersection in Indianapolis.

Edge weights can represent other metrics such as time, cost, penalties, loss, or any other quantity that accumulates linearly along a path and that we would want to minimize. The BFS is a shortest-path algorithm that works on unweighted graphs, that is graphs in which each edge has unit weight.

## Variants
The single-source shortest-paths problem can solve many other problems including:
* **Single-destination shortest-paths problem:** Find shortest path to a given destination vertex t from each vertex v. By reversing the direction of each edge in the graph, we can reduce this problem to a single-source problem (**ssp**).
* **Single-pair shortest-path problem:** Find a shortest path from u to v for given vertices u and v. If we solve the **ssp** with source vertex u, we solve this problem also. 
* **All-pairs shortest-paths problem:** Find a shortest path from u to v for every pair of vertices u and v. Although we can solve this problem by running a single source algorithm once from each vertex, we usually can solve it faster.

## Optimal Substructure of a shortest path
Shortest-Path (**SP**) algorithms typically rely on the property that a shortest path between two vertices contains other shortest path within it. Note that this is also a condition for greedy and dynamic programming algorithms.

* Lemma: Sub-paths of shortest paths are shortest paths: Given a weighted directed graph G, with a weight function w, and a shortest path p = { $v_0$, $v_1$, ..., $v_k$}, any sub path between vertex i and j in p must be a shortest-path between i and j. Otherwise, there would be a path shorter than p which contradicts the hypothesis of this lemma.

## Negative-weight edges
If G=(V,E) contains no negative-weight cycles reachable fromt he source s, then for al v $\seq$