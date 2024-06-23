We can use DFS to perform a topological sort of a directed acyclic graph (or DAG). A topological sort of a dag G = (V,E) is a linear ordering of all its vertices such that if G contains an edge (u,v), then u appears before v in the ordering (if the graph contains a cycle no ordering is possible).

```
topologicalSort(G)
    DFS(G) to compute finishing times v.f for each vertex v
    as each vertex is finished, insert it onto the front of a linked list
    return the linked list of vertices
```