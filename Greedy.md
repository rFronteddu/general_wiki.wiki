

When: Local optimum works globally
Use cases:

Activity selection

Jump game

Interval scheduling

## Easy (Greedy Basics)
* [Assign Cookies](https://leetcode.com/problems/assign-cookies/) Greedy idea: give the smallest cookie that satisfies the child.
* [Best Time to Buy and Sell Stock II](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/) Greedy: take every profitable increase.
* [Can Place Flowers](https://leetcode.com/problems/can-place-flowers/) Greedy placement with local checks.
* [ Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) Kadane’s algorithm (greedy + DP).
* [Lemonade Change](https://leetcode.com/problems/lemonade-change/) Greedy: always give largest bills first.

## Medium (Classic Greedy Interview Problems)
* [Jump Game](https://leetcode.com/problems/jump-game/) Greedy: maintain farthest reachable index.

* [Jump Game II](https://leetcode.com/problems/jump-game-ii/) Greedy BFS-style range expansion.

* [Gas Station](https://leetcode.com/problems/gas-station/) Greedy reset when total becomes negative.

* [Partition Labels](https://leetcode.com/problems/partition-labels/) Greedy intervals based on last occurrences.

* [Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/) Classic interval scheduling greedy.

## Hard (Advanced Greedy)
* [Candy](https://leetcode.com/problems/candy/) Two-pass greedy.
* [Minimum Number of Arrows to Burst Balloons](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/) Greedy interval merging.
* [Remove K Digits](https://leetcode.com/problems/remove-k-digits/) Greedy with monotonic stack.
* [Task Scheduler](https://leetcode.com/problems/task-scheduler/) Greedy counting strategy.
* [Course Schedule III](https://leetcode.com/problems/course-schedule-iii/) Greedy + heap.

# The 5 Core Greedy Patterns These Problems Teach
## Interval Scheduling
Examples:
* Non-overlapping Intervals
* Minimum Number of Arrows to Burst Balloons

## Farthest Reach
Examples:
* Jump Game
* Jump Game II

## Greedy Local Choice
Examples:
* Assign Cookies
* Lemonade Change

## Greedy + Stack
Example:
* Remove K Digits

## Greedy + Heap
Example:
* Course Schedule III