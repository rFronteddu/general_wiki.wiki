In the general linear-programming problem, we are given an m x n matrix A, and m-vector b, and an n-vector c. We wish to find a vector x of n elements that maximizes the objective function 

$$
\sum_{i=1}^{n} c_ix_i
$$

subject to the m constraints given by Ax $\leq$ b.

If we know that we can cast a given problem as a polynomial-sized linear-programming problem, then we immediately have a polynomial-time algorithm to solve the problem. Second, faster algorithms exist for many special case of linear programming. Sometimes, we don't really care about the objective function; we just wish to find any feasible solution, that is, any vector x that satisfies Ax $\leq$ b, or to determine that no feasible solution exists.

## Systems of difference constraints
In a system of difference constraints, each row of the linear-programming matrix A contains one 1 and one -1, and all other entries of A are 0. Thus, the constraints given by Ax $\leq$ b are a set of m difference constraints involving n unknowns, in which each constraint is a simple linear inequality of the form 

$$x_j-x_i\leqb_k$$ 

Where 1 $\leq$ i, j $\leq$ n, i $\neq$ j, and 1 $leq$ k $leq$ m.

To clarify, imagine to have a matrix of 1 and -1 multiplied by a column of variables $x_1$,... $x_5$ that has to be $\leq$ of another column. 

```
A = [
1 -1 0 0  0 
1  0 0 0 -1
...
0  0 0 -1 1
]
```

```
x= [
x1
x2
x3
x4
x5
]
```

```
b = [
0 
-1
...
-3
]
```

Would Result in a system o 5 equations:
```
x1 - x2 <= 0
x1 - x5 <= -1
...
x5- x4 <= -3
```
Let x = $(x_1, x_2,...,x_n)$ be a solution to a system $Ax\leq b$ of difference constraints, and  let d be any constant. Then $x+d=(x_1+d,x_2+d,...,x_n+d$ is a solution to $Ax\leq b$ 
