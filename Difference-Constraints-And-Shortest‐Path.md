In the general linear-programming problem, we are given an m x n matrix A, and m-vector b, and an n-vector c. We wish to find a vector x of n elements that maximizes the objective function 

$$
\sum_{i=1}^{n} c_ix_i
$$

subject to the m constraints given by Ax $\leq$ b.

If we know that we can cast a given problem as a polynomial-sized linear-programming problem, then we immediately have a polynomial-time algorithm to solve the problem. Second, faster algorithms exist for many special case of linear programming. Sometimes, we don't really care about the objective function; we just wish to find any feasible solution, that is, any vector x that satisfies Ax $\leq$ b, or to determine that no feasible solution exists.

## Systems of difference constraints