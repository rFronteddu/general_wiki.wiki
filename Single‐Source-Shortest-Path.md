Given a road map of the US on which the distance between each pair of adjacent intersections is marked, how can on determine the shortest route from Phoenix to Indianapolis?

In a shortest-paths problem, we are given a weighted, directed graph G=(V,E), with weight function w:E->R mapping edges to real-valued weights. The weight w(p) of path p = { $v_0$, $v_1$, ..., $v_k$} is the sum of the weights of its constituent edges:

$$
w(p) = \sum_{i=1}^{k} w(v_{i-1}, v_i)
$$


We define the shortest-path weight $\delta(u,v)$ from u to v by

$$
\delta(u,v) = min(w(p) : u\text{->}v\text{ in p if there is a path from u to v or infinite otherwise})
$$