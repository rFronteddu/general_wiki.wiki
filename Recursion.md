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
![Divide And Conquer](https://github.com/rFronteddu/general_wiki/wiki/Divide-And-Conquer)


# Master Theorem
![Master Theorem](https://github.com/rFronteddu/general_wiki/wiki/Master-Theorem)

# Backtracking
![](https://github.com/rFronteddu/general_wiki/wiki/Back-Tracking)