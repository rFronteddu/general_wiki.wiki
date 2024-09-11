[DFS](https://github.com/rFronteddu/general_wiki/wiki/Graphs:-Depth%E2%80%90First-Search) can be used to perform a **topological sort** on a Directed Acyclic Graph (DAG). A topological sort of a DAG G=(V,E) is a linear ordering of its vertices such that for every directed edge (u,v), vertex u appears before v in the ordering. This sort is only possible if the graph has no cycles.

We can use DFS to perform a topological sort of a directed acyclic graph (or DAG). A topological sort of a dag G = (V,E) is a linear ordering of all its vertices such that if G contains an edge (u,v), then u appears before v in the ordering (if the graph contains a cycle no ordering is possible).

```
topologicalSort(G)
    DFS(G) to compute finishing times v.f for each vertex v
    as each vertex is finished, insert it onto the front of a linked list
    return the linked list of vertices
```