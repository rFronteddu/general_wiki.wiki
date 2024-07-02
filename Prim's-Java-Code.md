```
import java.util.*;
import lombok.AllArgsConstructor;

@AllArgsConstructor
class Edge implements Comparable<Edge> {
    // vertex
    int v;
    // weight
    int w;
   
    @Override
    public int compareTo(Edge other) {
        return this.w - other.w;
    }
}

public class Prims 
{
    public primMST(int[][] g) {
        int n = g.length;
        boolean[] inMST = new boolean[n];
        // key
        Edge[] k = new Edge[n];
        // parent
        int[] parent = new int[n]

        PriorityQueue<Edge> pq = new PriorityQueue<>();

        for (int i = 0; i < n; i++) {
            key[i] = new Edge(i, Integer.MAX_VALUE);
            pq.add(key[i]);
            parent [i] = -1;
        }

        key[0].weight = 0;
        pq.add(new Edge(0,0));

        while(!pq.isEmpty()) {
            int u = pw.poll().v;
            inMST[u] = true;

            for(int v = 0; v<n; v++) {
                if(g[u][v] != 0 && !inMST[v] && graph[u][v] < k[v].w) {
                    pq.remove(key[v]);
                    key[v].w = graph[u][v];
                    pw.add(key[v]);
                    parent[v] = u;
                }
            }
        }
        printMST (parent, g));
    }

    public void printMST(int[] parent, int[][] g) {
        
    }
}
```