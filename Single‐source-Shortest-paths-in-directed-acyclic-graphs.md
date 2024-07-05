By relaxing the edges of a weighted dag according to a topological sort of its vertices, we can compute shortest paths from a single source in O(V+E). Note that no negative edge can exist so shortest paths are always defined in a dag.

```
dagShortestPaths(G, w, s)
    topologicalSort(G)
    InitializeSingleSource(G,s)
    for u in G.V taken in topological order
        for v in G.Adj[u]
            relax(u, v, w)
```