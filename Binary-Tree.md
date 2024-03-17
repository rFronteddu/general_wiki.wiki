# Definition
A tree is a data structure used to simulate a hierarchical tree structure. Each node of a tree will have a root value and a list of references to other nodes which are called children. From a graph view, a tree can also be defined as a directed acyclic graph that has n nodes and n-1 edges.

A binary tree is a tree in which each node has at most two children, which are referred to as the left and the right child.

## Traversal 
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/7/7a/Threaded_tree.svg/660px-Threaded_tree.svg.png" alt="drawing" width="200"/>

* **Pre-order**: root, left subtree, then right subtree: F, B, A, D, C, E, G, I, H
* **In-order**: left, root, right: A, B, C, D, E, F, G, H, I
* **Post-order**: left, right, root: A, C, E, D, B, H, I, G, F

# Breadth-First Search - level order traversal: 
F, B, G, A, D, I, C, E, H
Root, first level, second level...

Typically implemented using a queue. The idea is that at each cycle, you process the children in the queue and add the grand children to the queue. You only process as many children as the ones that were in the queue by keeping track of the queue size.

```
add root to q
while (!q.empty) {
    size = q.size;
    currLevel = list; 
    for (int i = 0; i < size; i++) {
    // The first time size is 1 (only root), then 2 (root l and r, and so on)
        el = q.poll;
        currLevel.add(el)
        add left to q;
        add right to q;
    }
}
```

# T