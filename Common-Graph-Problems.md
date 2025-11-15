## Count Connected Components in Network
Given n computers labeled 0 to n-1 and a list of bidirectional communication links, find the number of connected components

```
// DFS Approach

public static int countIsolatedCommunicationGroups(List<List<Integer>> links, int n) {
    // Build adjacency list
    List<List<Integer>> graph = new ArrayList<>();
    for (int i = 0; i < n; i++) graph.add(new ArrayList<>());

    for (List<Integer> link : links) {
        int a = link.get(0);
        int b = link.get(1);
        graph.get(a).add(b);
        graph.get(b).add(a);   // bidirectional
    }

    boolean[] visited = new boolean[n];
    int components = 0;

    for (int i = 0; i < n; i++) {
        if (!visited[i]) {
            components++;
            dfs(i, graph, visited);
        }
    }

    return components;
}

private static void dfs(int node, List<List<Integer>> graph, boolean[] visited) {
    visited[node] = true;
    for (int nei : graph.get(node)) {
        if (!visited[nei]) dfs(nei, graph, visited);
    }
}
```