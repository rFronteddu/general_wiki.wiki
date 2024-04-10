Assume to have two strings, what is the minimum number of edits {add, replace, delete} to get from s1 to s2?
```
package leetcode_exercises.dp;

import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class MinimumEditDistance
{
    public static int med (String s1, String s2) {

        //   0 a b c d e f
        //   0 1 2 3 4 5 6
        // a 1 0 1 2 3 4 5
        // z 2 1 1 2 3 4 5
        // c 3 2 2 1 2 3 4
        // e 4 3 3 2 2 2 3
        // d 5 4 4 3 2 3 3

        // if s1[i] == s2[j] then dp[i][j] = dp[i-1][j-1]
        // else dp[i][j] = min(dp[i-1][j-1], dp[i-1][j], dp[i][j-1]) + 1
        // to rebuild operations starting from end,
        //     if same move diagonally nothing happens
        //     if different, move in minimum direction, left delete, up add, diagonal replace

        int[][] dp = new int[s1.length () + 1][s2.length () + 1];
        for (int i = 0; i <= s1.length (); i++) {
            dp[i][0] = i;
        }
        for (int j = 0; j <= s2.length (); j++) {
            dp[0][j] = j;
        }

        for (int i = 1; i <= s1.length (); i++) {
            for (int j = 1; j <= s2.length (); j++) {
                if (s1.charAt (i - 1) == s2.charAt (j - 1)) {
                    dp[i][j] = dp[i - 1][j - 1];
                } else {
                    dp[i][j] = Math.min (dp[i - 1][j - 1], Math.min (dp[i - 1][j], dp[i][j - 1])) + 1;
                }
            }
        }

        // backtrace to rebuild operations
        int i = s1.length (), j = s2.length ();
        List<String> operations = new ArrayList<> ();

        while (i > 0 && j > 0) {
            if (s1.charAt (i - 1) == s2.charAt (j - 1)) {
                operations.add ("same");
                i--;
                j--;
            } else if (dp[i][j] == dp[i - 1][j - 1] + 1) {
                // diagonal
                operations.add ("replace " + s1.charAt (i - 1) + " with " + s2.charAt (j - 1));
                i--;
                j--;
            } else if (dp[i][j] == dp[i - 1][j] + 1) {
                // up
                operations.add ("delete " + s1.charAt (i - 1));
                i--;
            } else if (dp[i][j] == dp[i][j - 1] + 1) {
                // left
                operations.add ("add " + s2.charAt (j - 1));
                j--;
            }
        }
        while (i > 0) {
            operations.add ("delete " + s1.charAt (i - 1));
            i--;
        }
        while (j > 0) {
            operations.add ("add " + s2.charAt (j - 1));
            j--;
        }
        Collections.reverse(operations);

        System.out.println ("Operations:");
        for (String operation : operations) {
            System.out.println ("\t" + operation);
        }
        return dp[s1.length ()][s2.length ()];
    }
}

```