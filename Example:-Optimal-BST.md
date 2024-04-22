# Optimal BST
## Description
* We are given a sequence of n sorted keys $`k_i`$ in K = [$`k_1`$, $`k_2`$, ..., $`k_n`$] and associated probabilities $`p_1`$, $`p_2`$, ..., $`p_n`$ that a search is in K.
* We are also given n+1 dummy keys $`d_0`$, $`d_1`$, ..., $`d_n`$ and associated probabilities $`q_i`$ that searches are not in K. In particular, $`d_0`$ is for searches smaller than $`k_1`$, $`d_n`$ for searches larger than $`k_n`$, and $`d_i`$ for searches between $`k_i`$ and $`k_{i+1}`$
* Since a search is either in K or not, we have that 
$$\sum_{i=1}^{n} p_i + \sum_{i=0}^{n} q_i$$