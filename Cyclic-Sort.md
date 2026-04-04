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
* [Missing Number]() = Find the missing number in [0..n].
* [Find All Numbers Disappeared in an Array]() Numbers are [1..n]. Some missing.
* [Find the Duplicate Number]() One number repeated.
* [Set Mismatch]() One duplicated and one missing.
* [Find All Duplicates in an Array]()
* [Third Maximum Number]() Not pure cyclic sort but useful practice.

## Medium (Classic Cyclic Sort)
* [First Missing Positive]() One of the most important cyclic-sort problems.

8

🔗 Find the Smallest Missing Positive Number
Classic pattern variant.

9

🔗 Kth Missing Positive Number

10

🔗 Find Missing Observations

11

🔗 Restore the Array From Adjacent Pairs

12

🔗 Corrupt Pair Problem
Duplicate + missing pair.

13

🔗 Missing Number II

🔴 Hard (Advanced Variants)

These require cyclic-sort reasoning combined with other techniques.

14

🔗 First Missing Positive
(considered hard because of constraints)

15

🔗 Recover the Original Array

16

🔗 Find Missing and Repeated Values

17

🔗 Array Nesting

Uses index-placement logic.

18

🔗 Couples Holding Hands

Uses swap-to-correct-position logic.

19

🔗 Minimum Swaps to Arrange a Binary Grid

Swap-based positioning idea.

20

🔗 Minimum Number of Swaps to Make the String Balanced

Conceptually similar swap reasoning.

The 4 Core Cyclic Sort Interview Patterns
Pattern 1 — Missing number

Problems:

#268
#448
#1539
Pattern 2 — Duplicate numbers

Problems:

#442
#287
Pattern 3 — Missing + duplicate pair

Problems:

#645
#2965
Pattern 4 — First missing positive

Problems:

#41

This is the most common FAANG interview version.

The Core Cyclic Sort Template
int i = 0;

while(i < nums.size()) {
    int correct = nums[i] - 1;

    if(nums[i] != nums[correct])
        swap(nums[i], nums[correct]);
    else
        i++;
}

Then scan for mismatches.


Cyclic Sort problems are actually just a few repeatable templates. Once you recognize the number range, you can apply one of these 6 templates and solve ~95% of interview problems.

The key condition for Cyclic Sort:

Numbers are in a bounded range
[1..n]  or  [0..n]

Then you swap numbers into their correct index.

Template 1 — Basic Cyclic Sort (place numbers 1..n)

Use when:

nums contains numbers 1..n

Correct index:

value v -> index v-1
Template
int i = 0;

while (i < nums.size()) {
    int correct = nums[i] - 1;

    if (nums[i] != nums[correct])
        swap(nums[i], nums[correct]);
    else
        i++;
}
Problems
Find All Numbers Disappeared in an Array
Find All Duplicates in an Array
Template 2 — Missing Number [0..n]

Range:

0..n

Correct index:

value v -> index v
Template
int i = 0;

while (i < nums.size()) {
    if (nums[i] < nums.size() && nums[i] != nums[nums[i]])
        swap(nums[i], nums[nums[i]]);
    else
        i++;
}
Problems
Missing Number

Then scan:

for (int i = 0; i < nums.size(); i++)
    if (nums[i] != i)
        return i;

return nums.size();
Template 3 — Find Missing Numbers

Range:

1..n

Idea:

cyclic sort
collect mismatches
Template
vector<int> result;

for(int i = 0; i < nums.size(); i++) {
    if(nums[i] != i + 1)
        result.push_back(i + 1);
}
Problems
Find All Numbers Disappeared in an Array
Template 4 — Find Duplicates

Duplicates appear when the correct index already has the same value.

Template
while (i < nums.size()) {
    int correct = nums[i] - 1;

    if (nums[i] != nums[correct])
        swap(nums[i], nums[correct]);
    else
        i++;
}

Then:

for(int i = 0; i < nums.size(); i++)
    if(nums[i] != i + 1)
        duplicates.push_back(nums[i]);
Problems
Find All Duplicates in an Array
Template 5 — Find Missing + Duplicate Pair

One duplicate and one missing.

Template
while(i < nums.size()) {
    int correct = nums[i] - 1;

    if(nums[i] != nums[correct])
        swap(nums[i], nums[correct]);
    else
        i++;
}

Then:

for(int i = 0; i < nums.size(); i++) {
    if(nums[i] != i + 1)
        return {nums[i], i + 1};
}
Problems
Set Mismatch
Template 6 — First Missing Positive (Hard)

Range:

[-inf .. inf]

But we only care about:

1..n
Template
int i = 0;

while(i < nums.size()) {

    int correct = nums[i] - 1;

    if(nums[i] > 0 &&
       nums[i] <= nums.size() &&
       nums[i] != nums[correct]) {

        swap(nums[i], nums[correct]);
    }
    else
        i++;
}

Then:

for(int i = 0; i < nums.size(); i++)
    if(nums[i] != i + 1)
        return i + 1;

return nums.size() + 1;
Problem
First Missing Positive

This is the most famous cyclic sort interview problem.

The 3 Recognition Rules

You should think Cyclic Sort when you see:

Rule 1
Numbers range from 1..n
Rule 2
Find missing / duplicate numbers
Rule 3
Solve in O(n) time with O(1) space
Complexity

All cyclic sort problems:

Time:  O(n)
Space: O(1)

Because every swap places one number correctly.