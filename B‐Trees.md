# B Tree
B-trees are used by many modern DBMSs to perform efficient data lookups via indexes. B-trees store pairs of data known as keys and values in a tree-like structure.

Every B-tree is made up of nodes and child pointers. The top-most node is the root, the bottom nodes are leaf nodes, and everything else internal nodes. 

A B-tree of order K is a tree structure with the following properties:
* Each node in the tree stores N key/value pairs, where N is greater than 1 and less than or equal to K.
* Each internal node has at least N/2 key/value pairs (an internal node is one that is not a leaf or the root).
* Each node has N+1 children.
* The root node has at least one value and two children, unless it is the sole node.
* All leaves are non the same level.

The other characteristic of a B-tree is ordering. Within each node the elements are kept in order. Any child to the left of a key must only contain other keys that are less than it. Children to the right must have keys that are greater than it.

This enforced ordering means you can search for a key very efficiently. Starting at the root node, doing:
1. Check if the node contains the key you are looking for
2. If not, find the location in the node where your key would get inserted into, if you were adding it.
3. Follow the child pointer at this spot down to the next level, and repeat the process.

When searching in this way, you only need to visit one node at each level of the tree to search for one key. Therefore, the less levels it has (or the shallower it is), the faster searching can be performed. 

B-trees are well suited to work well when you have a very large quantity of data that also needs to be persisted to long-term storage. This is because each node uses a fixed number of bytes that can be tailored to play nicely with disk blocks.

Reading and writing data on HDDs and SSDs is done in units called blocks. These are typically byte sequences of length 4096, 8192, or 16384 (4k, 8k, 16k). A single disk will have a capacity of many millions or billions of blocks. RAM on the other hand is typically addressable on a per-byte level.

This is why B-trees work so well when we need to organize and store persistent data on disk. Each node of a B-tree can be sized to match to the size of a disk block (or a multiple of this size).

The number of values each node of the tree can store is based on the number of bytes each is allocated and the number of bytes consumed by each key / value pair. 

Consider storing 3 integer per node and 4 pointers. If our disk block and B-tree node is 16K, and our keys, values and child pointers are all 8 bits, we could store 682 key/value with 683 child pointers per node. A 3 level tree could store over 300 million k/v pairs (682x682x682)

## B+Tree
B+ are similar to B-tree but:
* K/v pairs are stored only at the leaf nodes.
* Non-leaf nodes store only keys and the associated child pointers.

In MySQL
* non-leaf nodes store N child pointers instead of N+1
* all nodes also contain next and previous pointers, allowing each level of the tree to also act as a doubly-linked list.

B+ work better for DB because:
1. Since inner nodes do not have to store values, we can fit more keys per inner node. This can help keep the tree shallower.
2. All of the values can be stored at the same level, and traversed in-order via the bottom-level linked list.

## Primary key choices
If we create a secondary index like this:
```
CREATE TABLE user (
  user_id BIGINT UNSIGNED AUTO_INCREMENT NOT NULL,
  username VARCHAR(256) NOT NULL,
  email VARCHAR(256) NOT NULL,
  PRIMARY KEY (user_id)
);
CREATE INDEX email_index ON user(email);
```

And execute a query like:
```SELECT username FROM user WHERE email = 'x@planetscale.com';```

This will first perform a lookup for x@planetscale.com on the email_index B+tree. After it has found the associated user_id value it will use that to perform another lookup into the primary key B+tree, and fetch the username from there.

Overall, we'd like to always minimize the number of blocks / nodes that need to be visited to fulfill a query. The fewer nodes we have to visit, the faster our query can go. The primary key you choose for a table is pivotal in minimizing the number of nodes we need to visit.
### Insertion