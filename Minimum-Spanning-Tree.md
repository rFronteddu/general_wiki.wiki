We can model the problem of optimally wiring together the pins of several electrical components using a connected, undirected graph G = (V,E), where V is the set of pins, E is the set of possible interconnections, and for each edge (u,v) $\in$ E, we have a weight w(u,v) specifying the cost (amount of wire needed) to connect u and v. We then wish to find an acyclic subset T $\subseteq$ E that connects all of the vertices and whose total weight w(T) is the sum of all the edges' weights in T 
$$
w(T) = \sum_{(u,v) \in T}^{e} w(u,v) = \frac{n(n+1)}{2}
$$