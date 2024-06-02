Given a sequence of words, and a limit on the number of characters that can be put in one line (line width). Put line breaks in the given sequence such that the lines are printed neatly.

Example:
Tushar Roy likes to code

0. Tushar - 6
1. Roy - 3
2. likes - 5
3. to - 2
4. code - 4

* First we compute the matrix of cost of spaces where the cost is $(w-len(x[i..j]))^2$
  * 0..0: 10-6 = 4x4

|     |  0  |  1  |  2  |  3  |  4  |
| --- | --- | --- | --- | --- | --- |
|  0  |  0  |  1  |  2  |  3  |  4  |
|  1  |     |  1  |  2  |  3  |  4  |
|  2  |     |     |  2  |  3  |  4  |
|  3  |     |     |     |  3  |  4  |
|  4  |     |     |     |  3  |  4  |