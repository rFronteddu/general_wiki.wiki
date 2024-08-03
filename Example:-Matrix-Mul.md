Given several matrices, determine the best way to multiply them.

## Explanation
* Let $M[i,j]$ be the matrix that results from evaluating the product of matrices from index i to j (inclusive).
  * If $i \le j$, we need to split the product between $M[i,k]$ and $M[k+1, j]$ for $i \leq k \le j$. That is, we first compute $M[i,k]$ and $M[k+1,j]$ and then multiply them together to produce $M[i,j]$. 
  * The cost of this multiplication is the cost of computing $M[i,k]$ plus the cost of computing $M[k+1,j]$ plus the cost of multiplying the two together.
* Observe that if we find an optimal k that minimizes this cost, it must also be possible to split optimally the two resulting matrices; otherwise, k would not be optimal, leading to a contradiction.
* We define our recursive problem as determining the minimum cost of parenthesizing $M[i,j]$ for $1 \leq i \leq j \leq n$. let $m[i,j]$ be the minimum number of scalar multiplications to compute $M[i,j]$. Note that the solution of the full problem for $M[1,n]$ is $m[1,n]$.



Given several matrices, determine the best way to multiply them.

* Let $`A_{i..j}`$ be the matrix that results from evaluating the product $`A_{i} * A_{i+1} * ... * A_{j}`$ for i<=j.
* Note that if the problem is not trivial (i<j), we need to split the product between $`A_{k}`$ and $`A_{k+1}`$ for i<= k < j
* That is we first compute $`A_{i..k}`$ and $`A_{k+1..j}`$ and then multiply them together to produce $`A_{i..j}`$
* The cost of this multiplication is the cost of computing $`A_{i..k}`$ plus the cost of computing $`A_{k+1..j}`$ plus the cost of multiplying the two together.
* Observe that if we find an optimal k that minimize this cost, it must also be possible to split optimally the two resulting matrices otherwise k would not be optimal and we would end in a contradiction.
* We define our recursive problem as determining the minimum cost of parenthesizing $`A_{i} * A_{i+1} * ... * A_{j}`$ for 1 <= i <= j <= n
* Let m[i,j] be the minimum number of scalar multiplications to compute $`A_{i..j}`$, note that the solution of the full problem for $`A_{1..n}`$ is m[1,n]
* We can define m[i,j] recursively as follows.
    * if i==j, m[i,i] = 0 since there is only one matrix and no product to compute
    * if i<j m[i, j] min (m[i, k] + m[k+1, j] + $`P_{i-1}*P_{k}*P_{j}`$, 
    * In this notation, matrix $`A_{i}`$ has dimensions $`P_{i-1}*P_{i}`$
* While we do not know k, we only need to evaluate j-i values for k, namely i, i+1, ..., j-1 since i <= k < j
* To rebuild the solution, we also need to keep track of each k in a matrix. Let s[i, j] be the optimal split k for the cost m[i, j]
* We know that the product of j-i+1 matrices depends on less than j-1+1 matrices
* So for k=1, i+1, ..., j-1 $`A_{i...k}`$ is the product of k-i+1 < j-i+1 matrixes and $`A_{k+1...j}`$ is the product of k-1+1<j-i+1 matrices.
* It follows that for $`A_{i...j}`$ we consider a subproblem of size j-i+1.

```
matrixMul(p)
    n = p.len
    let m [1..n, 1..n] and s[1..n,2..n] be new tables
    for i=1 to n 
        // trivial case
        m[i,i] = 0
    // chain of increasing size
    for len = 2 to n 
        // i is the starting index of the subsequence
        for i = 1 to n-l+1
            // j is the last index of the subsequence starting from i
            j = i+l-1 
            m[i,j] = MaxInt
            for k=i to j-1
                q = m[i,k] + m[k+1, j] + p[i-1] * p[k] * p[j]
                if q < m[i, j]
                    m[i, j] = q
                    s[i, j] = k
    return m and s

```
* To print the result, observe that the last split to be computed is $`A_{1..n}`$ => $`A_{1..s[1,n]}`$ $`A_{s[1,n] + 1, n}`$
* We can then proceed recursively:
```
printMul(s, i, j)
    if(i == j)
        print "A"
    else 
        print "("
        printMul(s, i, s[i, j])
        printMul(s, s[i, j] + 1, j)
        print ")"
printMul(s, 1, n)
```

## JAVA Implementation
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
