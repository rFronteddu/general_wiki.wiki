...Heap's algorithm generates all possible permutations of n objects. It was first proposed by B. R. Heap in 1963.[1] The algorithm minimizes movement: it generates each permutation from the previous one by interchanging a single pair of elements; the other n−2 elements are not disturbed.

Described recursively as a decrease and conquer method, Heap's algorithm operates at each step on the 
k
{\displaystyle k} initial elements of the collection. Initially 
k
=
n
{\displaystyle k=n} and thereafter 
k
<
n
{\displaystyle k<n}. Each step generates the 
k
!
{\displaystyle k!} permutations that end with the same 
n
−
k
{\displaystyle n-k} final elements. It does this by calling itself once with the 
k
th
{\displaystyle k{\text{th}}} element unaltered and then 
k
−
1
{\displaystyle k-1} times with the (
k
th
{\displaystyle k{\text{th}}}) element exchanged for each of the initial 
k
−
1
{\displaystyle k-1} elements. The recursive calls modify the initial 
k
−
1
{\displaystyle k-1} elements and a rule is needed at each iteration to select which will be exchanged with the last. Heap's method says that this choice can be made by the parity of the number of elements operated on at this step. If 
k
{\displaystyle k} is even, then the final element is iteratively exchanged with each element index. If 
k
{\displaystyle k} is odd, the final element is always exchanged with the first.


```
```