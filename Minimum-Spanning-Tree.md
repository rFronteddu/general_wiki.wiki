We can model the problem of optimally wiring together the pins of several electrical components using a connected, undirected graph G = (V,E), where V is the set of pins, E is the set of possible interconnections, and for each edge (u,v) $\in$ E, we have a weight w(u,v) specifying the cost (amount of wire needed) to connect u and v. We then wish to find an acyclic subset T $\subseteq$ E that connects all of the vertices and whose total weight

$$
w(T) = \sum_{(u,v) \in T} w(u,v)
$$

is minimized. Since T is acyclic and connects all of the vertices, it must form a tree (called spanning tree since it spans the graph G). The problem of determining T is called the minimum-spanning-tree problem.

Two famous algorithm to solve this problem are Krushkal's algorithm and Prim's algorithm.

## Growing a minimum spanning tree
Assume a CUG (connected, undirected graph) G = (V,E) with a weight function w:E->R, and we wish to find a MST for G. A generic algorithm can use a greedy strategy to grow the MST one edge at a time. The generic method manages a set of edges A, maintaining the following loop invariant:

```
Prior to each iteration, A is a subset of some minimum spanning tree.
```

At each step, we determine an edge (u,v) that we can add to A without violating this invariant, in the sense that A $\cup$ {(u,v)} is also a subset of a minimum spanning tree. We call such an edge **a safe edge for A**.

```
GenericMST(G, w)
    A = {}
    while A does not form a spanning tree, 
        find an edge (u,v) safe for A
        A = A U {(u,v)}
    return A
```

## Recognizing safe edges
* A **cut** (S, V-S) of an undirected graph G = (V,E) is a partition of V. 
* We say that an edge (u,v) $\in$ E **crosses** the cut (S,V-S) if one of its endpoints is in S and the other is in V-S.
* We say that a cut **respects** a set A of edges if no edge in A crosses the cut. 
* An edge is a **light edge** crossing a cut if its weight is the minimum of any edge crossing the cut.
* w is a real-valued weight function

Let G = (V,E) be a CUG with a weight function w defined on E. Let A be a subset of E that is included in some MST for G, let (S,V-S) be any cut of G that respects A, and let (u,v) be a light edge crossing (S,V-S). 
* Then, edge (u,v) is safe for A.

This theorem gives us a better understanding of the GenericMST method. As the method proceeds, the set A is always acyclic; otherwise, a MST including A would contains a cycle, which is a contradiction. at any point in the execution, the graph $G_A$=(V,A) is a forest, and each of the connected components of $G_A$ is a tree. Moreover, any safe edge (u,v) for A connects distinct components of $G_A$ since A $\cup$ {(u,v)} must be acyclic.

The while loop executes |V|-1 times because it finds one of the |V|-1 edges of a MST in each iteration. Initially, when A is empty, there are |V| trees in $G_A$, and each iteration reduces that number by 1. When the forest contains only a single tree, the method terminates.

Consider the following corollary:

Let G=(V,E) be a CUG with a weight function w defined on E. Let A be a subset of E that is included in some MST for G, and let C = ($V_C$, $E_C$) be a connected component in the forest $G_A$=(V,A). 
* if (u,v) is a light edge connecting C to some other component in $G_A$, then (u,v) is safe for A.

Note that since the cut respects A, and (u,v) is a light edge for this cut, (u,v) must be safe for A.

## Kruskal and Prim
* In Kruskal's algorithm, the set A is a forest whose vertices are all those of the given graph. The safe edge added to A is always a least-weight edge in the graph that connects two distinct components.
* In Prim's algorithm, the set A forms a single tree. The safe edge added to A is always a least-weight edge connecting the tree to a vertex not in the tree.

### Kruskal
Finds a safe edge to add to the growing forest by finding, of all the edges that connect any two trees in the forest, an edge (u,v) of least weight.

Let $C_1$ and $C_2$ denote the two trees that are connected by (u,v). Since (u,v) must be a light edge connecting $C_1$ to some other tree, from the previous corollary we have that this edge is a safe for $C_1$.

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

```
// Java program for Kruskal's algorithm 

import java.util.ArrayList; 
import java.util.Comparator; 
import java.util.List; 

public class KruskalsMST { 
    // Defines edge structure 
    static class Edge { 
        int src, dest, weight; 
        
        public Edge(int src, int dest, int weight) 
        { 
            this.src = src; 
            this.dest = dest; 
            this.weight = weight; 
	} 
    }

    // Defines subset element structure 
    static class Subset { 
	int parent, rank; 

	public Subset(int parent, int rank) 
	{ 
            this.parent = parent; 
	    this.rank = rank; 
	} 
    } 

    // Starting point of program execution 
    public static void main(String[] args) 
    { 
        int V = 4; 
	List<Edge> graphEdges = new ArrayList<Edge>( 
	List.of(
            new Edge(0, 1, 10), 
            new Edge(0, 2, 6), 
            new Edge(0, 3, 5), 
            new Edge(1, 3, 15), 
	    new Edge(2, 3, 4))); 

	// Sort the edges in non-decreasing order 
	// (increasing with repetition allowed) 
	graphEdges.sort(new Comparator<Edge>() { 
	    @Override public int compare(Edge o1, Edge o2) 
	    { 
	        return o1.weight - o2.weight; 
	    } 
	}); 

	kruskals(V, graphEdges); 
} 

    // Function to find the MST 
    private static void kruskals(int V, List<Edge> edges) 
    { 
        int j = 0; 
	int noOfEdges = 0; 

	// Allocate memory for creating V subsets 
	Subset subsets[] = new Subset[V]; 

	// Allocate memory for results 
	Edge results[] = new Edge[V]; 

	// Create V subsets with single elements 
	for (int i = 0; i < V; i++) { 
	    subsets[i] = new Subset(i, 0); 
	} 

	// Number of edges to be taken is equal to V-1 
	while (noOfEdges < V - 1) { 
            // Pick the smallest edge. And increment 
	    // the index for next iteration 
	    Edge nextEdge = edges.get(j); 
	    int x = findRoot(subsets, nextEdge.src); 
	    int y = findRoot(subsets, nextEdge.dest); 

	    // If including this edge doesn't cause cycle, 
	    // include it in result and increment the index 
	    // of result for next edge 
	    if (x != y) { 
	        results[noOfEdges] = nextEdge; 
		union(subsets, x, y); 
		noOfEdges++; 
	    } 

	    j++; 
	} 

	// Print the contents of result[] to display the 
	// built MST 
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
        int rootX = findRoot(subsets, x); 
	int rootY = findRoot(subsets, y); 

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
    private static int findRoot(Subset[] subsets, int i) 
    { 
        if (subsets[i].parent == i) 
	    return subsets[i].parent; 

	subsets[i].parent = findRoot(subsets, subsets[i].parent); 
	return subsets[i].parent; 
    } 
} 
```