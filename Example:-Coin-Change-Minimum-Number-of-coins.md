Assume to have unlimited coins of different nominations, how many coins to get to a total.

```
public class CoinChange
{
    public static int coinChange (int[] coins, int amount) {
        //   0 1 2 3 4 5 6 7 8 9 10 11
        // 1 0 1 2 3 4 5 6 7 8 9 10 11
        // 5 0 1 2 3 4 1 2 3 4 5  2 3
        // 6 0 1 2 3 4 1 1 2 3 4  2 2
        // 8 0 1 2 3 4 1 1 2 1 2  2 2

        int[][] dp = new int[coins.length + 1][amount + 1];
        for (int j = 1; j <= amount; j++) {
            dp[0][j] = j;
        }

        for (int i = 1; i <= coins.length; i++) {
            for (int j = 1; j <= amount; j++) {
                if (j < coins[i - 1]) {
                    dp[i][j] = dp[i - 1][j];
                } else {
                    dp[i][j] = Math.min (dp[i - 1][j], dp[i][j - coins[i - 1]] + 1);
                }
            }
        }

        int i = coins.length;
        int j = amount;
        while (i > 0 && j > 0) {
            if (dp[i][j] == dp[i - 1][j]) {
                // we go up, answer comes from somewhere else
                i--;
            } else if(dp[i][j] == dp[i][j - coins[i -1]] + 1) {
                // we go left, we have a coin
                System.out.println ("Coin: " + coins[i - 1]);
                j -= coins[i - 1];
            }
        }

        return dp[coins.length][amount];
    }

```