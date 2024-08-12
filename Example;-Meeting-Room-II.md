Determining the minimum number of meeting rooms required to accommodate all meetings without overlaps. 

Given an array of meeting time intervals consisting of start and end times [[s1,e1],[s2,e2],...] (si < ei), find the minimum number of conference rooms required.

This problem can be solved using a combination of sorting and a min-heap (priority queue).

```
import java.util.Arrays;
import java.util.PriorityQueue;

public class MeetingRoomsII {
    public int minMeetingRooms(int[][] intervals) {
        if (intervals == null || intervals.length == 0) {
            return 0;
        }

        // Sort the intervals by start time
        Arrays.sort (intervals, (a, b) -> Integer.compare(a[0], b[0]);

        // Min-heap to keep track of end times of meetings
        PriorityQueue<Integer> mheap = new PriorityQueue<>();

        // Add the end time of the first meeting
        mheap.add (intervals[0][1]);

        // Iterate over remaining intervals
        for (int i = 1; i < intervals.length; i++) {
            // If the room with the earliest end time is free, remove it from the mheap 
            if (intervals[i][0] >= mheap .peek()) {
                mheap.poll();
            }

            // Add the current meeting's end time to the heap
            mheap.add (intervals[i][1]);
        }

        // The size of the heap is the minimum number of rooms required
        return mheap.size();
    }

    public static void main(String[] args) {
        MeetingRoomsII solution = new MeetingRoomsII();

        int[][] intervals1 = {{0, 30}, {5, 10}, {15, 20}};
        System.out.println ("Minimum meeting rooms required: " + solution.minMeetingRooms(intervals1)); // Output: 2

        int[][] intervals2 = {{7, 10}, {2, 4}};
        System.out.println ("Minimum meeting rooms required: " + solution.minMeetingRooms(intervals2)); // Output: 1
    }
}

```