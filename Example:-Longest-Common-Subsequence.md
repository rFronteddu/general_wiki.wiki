* Given a sequence X={$`x_1`$,...,$`x_m`$} we say that Z={$`z_1`$,...,$`z_k`$} is a subsequence of X if there is a strictly increasing sequence {$`i_1`$,...,$`i_k`$} of indices of X such that $`X_{i_j}`$ = $`Z_j`$ for each j=1...k.

* Given two sequences X and Y={$`y_1`$,...,$`y_n`$}, Z is a Common Subsequence if it is a subsequence of both.

* In the Longest Common Subsequence problem we are given X and Y and are tasked to find the Longest Common Subsequence.

* To formulate the problem, we observe that if Z is the LCS of X and Y then:
    1. If $`x_m`$ == $`y_n`$ then $`z_k`$ == $`x_m`$ == $`y_n`$ and $`Z_{k-1}`$ is the LCS of $`X_{m-1}`$ and $`Y_{n-1}`$.




Given two sequences, you are tasked to find the longest common subsequence. For example if S1 = abcdaf and S2 = acbcf the LCS is abcf

```
public class LCS
{
    public static String lcs (String s1, String s2) {
        int m = s1.length ();
        int n = s2.length ();
        int[][] dp = new int[m + 1][n + 1];
        //   0 a b c d a f
        //   0 0 0 0 0 0 0
        // a 0 1 1 1 1 1 1
        // c 0 1 1 2 2 2 2
        // b 0 1 2 2 2 2 2
        // c 0 1 2 3 3 3 3
        // f 0 1 2 3 3 3 4

        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                if (s1.charAt (i - 1) == s2.charAt (j - 1)) {
                    // if the characters are the same,
                    // then the length of the common subsequence increases by 1
                    dp[i][j] = dp[i - 1][j - 1] + 1;
                } else {
                    // max between top and left
                    dp[i][j] = Math.max (dp[i - 1][j], dp[i][j - 1]);
                }
            }
        }

        int index = dp[m][n];
        int temp = index;
        char[] lcs = new char[index + 1];
        lcs[index] = '\u0000';

        int i = m;
        int j = n;
        while (i > 0 && j > 0) {
            if (s1.charAt (i - 1) == s2.charAt (j - 1)) {
                lcs[index - 1] = s1.charAt (i - 1);
                i--;
                j--;
                index--;
            } else if (dp[i - 1][j] > dp[i][j - 1]) {
                i--;
            } else {
                j--;
            }
        }
        return String.copyValueOf (lcs, 0, temp);
    }
}

```