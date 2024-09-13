# Optimal BST
## Description
* We are given a sequence of ```n``` sorted keys $`k_i`$ in K = [$`k_1`$, $`k_2`$, ..., $`k_n`$] and associated probabilities [ $`p_1`$, $`p_2`$, ..., $`p_n`$ ] that a search is in K. Additionally, there are ```n+1``` dummy keys [ $`d_0`$, $`d_1`$, ..., $`d_n`$] and associated probabilities $`q_i`$ that searches are not in K. Specfically:
* $`d_0`$ represents searches smaller than $`k_1`$
* $`d_n`$ represents searches larger than $`k_n`$
* $`d_i`$ represents searches between $`k_i`$ and $`k_{i+1}`$

The sum of all probabilities must equal 1:
$$\sum_{i=1}^{n} p_i + \sum_{i=0}^{n} q_i = 1$$

**Objective**
The goal is to construct a BST that minimizes the [expected cost of searching](https://github.com/rFronteddu/general_wiki/wiki/Expected-Cost-Of-a-BST) for a key or dummy, where the cost is defined by the depth of the node in the tree.

$$E[cost]=\sum_{i=1}^{n} {(depth_{T}(k_i) + 1)*p_i} + \sum_{i=0}^{n} {(depth_{T}(d_i) + 1)*q_i} = \sum_{i=1}^{n} {depth_{T}(k_i)*p_i} + \sum_{i=0}^{n} {depth_{T}(d_i)*q_i} + \sum_{i=1}^{n} {p_i} + \sum_{i=0}^{n} {q_i}$$

From the previous formula, we have that the last part is 1 and we can rewrite the formula as:

$$E[cost]= \sum_{i=1}^{n} {(depth_{T}(k_i)*p_i)} + \sum_{i=0}^{n} {(depth_{T}(d_i)*q_i)} + 1$$

The problem is to find an optimal BST that minimizes the expected cost.

**Dynamic Programming Approach**
We use dynamic programming to solve the problem efficiently by breaking it down into smaller subproblems:
1. Consider any subtree T with keys in the range $`k_i, ..., k_j`$. The root of the subtree must be one of these keys, and we aim to select the root that minimizes the combined cost of the left and right subtrees.
2. Define e(i, j) as the expected cost of the optimal subtree for keys in the range $`k_i, ..., k_j`$, and w(i,j) as the total probability of searching within this range.

**Key Recurrence Relations**
* If i > j, the tree contains only a dummy key, and thus e(i,j) = $q_{i-1}$.
* Otherwise, the expected cost for subtree T$(k_i,...,k_j$ is computed by minimizing the cost over all possible root choices r:
$$e(i, j) = \min_{i \leq r \leq j} \left( e(i, r-1) + e(r+1, j) + w(i, j) \right)$$

* Consider any subtree T of a BST. T must contain keys in a contiguous range $`k_i, ..., k_j`$ for some $1 \leq i \leq j \leq n$ and similarly some dummies $`d_{i-1}, d_{i}, ..., d_{j}`$
* If T' is an optimal subtree of T, T' must be optimal too, otherwise we could find another subtree T'' with a smaller cost than T' and copy and paste it in T to obtain a better tree which would be a contradiction since T was optimal.
* From this structure, we must show that we can build an optimal solution from optimal solutions of subproblems. 
* Given T and its keys $`k_i, ..., k_j`$, there must be a key $`k_r`$ ($i \leq r \leq j$) that can be used as a root to create two sub tree. Left of $`k_r`$ will have keys $`k_i, ..., k_{r-1}`$ and dummies $`d_{i-1}, ..., d_{r-1}`$ and Right of $`k_r`$ will have keys $`k_{r+1}, ..., k_{j}`$ and dummies $`d_{r}, ..., d_{j}`$
* We also need to state the following conventions:
    * if r == i => the left tree is empty and filled only with the dummy key $`d_{i-1}`$
    * if r == j => the right tree is empty and filled only with the dummy key $`d_{j}`$
* Let e(i,j) be the expected cost of searching in T
    * if j = i-1, T only contains $`d_{i-1}`$, it follows that e(i, j) = $`q_{i-1}`$
    * When $i \leq j$ we must pick r such that it minimize the cost of the left and right subtrees. We do that by searching in the interval for the best r.
* Consider what happens when a tree becomes a subtree of a node, its depth increases by 1, which means that it increases by the sum of all the probabilities in the tree.
* let w(i,j) be that probability: $$w(i,j)=\sum_{l=i}^{j} p_l + \sum_{l=i-1}^{j} q_l$$ 
* We can rewrite that as:
$$w(i,j)=\sum_{l=i}^{j} p_l + \sum_{l=i-1}^{j} q_l = w(i, r-1) + p_r + q_r + w(r+1, j)$$ 
* Finally consider the expected cost for $i \leq j$:
$$e(i, j)=e(i, r-1) + w(i, r-1) + p_r + q_r + e(r+1, j) + w(r+1, j)=e(i, r-1) + w(i, j) + e(r+1, j)$$
* For the algorithm that follows, the table e goes from 1 to n because we need to store $d_n$ in e[n+1, n] and from 0 to n because we need to store $d_0$ in e[1, 0]

## Algorithm
```
// p[1..n]
// q[0..n]
OptimalBST(p, q, n)
    let e[1..n, 0..n], root[1..n,1..n], and w[1..n+1, 0..n] be tables
    for i=1 to n+1
        // note that i starts from 1
        w[i,i-1]=q[i-1]
        e[i,i-1]=q[i-1]
    for l=1 to n
        for i = n-l+1
            j=i+l-1
            w[i,j]=w[i, j-1] + q[j] + p[j]
            e[i,j]=max
            for k = i to j
                t = e[i, k-1] + w[i,j] + e[k+1, j]
                if t < e[i, j]
                    e[i,j] = t
                    root[i,j]=k
return e, root
```
To print the result, we must first rebuild the tree:
```
buildTree(root, keys, start, end)
    if start > end
        return null
    index = root[start, end]
    Node n = new Node(keys[index]);
    n.left = buildTree(root, keys, start, index - 1)
    n.right = buildTree(root, keys, index + 1, end)
    return n
```

We can then inorder print as follows:
```
printT(root)
    if(root == null) return
    printT(root.left)
    print(root.val)
    printT(root.right)
```