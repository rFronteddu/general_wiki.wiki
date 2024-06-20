You are given a matrix of X and 0 and are tasked to find the biggest sub-square that has Xs on all sides.

| --- |  0  |  1  |  2  |  3  |  4  |
| --- | --- | --- | --- | --- | --- | 
|  0  |  0  |  0  |  0  |  0  |  X  |
|  1  |  X  |  0  |  X  |  X  |  X  |
|  2  |  X  |  0  |  X  |  0  |  X  |
|  3  |  X  |  X  |  X  |  X  |  X  |
|  4  |  0  |  0  |  X  |  X  |  X  |

The idea is to keep track in each cell the number of consecutive Xs top and left

| --- |  0  |  1  |  2  |  3  |  4  |
| --- | --- | --- | --- | --- | --- | 
|  0  |  0  |  0  |  0  |  0  | 1,1 |
|  1  | 1,1 |  0  | 1,1 | 1,2 | 2,3 |
|  2  | 2,1 |  0  | 2,1 |  0  | 3,1 |
|  3  | 3,1 | 1,2 | 3,3 | 1,4 | 4,5 |
|  4  |  0  |  0  | 4,1 | 2,2 | 5,3 |

From bottom left we examine cell to cell. For each cell (i,j)
* we pick the m = min(i,j)
* if m > maxA 
  * we move left of m-1 cell, 
  * if min ( $i_2$, $j_2$ ) >= m 
    * we move up of m-1 cells
    * if min ( $i_3$, $j_3$ ) >= m 
    * we store the current max area
    * maxA = max(maxA, currMaxA)
* we move to the next cell