You are given a pattern consisting of characters and two special characters:
* "*" matches 0 or more occurrence of the char before *
* "." matches a single char before .

Example:
    1  2  3  4  5  6
X = x, a, a, b, y, c
    1  2  3  4  5  6
P = x, a, *, b, ., c

|  0  | 1   | 2   | 3   | 4   | 5   | 6   |
| --- | --- | --- | --- | --- | --- | --- |
|  0  |     |     |     |     |     |     |
