Determine if a person can attend all meetings given their time intervals. The intervals may overlap, and you need to decide if there are any conflicts.

Given an array of meeting time intervals consisting of start and end times [[s1,e1],[s2,e2],...] (si < ei), determine if a person could attend all meetings.

```
import java.util.Arrays;

public class MeetingRooms {
    public static void main(String[] args) {
        int[][] intervals1 = {{0, 30}, {5, 10}, {15, 20}};
        int[][] intervals2 = {{7, 10}, {2, 4}};
        
        System.out.println(canAttendMeetings(intervals1)); // Output: false
        System.out.println(canAttendMeetings(intervals2)); // Output: true
    }

    public static boolean canAttendMeetings(int[][] intervals) {
        if (intervals == null || intervals.length == 0) {
            return true;
        }

        // Sort the intervals by start time
        Arrays.sort(intervals, (a, b) -> a[0] - b[0]);

        // Check for overlapping intervals
        for (int i = 1; i < intervals.length; i++) {
            if (intervals[i][0] < intervals[i - 1][1]) {
                return false; // Found an overlap
            }
        }

        return true; // No overlaps found
    }
}

```