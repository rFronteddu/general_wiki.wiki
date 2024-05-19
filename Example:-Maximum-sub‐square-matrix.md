You are given a nxm 0/1 matrix and are tasking of finding the bigger nxn square matrix.

Let 
* A(i,j) be the original matrix
* D(i,j) a matrix where D(i,j) represents the size of the largest sub-square matrix ending at cell (i,j)

Recursion relation: 
* If A(i,j) == 0 => D(i,j) = 0
* If A(i,j) == 1 => D(i,j) = 1 + min(D(i-1,j), D(i-1,j-1), D(i,j-1))

Proof:
* If a square of size k ends at (i,j), then the top, left, and top-left sub-squares must at least be of size k-1.
* Conversely, if the minimum of top, left, top-left values is k-1 or larger, then a square of size k or larger can be formed at (i,j) 

The idea is as follows (very simple)
Let me denote the original matrix by A and the dynamic matrix we build by D.
D(i,j) =  the maximal area of a square s.t. (i,j) is in the right down corner of that square (notice there might be bigger square containing (i,j)) 

Now we need to understand how to build D recursively. 
The case  A(i,j) = 0 is obvious --> D(i,j) = 0
If A(i,j)=1 we claim D(i,j) = min(D(i-1,j) , D(i,j-1) , D(i-1,j-1)) + 1
Why it is true?
Imagine you have a square of size k where (i,j) is in the right down corner of it.
Then D(i-1.j) is at least of size k-1 (as a sub square) and the same is true for D(i,j-1) and D(i-1,j-1) --> therefore min(D(i-1,j) , D(i,j-1) , D(i-1,j-1)) is at least k-1.
Now for the "other direction"  if the minimum expression is of size more than k-1 (by negation let's say)
then by considering the overlapping 3 squares and the square A(i,j) we would have a square of size more than k.
That proves the recursive relation.


(t,k) = The index of the right down corner of the maximal square 
D(t,k) is the solution.