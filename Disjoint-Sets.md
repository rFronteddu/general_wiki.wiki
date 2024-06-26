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
* If we always append the smaller list to the bigger one, we can get a worst case running time of O(m + n lg n).
* Consider that each UNION unites two disjoint sets, and we perform at most n-1 UNIONs.
* and that each time we append a set we must update the representative for each element of the appended list
* Observe that since we always append the smaller to the bigger list, let's say x to y, the resulting set must have at least 2 elements,
* In the worst case, we have to append this set to another, the resulting set will then have at least 4 elements and so on.
* If we do this lg k times, the resulting set must have at least k members.
* Since the largest set has at most n elements, each member is updated at most lg n times over all the n UNION operations 
* Total running time is then O(n lg n)
* If we consider the previous algorithm, a set of m MAKJE-SET, UNION, and FIND-SET operations, n of which are MAKE-SET, takes O(m + n lg n)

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
        // path compression
        node.representative = findSet(node.representative); 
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

## Disjoing-set forests
In a faster implementation of disjoint sets, we represent sets by rooted trees, with each node containing one member and each tree representing one set. In a disjoint-set forest, each member points only to its parent. The root of each tree contains the representative and is its own parent.

By introducing "union by rank" and "path compression", we can achieve an asymptotically optimal disjoint-set data structure.

* The three disjoint-set operations are as follows:
  * MAKE-SET simply creates a tree with just one node.
  * FIND_SET follows a parent pointer until we find the root of the tree (the nodes visited on this simple path toward the root constitute the find path)
  * UNION causes the root of one tree to point to the root of the other.

## Heuristics to improve the running time
By using two heuristics, we can achieve running time that is almost linear in the total number of operations m.

**Union by rank** is similar to the weighted-union heuristic we used in the linked-list representation. We do this by keeping track of the rank of each node in the tree, which is an upper bound on the height of the node. We then make the root with smaller rank point to the root with larger rank during UNIOn.

**Path Compression** is used during FIND-SET to make each node on the find path point directly to the root (note that this does not change the rank).

## Pseudocode for disjoint-set forests
* x.rank is an upper bound on the height of x (number of edges in the longest simple path from a descendant leaf to x)

```
MAKE-SET(x)
    x.p = x
    x.rank = 0

UNION(x,y)
    LINK(FIND-SET(x), FIND-SET(y))

LINK(x, y)
    if x.rank > y.rank
        y.p = x
    else 
        x.p = y
        if x.rank == y.rank
            y.rank = y.rank + 1

FIND-SET(x)
    if x != x.p
        // path compression => all nodes point to the parent so we don't have to search for it
        x.p = FIND-SET(x.p)
    return x.p
```