Disjoint sets are used to group distinct elements into a collection of non-overlapping sets. Key operations include:
1. **Finding the Set:**: Determine the unique set containing a given element
2. **Uniting Sets**: Merge two sets into a single set.

## Disjoint-set operations
A disjoint-set data structure maintains a collection of disjoint sets, where each set has a representative, or "root". The primary operations are:
* **MAKE_SET(x)**: Creates a new set with x as its sole member and representative. x must not already be in another set.
* **UNION(x, y)**: Merges the sets containing x and y. Typically, the elements of one set are merged into the other.
* **FIND_SET(x)**: Returns the representative of the set containing x.

Each **UNION** operation reduces the number of sets by one.

## Complexity Analysis
  * let n be the number of MAKE-SET operations, 
  * let m the total number of MAKE-SET, UNION, and FIND-SET operations. Note $m \geq n$, and UNION operations are at most n-1.

### Connected Components Algorithm
To find the connected components in a graph G:
1. Initialize ```makeSet(v)``` for each vertex v.
2. Process edges: if ```findset(u) != findSet(v) then union(u, v)```

To check if two vertices u and v are in the same connected component, use ```sameComponent(u, v)```, which returns ```findSet(u) == findSet(v)```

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
* If we append the smaller list to the bigger one, we can get a worst case running time of O(m + n lg n).
  * Consider that each UNION unites two disjoint sets, and we perform at most n-1 UNIONs.
  * Consider that each time we append a set we must update the representative for each element of the appended list
  * Observe that since we always append the smaller to the bigger list, let's say x to y, the resulting set must have at least 2 elements. In the worst case, we have to append this set to another, the resulting set will then have at least 4 elements and so on.
  * If we do this lg k times, the resulting set must have at least k members.
  * Since the largest set has at most n elements, each member is updated at most lg n times over all the n UNION operations 
  * Total running time is then O(n lg n)
* If we consider the previous algorithm, a set of m MAKJE-SET, UNION, and FIND-SET operations, n of which are MAKE-SET, takes **O(m + n lg n)**

* [code](https://github.com/rFronteddu/general_wiki/wiki/Graph:-Linked-List-Representation-of-a-disjoint%E2%80%90set)

## Disjoing-set forests
* In a faster implementation of disjoint sets, we represent sets by rooted trees, with each node containing one member and each tree representing one set. * In a disjoint-set forest, each member points only to its parent. The root of each tree contains the representative and is its own parent.

By introducing **"union by rank"** and **"path compression"**, we can achieve an asymptotically optimal disjoint-set data structure.

* The three disjoint-set operations are as follows:
  * **MAKE-SET** simply creates a tree with just one node.
  * **FIND_SET** follows a parent pointer until we find the root of the tree 
    * The nodes visited on this simple path toward the root constitute the find path
  * **UNION** causes the root of one tree to point to the root of the other.

## Heuristics to improve the running time
By using two heuristics, we can achieve running time that is almost linear in the total number of operations m.

* **Union by rank** is similar to the weighted-union heuristic we used in the linked-list representation. We do this by keeping track of the rank of each node in the tree, which is an upper bound on the height of the node. We then make the root with smaller rank point to the root with larger rank during UNION (we increase by one the larger rank).
* **Path Compression** is used during FIND-SET to make each node on the find path point directly to the root (without changing the rank).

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