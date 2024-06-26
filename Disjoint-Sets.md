Some applications involve grouping n distinct elements into a collection of disjoint sets. These application often need tro perform two operations in particular: finding the unique set that contains a given element and uniting two sets.

## Disjoint-set operations
A disjoint-set data structure maintains a collection &={ $S_1$, $S_2$, ..., $S_k$ } of disjoint dynamic sets. We identify each set by a representative, which is some member of the set. 

Letting x denote an object of the set, we wish to support the following operations:
* MAKE_SET(x) creates a new set whose only member (and thus representative) is x. Since the sets are disjoint, we require that x not already in some other set.
* UNION(x, y) unites the dynamic sets that contain x and y, into a new set that is the union of these two. We assume that the two sets are disjoint prior to the operation. In practice, we often absorb the elements of one of the sets into the other set.
* FIND_SET(x) returns a pointer to the representative of the (unique) set containing x.

Since the sets are disjoint, each UNION operations educes the number of sets by one. We indicate with n the number of MAKE-SET, and with m the total number of MAKE-SET, UNION, and FIND-SET operations.

Note that the number of UNION operations is thus at most n-1 and that n $\le$ than m. Finally we assume that the n MAKE-SET are the first operations performed.

### Connected Components
```
// build the graph of CCs
connectedComponents(G)
    for each vertex v in G.V
        makeSet(v)
    for each edge (u,v) in G.E
        if findSet(u) != findSet(v)
            union(u,v)

// return true if two vertices are in the same CC
sameComponent(u,v)
    return findSet(u) == findSet(v)
```

## Linked List representation of disjoint sets

```
class Node
{
    int data;
    Node next;
    Node representative;

    public Node(int data) {
        this.data = data;
        this.next = null;
        this.representative = this;
    }
}

class DisjointedSet 
{
    private Map<Integer, Node> map = new HashMap<>();

    public void makeSet(int data) {
        map.put(data, new Node(data))
    }

    public int findSet(int data) {
        return findSet(map.get(data)).data;
    }

    private Node findSet(Node node) {
        if(node.representative == node) {
            return node;
        }
        node.representative = findSet(node.representative); // path compression
        return node.representative;
    }

    public void union(int data1, int data2) {
        Node n1 = map.get(data1);
        Node n2 = map.get(data2);

        Node rep1 = findSet(node1);
        Node rep2 = findSet(node2);

        if(rep1 == rep2) {
            return; // already in same set
        }

        // merge the two lists by attaching one to the other
        Node tmp = rep1;
        while (tmp.next != null) {
            tmp = tmp.next;
        }
        tmp.next = rep2;

        // update representatives for all the nodes in the merged list
        tmp = rep2;
        while (tmp != null) {
            tmp.representative = rep1;
            tmp = tmp.next;
        }
    }
}
```