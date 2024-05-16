You are given floors and eggs and are asked to find the minimum number of attempts to find from which floor the egg will break.

// i is the number of eggs
// j is the number of floors
|  - | 1  | 2  | 3  | 4  | 5  | 6  |
| -- | -- | -- | -- | -- | -- | -- |
| 1  | 1  | 2  | 3  | 4  | 5  | 6  |
| 2  | 1  | 2  | 2  | 3  | 3  | 3  |

```
egg(eggs, floors)
    for j = 1 tp floors
        // with 1 egg it takes as many attempts as floors in the worst case
        d[0,j] = j

    for i = 1 to eggs
        d[i,j] = max
        for j = 1 to floors
            if i > j
                // if the number of eggs is bigger than the number of floors, we can use previously computed solution
                d[i,j] = d[i-1, j]
            else 
                // we need to find the spot that optimizes the number of trials
                for k = i to j
                    // 1 comes from the fact that we test the current floor k, we add it later instead of here to reduce the number of computations
                    // if the egg breaks, we have to check if the egg breaks earlier and we are left with 1 less egg and k-1 floors -> d[i-1, k-1]
                    // if the egg doesn't break, we are left with the same number of egg and j-k floors
                    q = max(d[i-1, k-1],  d[i, j-k])
                    if q < d[i,j]
                        d[i,j] = q

                // we add 1 to take into account the attempt in k
                d[i,j] = 1 + d[i,j]

     print("the worst case is: " d[eggs, floors])                              
``` 