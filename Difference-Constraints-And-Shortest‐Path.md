In the general linear-programming problem, we are given an m x n matrix A, and m-vector b, and an n-vector c. We wish to find a vector x of n elements that maximizes the objective function 

$$
\sum_{i=1}^{n} c_ix_i
$$

subject to the m constraints given by Ax $\leq$ b.

If we know that we can cast a given problem as a polynomial-sized linear-programming problem, then we immediately have a polynomial-time algorithm to solve the problem. Second, faster algorithms exist for many special case of linear programming. Sometimes, we don't really care about the objective function; we just wish to find any feasible solution, that is, any vector x that satisfies Ax $\leq$ b, or to determine that no feasible solution exists.

## Systems of difference constraints
In a system of difference constraints, each row of the linear-programming mastrix A contains one 1 and one -1, and all other entries of A are 0. Thus, the constraints given by Ax $\leq$ b are a set of m difference constraints involving n unknowns, in which each constraint is a simple linear inequality of the form 

$$x_j-x_i\leqb_k$$ 

Where 1 $\leq$ i, j $\leq$ n, i $\neq$ j, and 1 $leq$ k $leq$ m.

To clarify, imagine to have a matrix of 1 and -1 multiplied by a column of variables $x_1$,... $x_5$ that has to be $\leq$ of another column. 
$$
\[
  M=
  \left[ {\begin{array}{ccccc}
   1 & 2 & 3 & 4 & 5\\
   3 & 4 & 5 & 6 & 7\\
  \end{array} } \right]
\]
$$