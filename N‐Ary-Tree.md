# Definition
An n-ary tree extends the concept of binary tree to n-ary tree.

A binary tree is a rooted tree in which each node has no more than 2 children. Let's extend this definition to N-ary tree. If a tree is a rooted tree in which each node has no more than N children, it is called N-ary tree.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/b/b8/Karytree.png/440px-Karytree.png)

Trie is one of the most frequently used N-ary trees.

Also, a binary tree is a special form of a N-ary tree. In the following sections, we will extend what we have learned about binary trees to N-ary trees.

# Traversal
Retrospect - Traverse a Binary Tree:
* **Preorder Traversal**: Visit the root node, then traverse the left subtree and finally traverse the right subtree.
* **Inorder Traversal**: Traverse the left subtree, then visit the root node and finally traverse the right subtree.
* **Postorder Traversal**: Traverse the left subtree, then traverse the right subtree and finally visit the root node.
* **Level-order Traversal**: Traverse the tree level by level.

Note that here is no standard definition for in-order traversal in n-ary trees. 

To generalize the above to n-ary trees, you simply replace the steps:
```
Traverse the left subtree.... Traverse the right subtree..
```
with
```
For each child:
      Traverse the subtree rooted at that child by recursively calling the traversal function
```

We assume that the for-loop will iterate through the children in the order they are found in the data-structure: typically, in left-to-right order, for a diagram such as below.

![](https://s3-us-west-1.amazonaws.com/s3-lc-upload/explore/cards/n-ary-tree/nary_tree_example.png)