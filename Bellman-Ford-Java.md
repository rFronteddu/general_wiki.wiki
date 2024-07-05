```
import java.util.Arrays;
import lombock.AllArgsConstructor 

public class BellmanFord 
{
    @AllArgsConstructor
    class Edge {
        int source;
        int destination;
        int weight;
    }

    int vertices, edges;
    Edge[] edgeList;

    BellmanFord(int vertices, int edges) {
        this.vertices = vertices;
        this.edges = edges;
        edgeList = new Edge[edges];
    }

    void addEdge(int edgeIndex, int source, int destination, int weight) {
        edgeList[edgeIndex] = new Edge(source, destination, weight);
    }

    boolean bellmanFord(int source) {
        // init
        int[] distance = new int[vertices];
        Arrays.fill(distance, Integer.MAX_VALUE);
        distance[source] = 0;

        // relax edges |V|-1 times
        for (int i = 1; i < vertices; i++) {
            for (int j = 0; j < edges; j++) {
                int u = edgeList[j].source;
                int v = edgeList[j].destination;
                int w = edgeList[j].weight;

                if (distance[u] != Integer.MAX_VALUE && distance[u] + w < distance[v]) {
                    distance[v] = distance[u] + w;
                }
            }
        }

        // check for negative-weight cycles
        for (int j = 0; j < edges; j++) {
            int u = edgeList[j].source;
            int v = edgeList[j].destination;
            int w = edgeList[j].weight;
            if (distance[u] != Integer.MAX_VALUE && distance[u] + w < distance[v]) {
                // graph contains negative weight cycle
                return false;
            }
        }
        printSolution(distance);
        return true;
    }
    printSolution(int[] distance) {
        System.out.println("Vertex Distance From Source")
        for(int i = 0; i < vertices; i++) {
            System.out.println(i + "\t\t" + distance[i]);
        }
    }
}
```