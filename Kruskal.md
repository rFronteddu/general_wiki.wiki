## Pseudocode
```
MST-KRUSKAL(G,w)
    A = {}
    for each v in G.V
        MAKE-SET(V)
    sort G.E in nondecreasing order by weight w
    
    for each (u,v) in G.E, taken in nondecreasing order by weight
        // check whether u,v belong to the same tree i.e. whether we would add a cycle
        if FIND_SET(u) != FIND_SET(v) // FIND_SET returns a representative element from the set that contains u
            add (u,v) to A
            // UNION separates vertices into clusters to determine whether two vertices belong 
            // to the same cluster and hence if adding an edge will produce a cycle
            UNION(u,v) 
    return A
```

## JAVA
```
// Java program for Kruskal's algorithm 

import java.util.ArrayList; 
import java.util.List; 
import lombok.AllArgsConstructor;

public class KruskalsMST { 
    @AllArgsConstructor
    static class Edge { 
        int src, dest, weight; 
    }

    @AllArgsConstructor
    static class Subset { 
	int parent, rank; 
    } 

    // Starting point of program execution 
    public static void main(String[] args) 
    { 
        int V = 4; 
	List<Edge> graphEdges = new ArrayList<Edge>( 
	List.of(new Edge(0, 1, 10), new Edge(0, 2, 6), new Edge(0, 3, 5), new Edge(1, 3, 15), new Edge(2, 3, 4))); 

	// Sort the edges in non-decreasing order 
	graphEdges.sort((e1, e2) -> { return e1.w - e2.w; })
	kruskals(V, graphEdges); 
    } 

    // Function to find the MST 
    private static void kruskals(int V, List<Edge> edges) 
    { 
        int j = 0; 
	int noOfEdges = 0; 
 
	Subset subsets[] = new Subset[V]; 
	Edge results[] = new Edge[V]; 

	// Create V subsets with single elements 
	for (int i = 0; i < V; i++) { 
	    subsets[i] = new Subset(i, 0); 
	} 

	// Number of edges to be taken is equal to V-1 
	while (noOfEdges < V - 1) { 
            // Pick the smallest edge. And increment the index for next iteration 
	    Edge nextEdge = edges.get(j); 
	    int x = findSet(subsets, nextEdge.src); 
	    int y = findSet(subsets, nextEdge.dest); 

	    // If including this edge doesn't cause cycle, include it in result and increment the index 
	    // of result for next edge 
	    if (x != y) { 
	        results[noOfEdges] = nextEdge; 
		union(subsets, x, y); 
		noOfEdges++; 
	    } 
	    j++; 
	} 

	// Print the contents of result[] to display the  built MST 
	System.out.println("Following are the edges of the constructed MST:"); 
	int minCost = 0; 
	for (int i = 0; i < noOfEdges; i++) { 
	    System.out.println(results[i].src + " -- "
	        + results[i].dest + " == "
		+ results[i].weight); 
	    minCost += results[i].weight; 
	} 
        System.out.println("Total cost of MST: " + minCost); 
    } 

    // Function to unite two disjoint sets 
    private static void union(Subset[] subsets, int x, int y) 
    { 
        int rootX = findSet(subsets, x); 
	int rootY = findSet(subsets, y); 

	if (subsets[rootY].rank < subsets[rootX].rank) { 
	    subsets[rootY].parent = rootX; 
	} 
	else if (subsets[rootX].rank < subsets[rootY].rank) { 
	    subsets[rootX].parent = rootY; 
	} 
	else { 
	    subsets[rootY].parent = rootX; 
	    subsets[rootX].rank++; 
	} 
    } 

    // Function to find parent of a set 
    private static int findSet(Subset[] subsets, int i) 
    { 
        if (subsets[i].parent == i) 
	    return subsets[i].parent; 

	subsets[i].parent = findRoot(subsets, subsets[i].parent); 
	return subsets[i].parent; 
    } 
} 
```