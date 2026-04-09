

## Line Sweep
Imagine a vertical or horizontal line sweeping across a plane, processing events in sorted order.

It is heavily used in:
* Interval problems, Computational geometry, Calendar/booking problems, Overlap detection, Skyline problems, 

## Core Idea
* Convert objects into events -> Sort events -> Process them in order -> Maintain some dynamic structure while sweeping
* You are essentially simulating time (or x-axis movement).

## Classic Example — Interval Overlaps
Suppose we have intervals: [1,5][2,6][7,9]
### Step 1: Convert to events, each interval becomes:
* (start, +1)
* (end, -1)

So we get:
* (1, +1), (5, -1), (2, +1), (6, -1), (7, +1), (9, -1)

### Step 2: Sort by time
* (1, +1), (2, +1), (5, -1), (6, -1), (7, +1), (9, -1)

### Step 3: Sweep

Keep a running counter:

| Time	| Change	| Active |
| ----- | ------------- | ------ |
| 1	| +1	| 1 |
| 2	| +1	| 2 |
| 5	| -1	| 1 |
| 6	| -1	| 0 |
| 7	| +1	| 1 |
| 9	| -1	| 0 |

This instantly tells you:
* Maximum overlap = 2
* When everything is free (Active = 0)

Because many problems reduce to:
* “What is happening between sorted boundary events?”
* Instead of checking every pair (O(n²)), you sort once (O(n log n)) and sweep once (O(n)).

## Problems:
* [Meeting Rooms II](https://github.com/rFronteddu/general_wiki/wiki/Meeting-Rooms-II)
* [Meeting Rooms III](https://leetcode.com/problems/meeting-rooms-iii/) 
* [My Calendar II](https://leetcode.com/problems/my-calendar-ii/) * treemap 
* [My Calendar III](https://leetcode.com/problems/my-calendar-iii/) 
* [Car Pooling](https://leetcode.com/problems/car-pooling/)
* [Maximum Population Year](https://leetcode.com/problems/maximum-population-year/)
* [Rectangle Area](https://leetcode.com/problems/rectangle-area/description/) ***
* [Rectangle Area II](https://leetcode.com/problems/rectangle-area-ii/) < ----
* [The Skyline Problem](https://leetcode.com/problems/the-skyline-problem/)
* [Number of Flowers in Full Bloom](https://leetcode.com/problems/number-of-flowers-in-full-bloom/)
* [Points That Intersect With Cars](https://leetcode.com/problems/points-that-intersect-with-cars/)
* [Minimum Interval to Include Each Query](https://leetcode.com/problems/minimum-interval-to-include-each-query/)