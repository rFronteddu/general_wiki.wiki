When: Numbers in range [1…N]
Use cases:
* Find missing number
* Find duplicates
* First missing positive

Cyclic Sort typically applies when:
* numbers are in range [1..n] or [0..n]
* and the goal is to place each number at its correct index.

Correct index formulas:
* value v in [1..n] -> index = v - 1
* value v in [0..n] -> index = v

## Easy
* [Missing Number](https://leetcode.com/problems/missing-number/) = Find the missing number in [0..n].
* [Find All Numbers Disappeared in an Array](https://leetcode.com/problems/find-all-numbers-disappeared-in-an-array/) Numbers are [1..n]. Some missing.
* [Find the Duplicate Number](https://leetcode.com/problems/find-the-duplicate-number/) One number repeated.
* [Set Mismatch](https://leetcode.com/problems/set-mismatch/) One duplicated and one missing.
* [Find All Duplicates in an Array](https://leetcode.com/problems/find-all-duplicates-in-an-array/)
* [Third Maximum Number](https://leetcode.com/problems/third-maximum-number/) Not pure cyclic sort but useful practice.

## Medium (Classic Cyclic Sort)
* [First Missing Positive](https://leetcode.com/problems/first-missing-positive/) One of the most important cyclic-sort problems.
* [Find the Smallest Missing Positive Number]() Classic pattern variant.
* [Kth Missing Positive Number](https://leetcode.com/problems/kth-missing-positive-number/)
* [Find Missing Observations](https://leetcode.com/problems/find-missing-observations/)
* [Restore the Array From Adjacent Pairs](https://leetcode.com/problems/restore-the-array-from-adjacent-pairs/)
* [Corrupt Pair Problem](Set Mismatch) Duplicate + missing pair.
* [Missing Number II](Missing Number)

## Hard (Advanced Variants) - These require cyclic-sort reasoning combined with other techniques.
* [First Missing Positive](https://leetcode.com/problems/first-missing-positive/) (considered hard because of constraints)
* [Recover the Original Array](https://leetcode.com/problems/recover-the-original-array/)
* [Find Missing and Repeated Values](https://leetcode.com/problems/find-missing-and-repeated-values/)
* [Array Nesting](https://leetcode.com/problems/array-nesting/) Uses index-placement logic.
* [Couples Holding Hands](https://leetcode.com/problems/couples-holding-hands/) Uses swap-to-correct-position logic.
* [Minimum Swaps to Arrange a Binary Grid](https://leetcode.com/problems/minimum-swaps-to-arrange-a-binary-grid/) Swap-based positioning idea.
* [Minimum Number of Swaps to Make the String Balanced](https://leetcode.com/problems/minimum-number-of-swaps-to-make-the-string-balanced/) Conceptually similar swap reasoning.

## Must known:
* Missing Number
* Find All Numbers Disappeared in an Array
* Find All Duplicates in an Array
* Set Mismatch
* Find the Duplicate Number
* First Missing Positive

## The 4 Core Cyclic Sort Interview Patterns
### Pattern 1 — Missing number
Problems:
* #268
* #448
* #1539

### Pattern 2 — Duplicate numbers
Problems:
* #442
* #287

### Pattern 3 — Missing + duplicate pair
Problems:
* #645
* #2965

### Pattern 4 — First missing positive
Problems:
* #41

## The Core Cyclic Sort Template
```
int i = 0;

while(i < nums.size()) {
    int correct = nums[i] - 1;

    if(nums[i] != nums[correct])
        swap(nums[i], nums[correct]);
    else
        i++;
}

Then scan for mismatches.
```

The key condition for Cyclic Sort:
* Numbers are in a bounded range
* [1..n]  or  [0..n]
Then you swap numbers into their correct index.