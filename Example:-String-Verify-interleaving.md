You are given 3 strings, s1, s2, s3, and have to verify if s3 is made by interleaving s1 and s2.


ex. 
* s1: a, a, b
* s2: a, x, y
* s3: a, a, x, a, b, y

| --- |  0  |  a  |  a  |  b  |
| --- | --- | --- | --- | --- |
|  0  |     |    |    |    |
|  a  |    |    |    |    |
|  x  |    |    |    |    |
|  y  |    |    |    |    |

* In the DP matrix we compare increasing groups of characters from s1 and s2, if the last character of one of the two is equal to the corresponding character in s3 we check if the interleaving construction condition holds for the other string by checking the previous cell
* if we have no strings s3 can be any string so 0,0 == T

| --- |  0  |  a  |  a  |  b  |
| --- | --- | --- | --- | --- |
|  0  |  T  |    |    |    |
|  a  |    |    |    |    |
|  x  |    |    |    |    |
|  y  |    |    |    |    |

* We populate 0,x and x,0, for 0,x if s1[x] == s3[x] d[0,x] == T if d[0,x-1] == T

| --- |  0  |  a  |  a  |  b  |
| --- | --- | --- | --- | --- |
|  0  |  T  |  T  |  T  |  F  |
|  a  |  T  |    |    |    |
|  x  |  F  |    |    |    |
|  y  |  F  |    |    |    |
