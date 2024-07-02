Write a function that takes the binary representation of a positive integer and returns the number of 
set bits it has (also known as the [Hamming weight](http://en.wikipedia.org/wiki/Hamming_weight)).

```
class Solution {
    public int hammingWeight(int n) {
        var i = Integer.toUnsignedLong(n); // ensure correct bit operations even if number is negative
        var count = 0;
    
        while (i > 0) {
            count += i & 1; // 1 if the least significant bit is 1, 0 otherwise
            i >>= 1; // shift right to process next bit
        }
        return count;
    }
}
```
