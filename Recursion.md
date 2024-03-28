# Description
Recursion is an approach to solve a problem using a function that calls itself as a subroutine.

To a void an infinite loop a recursive function must:
1. Simple base case  (or cases) - terminating case that does not use recursion
2. Set of rules (recurrence relation) that reduce all the other cases to the base one

Example: [Printing a string in reverse order](https://github.com/rFronteddu/ds_wiki/wiki/Example:-Print-a-String-in-Reverse-Order)

There are two important things to figure to implement a recursive function:
1. **Recurrence Relation**: The relation between the result of a problem and the result of its subproblems.
2. **Base Case**: The case where one can compute the result directly, also called the bottom case.

# Memoization
Recursion can be intuitive but it can also bring duplicated computation, memoization is a technique to avoid duplication in recursion.

Example: [Fibonacci](https://github.com/rFronteddu/ds_wiki/wiki/Example:-Fibonacci)

# Dynamic Programming
The optimization of recursion through memoization is often called dynamic programming.

# Divide and Conquer
* A divide-and-conquer algorithm works by recursively breaking the problem down into two or more subproblems of the same or related type, until these subproblems become simple enough to be solved directly [[1]](http://en.wikipedia.org/wiki/Divide-and-conquer_algorithm). 
* Then one combines the results of subproblems to form the final solution.
* D&A is naturally implemented in the form of recursion. 

There are in general three steps that one can follow in order to solve the problem in a divide-and-conquer manner.
1. **Divide** Divide the problem S into a set of subproblems: {S1, S2, ..., Sn} where n ≥ 2, i.e. there are usually more than one subproblem.
2. **Conquer** Solve each subproblem recursively. 
3. **Combine** Combine the results of each subproblem.

Some classic examples are Merge Sort and Quick Sort.

# Backtracking
# master theorem