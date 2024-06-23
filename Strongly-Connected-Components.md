A classic application of DFS is to decompose a directed graph into its strongly connected components.

* Recall that a strongly connected component of a directed graph G = (V,E) is a maximal set of vertices C $\subseteq$ V such that for every pair of vertices u and v in C, we have both u->v and v->u; that is, vertices u and v are reachable form each other. 

This algorithm for finding strongly connected components uses the transpose of G, defined to be $G^T=(V,E^T)$, where $E^T$={(u,v) : (v,u) $\in$ E 