Range Addition (LeetCode 370)

You are given:

An integer length

A list of updates, where each update is of the form:

[startIndex, endIndex, inc]
🧩 Problem Description

You have an array arr of size length, initially filled with 0s.

For each update [startIndex, endIndex, inc], you must:

Add inc to every element in arr from index startIndex to endIndex inclusive.

After applying all updates, return the final modified array.

📥 Input

int length

int[][] updates

Where:

0 <= startIndex <= endIndex < length

-10^5 <= inc <= 10^5

📤 Output

Return the final array after applying all updates.

📌 Example 1
Input
length = 5
updates = [
  [1, 3, 2],
  [2, 4, 3],
  [0, 2, -2]
]
Explanation

Start with:

[0, 0, 0, 0, 0]

After [1,3,2]:

[0, 2, 2, 2, 0]

After [2,4,3]:

[0, 2, 5, 5, 3]

After [0,2,-2]:

[-2, 0, 3, 5, 3]
Output
[-2, 0, 3, 5, 3]
📌 Example 2
Input
length = 3
updates = [
  [0, 2, 1],
  [0, 2, 2]
]
Output
[3, 3, 3]
📌 Constraints

1 <= length <= 10^5

0 <= updates.length <= 10^4