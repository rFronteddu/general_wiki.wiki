# Intro
Use the two pointers technique when:
* The input is a sorted array or can be sorted.
* You’re looking for:
  * Pairs or subarrays with a condition (sum, difference, etc.).
  * In-place modifications (no extra space).
* Window-like problems where ends move toward each other.
* You need to reduce O(n²) brute force to O(n).

Typical pointer setups:
* left at start, right at end
* or slow and fast pointers

Ask yourself:
* Is the array sorted or sortable?
* Do I need:
  * Pairs?
  * In-place updates?
  * Min/max distance or area?
* Can I move one pointer to improve the condition?

If yes → Two pointers is a strong candidate.

## Typical problems
* [Reverse String / Array (In-Place)](https://leetcode.com/problems/reverse-string/) (O(n) time, O(1) space)
* [Pair With Target Sum (Sorted Array)](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)
* [Remove Duplicates I](https://leetcode.com/problems/remove-duplicates-from-sorted-array/)
* [Remove Duplicates II](https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/) *
* [Container With Most Water](https://leetcode.com/problems/container-with-most-water)
* [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) *
* [Squares of a Sorted Array](https://leetcode.com/problems/squares-of-a-sorted-array/) *
* [3Sum](https://leetcode.com/problems/3sum/) *
* [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/)
* [Determine if a linked list has a cycle](https://leetcode.com/problems/linked-list-cycle/)
* [Linked List Cycle II](https://leetcode.com/problems/linked-list-cycle-ii/)
* [Find the Duplicate Number](https://leetcode.com/problems/find-the-duplicate-number/)
* [Determine if a number is happy](https://leetcode.com/problems/happy-number/)
* [Move Zeroes - Slow–fast (in-place compaction)](https://leetcode.com/problems/move-zeroes/)
* [Remove Element - Slow–fast (filter in-place)](https://leetcode.com/problems/remove-element/)
* [Sort Colors - 3 pointers (low, mid, high)g)](https://leetcode.com/problems/sort-colors/)
* [Minimum Size Subarray Sum - Sliding window (two pointers)](https://leetcode.com/problems/minimum-size-subarray-sum/)
* [Longest Substring Without Repeating Characters - Sliding window + hash set](https://leetcode.com/problems/longest-substring-without-repeating-characters/)
* [Subarray Product Less Than K - Sliding window](https://leetcode.com/problems/subarray-product-less-than-k/)
* [Is Subsequence - Two forward pointers](https://leetcode.com/problems/is-subsequence/)
* [Partition Labels -  Expanding right boundary](https://leetcode.com/problems/partition-labels/)
* [4Sum - Sort + nested + two pointers](https://leetcode.com/problems/4sum/)
* [Intersection of Two Arrays II - Sort + merge-like pointers](https://leetcode.com/problems/intersection-of-two-arrays-ii/)
* [Backspace String Compare - Reverse two pointers](https://leetcode.com/problems/backspace-string-compare/)
* [Next Permutation - Two pointers + reverse suffix](https://leetcode.com/problems/next-permutation/)

# Lists and Cycles => O(n)
A classic problem is to detect if there are cycles in a list. Imagine two runners. If they are running on a circular path, a faster runner will reach the slower one (see the tortoise and hare math). To detect the node that starts the cycle, first you use the 2PT to detect if there is a cycle, then reset the slow pointer and advance both 1 step at a time until they meet again.

## 2PT In Linked List Template
```
ListNode slow = head;
ListNode fast  head;

// change condition to fit problem
while (slow != null && fast != null && fast.next != null) {
    slow = slow.next;
    fast = fast.next.next;
    if (slow == fast) { // fit to problem
        return true;
    }
}
return false; // fit to problem
```

Tips:
* O(n+m) = O(n) where m<n is the number of steps to catch up before the two pointers meet if there are cycles.

Example: [Reverse Array](https://github.com/rFronteddu/ds_wiki/wiki/Example:-Reverse-elements-in-an-array)

# 2PT II
You can also use two pointers that move at different speed.

Example: [Remove element from array in place, return new len](https://github.com/rFronteddu/ds_wiki/wiki/Example:--Remove-all-instances-of-a-value-in-place-and-return-the-new-len)