## Bitwise Operators:
```
* & (bitwise AND)
* | (bitwise OR)
* ^ (bitwise XOR 1 if different)
* << (left shift)
* >> (right shift)
* ~ (bitwise NOT)
```
## Interesting facts:
* If there is no carry involved, OR is the sum of two numbers, otherwise you need to add the bitwise and of the two numbers
  * a | b gives a preliminary sum ignoring carry bits
  * a & b identifies positions where carry is generated
  * sum with carry: if a & b is not zero, the final sum needs to account for these carries, either iteratively or using other bitwise methods.

```
// note the use of xor to get 1 when the bits are different and 0 otherwise instead of or
// that would leave 1
int add(int a, int b) {
    while (b != 0) {
        int carry = a & b;  // Identifies positions where carry is generated.
        a = a ^ b;  // Adds without considering carry.
        b = carry << 1;  // Moves carry to the next higher bit position to be added in the next iteration.
    }
    return a;
}
```
