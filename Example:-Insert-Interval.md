You are given an array of non-overlapping intervals intervals where intervals[i] = [starti, endi] represent the start and the end of the ith interval and intervals is sorted in ascending order by starti. You are also given an interval newInterval = [start, end] that represents the start and end of another interval.

Insert newInterval into intervals such that intervals is still sorted in ascending order by starti and intervals still does not have any overlapping intervals (merge overlapping intervals if necessary).

Return intervals after the insertion.

Note that you don't need to modify intervals in-place. You can make a new array and return it.

```
class Solution {
    public int[][] insert(int[][] intervals, int[] newInterval) {
        List<int[]> l = new LinkedList<int[]>();
        int n = intervals.length;
        boolean inserted = false;
        for (int i = 0; i < n; i++) {
            // check for overlap
            int first = intervals[i][0];
            int second = intervals[i][1];

            if(newInterval[0] > second) {
                // no overlap, target goes after current
                l.add (intervals[i]);
            } else if (newInterval[1] < first) {
                // no overlap, target goes before current
                if(!inserted) {
                    l.add(newInterval);
                    inserted = true;
                }
                l.add(intervals[i]);
            } else {
                // overlap, update target to cover both
                newInterval[0] = Math.min (newInterval[0], intervals[i][0]);
                newInterval[1] = Math.max (newInterval[1], intervals[i][1]);
            }
        }
        if (!inserted) {
            // add to end
            l.add (newInterval);
        }
        return l.toArray (new int[l.size()][]);
    }
}
```