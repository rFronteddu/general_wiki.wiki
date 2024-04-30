* We are given a rod of length n and a price table $p_i$ for each i=1..n and we are tasked to find the maximum revenue $r_n$.
* We observe that an optima solution cuts the rod in k ($1 \leq k \leq n$) pieces decomposing the rod n = $i_1 + i_2 + ... + i_k$ in pieces of length $i_1, i_2, ..., i_k$ yielding total revenue $r_n$ = $p_{i_1}+p_{i_2}+...+p_{i_k}$.
* From this we can reframe finding the total revenue $r_n$ for $n \geq 1$ in terms of optimal smaller cuts.
* $r_n$ = max ( $p_n, r_1 + r_{n-1}, r_2 + r_{n-2},...,r_{n-1} + r_{1}$ )
    * The first term corresponds to making no cut obtaining a revenue $p_n$
    * The other terms correspond to the revenue obtained by making a first cut of length i, and then finding the optimal revenue of what is left (each is a smaller problem of size n-i for each i=1..n, we do not know i but we can search for it)
* The problems becomes finding $r_n$=max ($p_i, r_{n-i}$) for $1 \leq i \leq n$