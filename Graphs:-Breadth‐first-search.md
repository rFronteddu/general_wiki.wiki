Given a graph G = (V,E) and a distinguished source vertex s, BFS systematically explores the edges of G to 
* discover any vertex that is reachable from s
* computes the distance from s to each reachable vertex.\
* produces a BF tree with root s that contains all reachable vertices.  
  * For any vertex v reachable from s, the simple path in the BF tree from s to v corresponds to a shortest path from s to v in G, that is, a path containing the smallest number of edges. 
* Works on directed and undirected graphs

