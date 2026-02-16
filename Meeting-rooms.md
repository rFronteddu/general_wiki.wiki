/*
You are given an array of meeting time intervals: intervals[i] = [start_i, end_i]

Return the minimum number of conference rooms required so that all meetings can take place without conflict.

Two meetings conflict if their time intervals overlap.

You may assume:

1 <= intervals.length <= 10^4
0 <= start_i < end_i <= 10^6


Meetings that end exactly when another begins do NOT overlap.

Example:
[1, 3], [3, 5]

These can use the same room.

Test Cases
Case 1 – Simple Overlap
Input:
[[0,30],[5,10],[15,20]]

Output:
2

Explanation:

[0,30] overlaps with both others

At time 5–10 → two rooms needed

Case 2 – No Overlap
Input:
[[7,10],[2,4]]

Output:
1

Case 3 – Touching Boundaries
Input:
[[1,5],[5,10],[10,15]]

Output:
1

Case 4 – All Overlapping
Input:
[[1,10],[2,9],[3,8],[4,7]]

Output:
4

Case 5 – Mixed
Input:
[[1,4],[2,5],[7,9],[3,6]]

Output:
3

Case 6 – Single Meeting
Input:
[[5,8]]

Output:
1

Case 7 – Same Start Time
Input:
[[1,4],[1,3],[1,2]]

Output:
3
*/

```
import java.util.Map;
import java.util.HashMap;
import java.util.List;
import java.util.ArrayList;
import java.util.Arrays;

class Main {
    static int minRooms(int[][] meetings) {
        // {0, 30},{5, 10},{15, 20}
        // r = 1
        // e = 10
        // {5, 10} {15, 20} {0, 30} 
        //              
        
        if(meetings.length == 0) return 0;
        int rooms = 1;
        // sort by start
        Arrays.sort(meetings, (a, b) -> a[1]-b[1]);
  
        int e = meetings[0][1];
        for (int i = 1; i < meetings.length; i++) {

            if (meetings[i][0] < e) {
                // overlap
                rooms++;
            } else {
                e = meetings[i][1];
            }
        }
        
        return rooms;
    }
    
    public static void main(String[] args) {
        List<int[][]> testCases = new ArrayList<>();
        List<Integer> answers = new ArrayList<>();
        testCases.add(new int[][]{ {0,30},{5,10},{15,20}});
        answers.add(2);
        
        testCases.add(new int[][]{ {7,10},{2,4}});
        answers.add(1);

        testCases.add(new int[][]{{1,5},{5,10},{10,15}});
        answers.add(1);

        testCases.add(new int[][]{ {1,10},{2,9},{3,8},{4, 7}});
        answers.add(4);
        
        testCases.add(new int[][]{{1,4},{2,5},{7,9},{3,6}});
        answers.add(3);

        testCases.add(new int[][]{{5,8}});
        answers.add(1);
        
        testCases.add(new int[][]{{1,4},{1,3},{1,2}});
        answers.add(3);
        testCases.add(new int[][]{{0,3},{1,5},{4,7}});
        answers.add(2);
        for(int i = 0; i < testCases.size(); i++) {
            int result = minRooms(testCases.get(i));
            System.out.println(result + " expected: " + answers.get(i) + " " + (result == answers.get(i)));
        }
        
    }
}
```