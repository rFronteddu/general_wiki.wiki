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

    static boolean bellmanFord(Edge[] edges, int source, int vertices) {
        // init
        int[] distance = new int[vertices];
        Arrays.fill (distance, Integer.MAX_VALUE);
        distance[source] = 0;

        // relax edges |V|-1 times
        for (int i = 1; i < vertices; i++) {
            for (int j = 0; j < edges.length; j++) {
                int u = edges[j].source;
                int v = edges[j].destination;
                int w = edges[j].weight;

                if (distance[u] != Integer.MAX_VALUE && distance[u] + w < distance[v]) {
                    distance[v] = distance[u] + w;
                }
            }
        }

        // check for negative-weight cycles
        for (int j = 0; j < edges.length; j++) {
            int u = edges[j].source;
            int v = edges[j].destination;
            int w = edges[j].weight;
            if (distance[u] != Integer.MAX_VALUE && distance[u] + w < distance[v]) {
                // graph contains negative weight cycle
                return false;
            }
        }
        printSolution(distance);
        return true;
    }

    printSolution(int[] distance) {
        System.out.println ("Vertex Distance From Source")
        for(int i = 0; i < vertices; i++) {
            System.out.println(i + "\t\t" + distance[i]);
        }
    }
}
```