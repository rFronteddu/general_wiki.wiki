Problem

You are given an array of meeting time intervals:
```
intervals[i] = [start_i, end_i]
```
Return the minimum number of conference rooms required so that all meetings can be held without overlap.

Two meetings overlap if one starts before another ends. If a meeting ends exactly when another begins, they do not overlap.

Example
Input: [[0,30],[5,10],[15,20]]
Output: 2

Explanation

Room 1: [0,30]
Room 2: [5,10], [15,20]
Java Test Harness

```
import java.util.*;

public class Main {

    public static void main(String[] args) {

        List<List<int[]>> testCases = new ArrayList<>();
        List<Integer> answers = new ArrayList<>();

        // Test Case 1
        testCases.add(Arrays.asList(
                new int[]{0,30},
                new int[]{5,10},
                new int[]{15,20}
        ));
        answers.add(2);

        // Test Case 2
        testCases.add(Arrays.asList(
                new int[]{7,10},
                new int[]{2,4}
        ));
        answers.add(1);

        // Test Case 3
        testCases.add(Arrays.asList(
                new int[]{1,5},
                new int[]{8,9},
                new int[]{8,9}
        ));
        answers.add(2);

        // Test Case 4
        testCases.add(Arrays.asList(
                new int[]{1,3},
                new int[]{6,8}
        ));
        answers.add(1);

        // Test Case 5
        testCases.add(Arrays.asList(
                new int[]{1,4},
                new int[]{2,5},
                new int[]{7,9}
        ));
        answers.add(2);

        for(int i = 0; i < testCases.size(); i++) {
            System.out.print("Experiment " + i + " ");
            solve(testCases.get(i), answers.get(i));
        }
    }

    public static void solve(List<int[]> intervals, int expected) {

        int result = minMeetingRooms(intervals);

        if(result == expected) {
            System.out.println("PASS");
        } else {
            System.out.println("FAIL -> expected " + expected + " got " + result);
        }
    }

    // Stub for your implementation
    public static int minMeetingRooms(List<int[]> intervals) {
        return -1;
    }
}
```