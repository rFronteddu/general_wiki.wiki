When: Shortest path, levels
Use cases:

Level order traversal

Shortest path in unweighted graph

Tree zigzag traversal


Breadth-First Search (BFS) is the go-to strategy when you need to explore a graph or tree layer by layer. Because it radiates outward from the starting point, it is the mathematically guaranteed way to find the shortest path in any unweighted graph.


## Easy: The BFS Skeleton
These problems focus on the basic template: using a Queue and a while loop to process levels.
* [Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/)
* [Binary Tree Level Order Traversal II](https://leetcode.com/problems/binary-tree-level-order-traversal-ii/)
* [Average of Levels in Binary Tree](https://leetcode.com/problems/average-of-levels-in-binary-tree/)
* [Minimum Depth of Binary Tree](https://leetcode.com/problems/minimum-depth-of-binary-tree/)
* [Cousins in Binary Tree](https://leetcode.com/problems/cousins-in-binary-tree/)

## Medium: Shortest Paths & Grid Traversal
These problems often involve 2D grids (matrices) where each cell is a node and adjacent cells are edges.
* [Binary Tree Zigzag Level Order Traversal](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/)
* [Populating Next Right Pointers in Each Node](https://leetcode.com/problems/populating-next-right-pointers-in-each-node/)
* [Rotting Oranges](https://leetcode.com/problems/rotting-oranges/)
* [Shortest Path in Binary Matrix](https://leetcode.com/problems/shortest-path-in-binary-matrix/)
* [01 Matrix](https://leetcode.com/problems/01-matrix/)
* [Clone Graph](https://leetcode.com/problems/clone-graph/)
* [Word Ladder](https://leetcode.com/problems/word-ladder/)

## Hard: Advanced State BFS
In these problems, "Visited" isn't just a coordinate; it's a combination of location and current status (like keys held or moves remaining).
* [Word Ladder II](https://leetcode.com/problems/word-ladder-ii/)
* [Bus Routes](https://leetcode.com/problems/bus-routes/)
* [Shortest Path to Get All Keys](https://leetcode.com/problems/shortest-path-to-get-all-keys/)