## Bitwise Operators:
```
* & (bitwise AND)
* | (bitwise OR)
* ^ (bitwise XOR 1 if different)
* << (left shift)
* >> (right shift)
* ~ (bitwise NOT)
```

## Interesting Problems
* [Find The Missing Number](https://github.com/rFronteddu/general_wiki/wiki/Example:-Missing-Number)
* [Swap numbers without using a tmp variable](https://github.com/rFronteddu/general_wiki/wiki/Example:-Swap-two-numbers-without-using-a-temporary-variable)
* [XOR Linked List](https://github.com/rFronteddu/general_wiki/wiki/Example:-XOR-Linked-List)
* [Two odd numbers](https://github.com/rFronteddu/general_wiki/wiki/Example:-Non-Repeating-Numbers-2)
* [Swap n bits from position p1 and p2](https://github.com/rFronteddu/general_wiki/wiki/Example:-Swap-bits)
* [How many bits to convert A to B](https://github.com/rFronteddu/general_wiki/wiki/Example:-Count-the-number-of-bits-to-convert-A-to-B)
* [Number that appears only once](https://github.com/rFronteddu/general_wiki/wiki/Example:-Find-the-element-that-appears-once)
* [Maximum bitwise less than K](https://github.com/rFronteddu/general_wiki/wiki/maximum-bitwise-AND-less-than-K)
## Important Tactics For Bits Manipulation
* Set union A | B
* Set intersection A & B
* Set subtraction A & ~B
* Set negation ALL_BITS ^ A or ~A
* Set bit A |= 1 << bit
* Clear bit A &= ~(1 << bit)
* Test bit (A & 1 << bit) != 0
* Extract last bit A&-A or A&~(A-1) or x^(x&(x-1))
* Remove last bit A&(A-1)
* Get all 1-bits ~0

* Bit manipulation is the act of algorithmically manipulating bits or other pieces of data shorter than a word. 
* Computer programming tasks that require bit manipulation include 
  * low-level device control, 
  * error detection and correction algorithms, 
  * data compression, 
  * encryption algorithms, 
  * and optimization. 

For most other tasks, modern programming languages allow the programmer to work directly with abstractions instead of bits that represent those abstractions. Source code that does bit manipulation makes use of the bitwise operations: AND, OR, XOR, NOT, and bit shifts.

Bit manipulation, in some cases, can obviate or reduce the need to loop over a data structure and can give many-fold speed ups, as bit manipulations are processed in parallel, but the code can become more difficult to write and maintain.

## Basics
At the heart of bit manipulation are the bit-wise operators & (and), | (or), ~ (not) and ^ (exclusive-or, xor) and shift operators a << b and a >> b.

There is no boolean operator counterpart to bitwise exclusive-or, but there is a simple explanation. The exclusive-or operation takes two inputs and returns a 1 if either one or the other of the inputs is a 1, but not if both are. That is, if both inputs are 1 or both inputs are 0, it returns 0. Bitwise exclusive-or, with the operator of a caret, ^, performs the exclusive-or operation on each pair of bits. Exclusive-or is commonly abbreviated XOR.

## tricks
* Set a bit in num at the n position? num = num | 1<<n
* Unset a bit in num at the n position? num = num & ~(1<<n)
* Toggling a bit in num at the n position? num ^= (1 << pos);
* Checking if a bit at position n is set/unset? int bit = num & (1 << pos);
* Inverting every bit of a number (1's complement): ~num
* 2's complement of a number: ~num + 1 also -num
* Stripping off the lowest set bit: X = X & (X-1)
* Getting the lowest set bit of a number: X &(-X)
* >>1 and <<1 are equivalent to divide and multiply by 2
* x&1 == 0 only if x is odd
* is power of 2? x && !(x & x-1)
* last set bit: log2(n & -n)+1
* Repeated elements xor each other to 0.
* **Opposite Sign**: The XOR of x and y will be positive if they have opposite sign and negative otherwise.