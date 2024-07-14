Given an array of intervals where intervals[i] = [starti, endi], merge all overlapping intervals, and return an array of the non-overlapping intervals that cover all the intervals in the input.

```
class Solution {
    public int[][] merge(int[][] intervals) {
        if (intervals.length == 0) {
            return new int[0][];
        }
        List<int[]> l = new LinkedList<>();

        // sort by start
        Arrays.sort (intervals, (a, b) -> Integer.compare(a[0], b[0]));

        int[] candidate = intervals[0];
        l.add(candidate);
 
        for(int[] interval : intervals) {
            int currentEnd = candidate[1];
            int nextStart = interval[0];
            int nextEnd = interval[1];

            if(currentEnd >= nextStart) {
                // overlap
                candidate[1] = Math.max(currentEnd, nextEnd);
            } else {
                // no overlap
                candidate = interval;
                l.add(candidate);
            }
        }
        return l.toArray(new int[l.size()][]);
    }
}
```