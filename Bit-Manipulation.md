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

## ^ tricks
* **Even**: Evenly repeated elements xor each other to 0.
* **Opposite Sign**: The XOR of x and y will have the sign bit as 1 if they have opposite sign. In other words, XOR of x and y will be negative number if x and y have opposite signs. 



* Find the largest power of 2 (most significant bit in binary form), which is less than or equal to the given number N.
```
long largest_power(long N) {
    //changing all right side bits to 1.
    N = N | (N>>1);
    N = N | (N>>2);
    N = N | (N>>4);
    N = N | (N>>8);
    N = N | (N>>16);
    return (N+1)>>1;
}
```

* Reverse Bits
Reverse bits of a given 32 bits unsigned integer.

```
uint32_t reverseBits(uint32_t n) {
    unsigned int mask = 1<<31, res = 0;
    for(int i = 0; i < 32; ++i) {
        if(n & 1) res |= mask;
        mask >>= 1;
        n >>= 1;
    }
    return res;
}

uint32_t reverseBits(uint32_t n) {
	uint32_t mask = 1, ret = 0;
	for(int i = 0; i < 32; ++i){
		ret <<= 1;
		if(mask & n) ret |= 1;
		mask <<= 1;
	}
	return ret;
}
```

## & tricks
Just selecting certain bits

* Reversing the bits in integer
```
x = ((x & 0xaaaaaaaa) >> 1) | ((x & 0x55555555) << 1);
x = ((x & 0xcccccccc) >> 2) | ((x & 0x33333333) << 2);
x = ((x & 0xf0f0f0f0) >> 4) | ((x & 0x0f0f0f0f) << 4);
x = ((x & 0xff00ff00) >> 8) | ((x & 0x00ff00ff) << 8);
x = ((x & 0xffff0000) >> 16) | ((x & 0x0000ffff) << 16);
```

* Bitwise AND of Numbers Range
  * Given a range [m, n] where 0 <= m <= n <= 2147483647, return the bitwise AND of all numbers in this range, inclusive. 
  * For example, given the range [5, 7], you should return 4.

```
int rangeBitwiseAnd(int m, int n) {
    int a = 0;
    while(m != n) {
        m >>= 1;
        n >>= 1;
        a++;
    }
    return m<<a; 
}
```

* Majority Element
Given an array of size n, find the majority element. The majority element is the element that appears more than ⌊ n/2 ⌋ times. 
* (bit-counting as a usual way, but here we actually also can adopt sorting and Moore Voting Algorithm)

```
int majorityElement(vector<int>& nums) {
    int len = sizeof(int)*8, size = nums.size();
    int count = 0, mask = 1, ret = 0;
    for(int i = 0; i < len; ++i) {
        count = 0;
        for(int j = 0; j < size; ++j)
            if(mask & nums[j]) count++;
        if(count > size/2) ret |= mask;
        mask <<= 1;
    }
    return ret;
}
```

* Single Number III

Given an array of integers, every element appears three times except for one. Find that single one. (Still this type can be solved by bit-counting easily.) But we are going to solve it by digital logic design

```
//inspired by logical circuit design and boolean algebra;
//counter - unit of 3;
//current   incoming  next
//a b            c    a b
//0 0            0    0 0
//0 1            0    0 1
//1 0            0    1 0
//0 0            1    0 1
//0 1            1    1 0
//1 0            1    0 0
//a = a&~b&~c + ~a&b&c;
//b = ~a&b&~c + ~a&~b&c;
//return a|b since the single number can appear once or twice;
int singleNumber(vector<int>& nums) {
    int t = 0, a = 0, b = 0;
    for(int i = 0; i < nums.size(); ++i) {
        t = (a&~b&~nums[i]) | (~a&b&nums[i]);
        b = (~a&b&~nums[i]) | (~a&~b&nums[i]);
        a = t;
    }
    return a | b;
}
```

* Maximum Product of Word Lengths

Given a string array words, find the maximum value of length(word[i]) * length(word[j]) where the two words do not share common letters. You may assume that each word will contain only lower case letters. If no such two words exist, return 0.
```
Example 1:
Given ["abcw", "baz", "foo", "bar", "xtfn", "abcdef"]
Return 16
The two words can be "abcw", "xtfn".

Example 2:
Given ["a", "ab", "abc", "d", "cd", "bcd", "abcd"]
Return 4
The two words can be "ab", "cd".

Example 3:
Given ["a", "aa", "aaa", "aaaa"]
Return 0
No such pair of words.

Since we are going to use the length of the word very frequently and we are to compare the letters of two words checking whether they have some letters in common:

using an array of int to pre-store the length of each word reducing the frequently measuring process;
since int has 4 bytes, a 32-bit type, and there are only 26 different letters, so we can just use one bit to indicate the existence of the letter in a word.
int maxProduct(vector<string>& words) {
    vector<int> mask(words.size());
    vector<int> lens(words.size());
    for(int i = 0; i < words.size(); ++i) lens[i] = words[i].length();
    int result = 0;
    for (int i=0; i<words.size(); ++i) {
        for (char c : words[i])
            mask[i] |= 1 << (c - 'a');
        for (int j=0; j<i; ++j)
            if (!(mask[i] & mask[j]))
                result = max(result, lens[i]*lens[j]);
    }
    return result;
}
```