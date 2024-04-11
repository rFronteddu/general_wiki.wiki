In the isSubsetSum method, you are trying to determine whether there exists a subset of the given array arr that adds up to the given sum sum.

```
package leetcode_exercises.dp;

import java.util.ArrayList;
import java.util.List;

public class SubSetSum
{
    public static boolean isSubsetSum (int[] arr, int sum) {
        //              j ->
        //    0 1 2 3 4 5 6 7 8 9 10 11
        // 2  T F T F F F F F F F  F  F
        // 3  T F T T F T F F F F  F  F
        // 7  T F T T F T F T F T  F  T
        // 8  T F T T F T F T T T  F  T
        // 10 T F T T F T F T T T  F  T

        // to find the elements, we can backtrack the dp array
        // if dp[i][j] == dp[i-1][j] then the element is not included
        // if dp[i][j] == dp[i-1][j-arr[i-1]] then the element is included
        // if we reach dp[0][0] then we have found the elements

        boolean[][] dp = new boolean[arr.length + 1][sum + 1];
        // empty set can do sum of 0
        dp[0][0] = true;
        for (int i = 1; i <= arr.length; i++) {
            for (int j = 1; j <= sum; j++) {
                if (j < arr[i - 1]) {
                    dp[i][j] = dp[i - 1][j];
                } else {
                    dp[i][j] = dp[i - 1][j] || dp[i - 1][j - arr[i - 1]];
                }
            }
        }
        // Backtrack to find the elements forming the subset
        List<Integer> subset = new ArrayList<> ();
        int i = arr.length;
        int j = sum;
        while (i > 0 && j > 0) {
            if (dp[i][j] && !dp[i - 1][j]) {
                subset.add(arr[i - 1]);
                j -= arr[i - 1];
            }
            i--;
        }

        // Print the subset
        System.out.print("Subset with sum " + sum + ": ");
        for (int k = subset.size() - 1; k >= 0; k--) {
            System.out.print(subset.get(k) + " ");
        }
        System.out.println();

        return dp[arr.length][sum];
    }
}

```