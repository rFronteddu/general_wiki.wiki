Given several matrices, determine the best way to multiply them.

* Let $`A_{i..j}`$ be the matrix that results from evaluating the product $`A_{i} * A_{i+1} * ... * A_{j}`$ for i<=j.



m(i,j) = 
* 0 if i==j
* min[m(i, k) + m(k+1, j) + $`P_{i-1} * P_k * P_j`$] for k in [i, j-1]

```
public class MatrixChain
{
    public static int matrixChain (int[][] dims) {
        // matrices =[[2,3], [3,6], [6,4], [4,5]]
        //   0 1 2 3
        // 0 0 a d f
        // 1   0 b e
        // 2     0 c
        // 3       0
        // Diagonal is 0 because it is the base case in which there is only one matrix => no mul
        // len=2
        // a = 0*1 = 2x3x6 = 36
        // b = 1*2 = 3x6x4 = 72
        // c = 2*3 = 6x4x5 = 120
        // len=3
        // d = min (0*1) *2 || 0*(1*2)
        //           a + 2x6x4 = 84 || 2x3x4 + b = 96 => 84
        // e = min (1*2) *3 || 1*(2*3)
        //           b + 3x4x5 = 132 || 3x6x5 + c = 210 => 132
        // len=4
        // f = min 0*(1*2*3) || (0*1) * (2*3) || (0*1*2) *3
        //         0 * e || a * c || d * 3
        //         2x3x5 + 132 = 162 || 36 + 120 + 2x6x5 = 216 || 84 + 2x4x5 = 124 => 124

        int n = dims.length - 1; // Number of matrices
        int[][] dp = new int[n + 1][n + 1];
        int[][] splitPoints = new int[n + 1][n + 1]; // Store split points

        // Initialize the dynamic programming table
        for (int len = 2; len <= n; len++) {
            for (int i = 1; i <= n - len + 1; i++) {
                int j = i + len - 1;
                dp[i][j] = Integer.MAX_VALUE;
                for (int k = i; k < j; k++) {
                    int cost = dp[i][k] + dp[k + 1][j] + dims[i - 1][0] * dims[k][1] * dims[j][1];
                    if (cost < dp[i][j]) {
                        dp[i][j] = cost;
                        splitPoints[i][j] = k; // Store split point
                    }
                }
            }
        }

        // Print matrices and split points
        printMatrices(splitPoints, 1, n, dims);

        // The minimum cost is stored in dp[1][n]
        return dp[1][n];
    }

    // Recursive function to print matrices and split points
    private static void printMatrices(int[][] splitPoints, int i, int j, int[][] dims) {
        if (i == j) {
            System.out.println("Matrix " + i + ": [" + dims[i - 1][0] + " x " + dims[i][1] + "]");
        } else {
            int k = splitPoints[i][j];
            System.out.println("Multiplying matrices " + i + " to " + k + " and " + (k + 1) + " to " + j);
            printMatrices(splitPoints, i, k, dims);
            printMatrices(splitPoints, k + 1, j, dims);
        }
    }
}
```
