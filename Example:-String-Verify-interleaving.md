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

* We then populate row by row, for d[i,j], we check if s3[i+j] == s1[j] or s2[i]
  * if s3[i+j] == s1[j] => d[i,j] = d[i,j-1]
  * if s3[i+j] == s2[i] => d[i,j] = d[i-1,j]

* s1: a, a, b
* s2: a, x, y
* s3: a, a, x, a, b, y

| --- |  0  |  a  |  a  |  b  |
| --- | --- | --- | --- | --- |
|  0  |  T  |  T  |  T  |  F  |
|  a  |  T  |  T  |  F  |  F  |
|  x  |  F  |  T  |  T  |  T  |
|  y  |  F  |  F  |  F  |  T  |


```
isInterleaved(s1, s2, s3)
    n = s1.len
    m = s2.len
    // If the lengths don't add up, s3 can't be an interleaving of s1 and s2
    if n + m != s3.len
        return false

    let d[0..n, 0..m] be a 2d array
    d[0,0] = T

    // init first row and column
    for i = 1 to n
        if s1[i-1] == s3[i-1]
            d[i,0] = d[i-1,0]

    for j = 1 to m
        if s2[j-1] == s3[j-1]
            d[0,j] = d[0,j-1]

    for i = 1 to n
        for j = 1 to m
            if s1[i-1] == s3[i+j-1]
                d[i,j] = d[i-1,j]
            if s2[j-1] == s3[i+j-1]
                d[i,j] = d[i,j-1]           

   return d[n,m]
```