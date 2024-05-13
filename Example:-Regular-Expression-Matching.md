You are given a pattern consisting of characters and two special characters:
* "*" matches 0 or more occurrence of the char before *
* "." matches a single char before .

Example:
Input X
| 1   | 2   | 3   | 4   | 5   | 6   |
| --- | --- | --- | --- | --- | --- |
|  x  | a   | a   | b   | y   | c   |

Pattern P
| 1   | 2   | 3   | 4   | 5   | 6   |
| --- | --- | --- | --- | --- | --- |
|  x  | a   | *   | b   | .   | c   |

Solution Table:
| --- |     |  0  | 1   | 2   | 3   | 4   | 5   |  6  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|     |     |     |  x  |  a  | *   | b   | .   |  c  |
|  0  |     |  T  |     |     |     |     |     |     |
|  1  |  x  |     |     |     |     |     |     |     |
|  2  |  a  |     |     |     |     |     |     |     |
|  3  |  a  |     |     |     |     |     |     |     |
|  4  |  b  |     |     |     |     |     |     |     |
|  5  |  y  |     |     |     |     |     |     |     |
|  6  |  c  |     |     |     |     |     |     |     |

* d[0,0] is true because an empty input matches an empty pattern
