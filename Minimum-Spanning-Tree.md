We can model the problem of optimally wiring together the pins of several electrical components using a connected, undirected graph G = (V,E), where V is the set of pins, E is the set of possible interconnections, and for each edge (u,v) $\in$ E, we have a weight w(u,v) specifying the cost (amount of wire needed) to connect u and v. We then wish to find an acyclic subset T $\subseteq$ E that connects all of the vertices and whose total weight

$$
w(T) = \sum_{(u,v) \in T} w(u,v)
$$

is minimized. Since T is acyclic and connects all of the vertices, it must form a tree (called spanning tree since it spans the graph G). The problem of determining T is called the minimum-spanning-tree problem.

Two famous algorithm to solve this problem are Krushkal's algorithm and Prim's algorithm.

## Growing a minimum spanning tree
Assume a connected, undirected graph G = (V,E) with a weight function w:E->R, and we wish to find a minimum spanning tree for G. The following algorithms using a greedy strategy that grows the minimum spanning tree one edge at a time. The generic method manages a set of edges A, maintaining the following loop invariant:

Prior to each iteration, A is a subset of some minimum spanning tree.

At each step, we determine an edge (u,v) that we can add to A without violating this invariant, in the sense that A $\union$ {(u,v)} is also a subset of a minimum spanning tree.