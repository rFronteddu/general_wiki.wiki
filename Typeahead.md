# Typeahead
## System Requirements
### Functional requirements: 
* As the user types in their query, our service should suggest top 10 terms starting with whatever the user has typed.

### Non functional requirements: 
* The suggestions should appear in real-time, in less than 200ms.

## Basic System Design and Algorithm
We have a lot of strings we need to store in such a way that users can search with any prefix. Our service will suggest the next terms that will match the given prefix.

We need to come up with a scheme that can efficiently store data for quick queries. We need to store an index in memory in a highly efficient data structure.

One appropriate approach is the Trie (pronounced try), a tree-like data structure used to store phrases where each node stores a character of the phrase in a sequential manner. Note that we can merge nodes that have only one branch to save storage space.

### For simplicity, assume case insensitive data

### How to find top suggestions? 
One solution is to store the count of searches that terminated at each node, e.g., if users have searched about CAPTAIN 100 times and CAPTION 500 times, restore this number with the last character of the phrase. So now if a user types CAP, we know the top most searched word under the prefix CAP is CAPTION. Given a prefix, we can traverse the sub-tree under it to find the top suggestions.

### Given a prefix, how much time it takes to traverse its sub-tree?
Given the amount of data we need to index, we should expect a huge tree. Even traversing a sub-tree would take really long, we need to split this tree.

### Can we store top suggestions with each node?
We can at the cost of a lot of extra storage. We could store the top 10 suggestions at each node that we can return to the user. We could store only references of the terminal nodes rather than the entire phrase and then traverse back using the parent reference. We would also need to store the frequency with each reference to keep track of top suggestions.

### How to build this trie
We can build it bottom up. Each parent node can recursively call all the child nodes to calculate their top suggestions and their counts. Parent nodes will combine top suggestions from all of their children to determine their top suggestions.

### How to update the trie:
