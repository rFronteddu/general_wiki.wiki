You are given a 0/1 matrix. Find the maximums rectangle size.
* X:
| - | 0 | 1 | 2 | 3 | 4 | 5 |
| - | - | - | - | - | - | - | 
| 0 | 1 | 0 | 0 | 1 | 1 | 1 |
| 1 | 1 | 0 | 1 | 1 | 0 | 1 |
| 2 | 0 | 1 | 1 | 1 | 1 | 1 |
| 3 | 0 | 0 | 1 | 1 | 1 | 1 |

* Analyze row by row using a support vector
| 1 | 0 | 0 | 1 | 1 | 1 |
* if x[i,j] == 1 => s[j] = s[j] + 1 else s[j] == 0
* You can then use the 
