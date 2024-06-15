You are given a string and are tasked to find the minimum number of splits such that each substring is a palindrome.

x= a, b, c, b, m

* If there is only one element, no splits are required

| --- |  0  |  1  |  2  |  3  |  4  |
| --- | --- | --- | --- | --- | --- | 
|  0  |  0  |     |     |     |     |
|  1  |     |  0  |     |     |     |
|  2  |     |     |  0  |     |     |
|  3  |     |     |     |  0  |     |
|  4  |     |     |     |     |  0  |