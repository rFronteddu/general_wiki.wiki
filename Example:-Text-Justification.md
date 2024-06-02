Given a sequence of words, and a limit on the number of characters that can be put in one line (line width). Put line breaks in the given sequence such that the lines are printed neatly.

Example:
Tushar Roy likes to code

0. Tushar - 6
1. Roy - 3
2. likes - 5
3. to - 2
4. code - 4

* First we compute the matrix of cost of spaces where 
  * the cost is $(w-len(x[i..j]))^2$
  * x[i..j] is the sentence from word i to word j, note that space between words are not counted
    * 0..0: 10 - 6 = 4x4
    * 0..1: 10 - 10 = 0
    * 0..2: inf because word doesn't fit

|     |  0  |  1  |  2  |  3  |  4  |
| --- | --- | --- | --- | --- | --- |
|  0  |  16 | 0   | max | max | max |
|  1  |     |  49 |  1  | max | max |
|  2  |     |     |  25 |  4  | max |
|  3  |     |     |     | 64  |  9  |
|  4  |     |     |     |     |  36 |

We now compute 2 arrays as long as the number of sentences
* r: for the best cost from i to end
* s: for the split [i, j) if needed

|     |  0  |  1  |  2  |  3  |  4  |
| --- | --- | --- | --- | --- | --- |
|  0  |  16 |  0  |     | max | max |