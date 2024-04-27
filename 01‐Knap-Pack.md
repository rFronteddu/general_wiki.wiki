You are given a total capacity and several items with a value and a weight. You are asked to to pick items such that the sum of the values is maximum but the sum of weight is smaller or equal to the total capacity.

* It is called 0/1 because you either pick an item or not
* If we could split an item, we could use a greedy solution where we sort the items and pick the best item based on value-to-weight ratio each time until we split the last one.

Rationale:
Whenever a new items comes up, we must decide whether to pick it or not.
* If we pick the item, the max value will be the item value + whatever item we can fit by subtracting the new item weight from the total capacity or the best without including this item.

```
public class KnapSack01
{
    public static int knapSack (int[] wt, int[] val, int totalW) {
        //          j
        // V/W    0 1 2 3 4 5 6 7
        // 1/1 i  0 1 1 1 1 1 1 1
        // 4/3    0 1 1 4 5 5 5 5
        // 5/4    0 1 1 4 5 6 6 9
        // 7/5    0 1 1 4 5 7 7 9

        // dp is initialized to 0
        int[][] dp = new int[wt.length + 1][totalW + 1];
       
        for (int i = 1; i <= wt.length; i++) {
            // for each item

            for (int j = 0; j <= totalW; j++) {
                // for each weight from 0 to total weight, consider if the item can be included
                if (wt[i-1] <= j) {
                    // the weight of the current item (weights[i - 1])
                    // is less than or equal to the current capacity (j).

                    dp[i][j] = Math.max (
                            dp[i - 1][j], // max value without current item
                            val[i - 1] + dp[i - 1][j- wt[i - 1]]); // current item val[i - 1] + what is left
                } else {
                    // the weight of the current item is more than the current capacity.
                    // pick the previously computed max achievable, note that for each item we consider up
                    // to total weight, so we can pick the max value from the previous item
                    dp[i][j] = dp[i - 1][j];
                }
            }
        }

        return dp[wt.length][totalW];
    }
}
```
Simple Print
```
printKS(v, w, dp)
    i = w.len
    j = tw
    list l
    while(i > 0 && j > 0) 
        if(dp[i, j] != dp[i-1, j] 
            l.add(v[i-1])
            j -= w[i-1]
        i--
    l.reverse
    print l  
    
```

To print the selected items we backtrack observing that starting from the end, if an item is selected, w[i][j] != w[i-1][j]. Once that is the case,
we move left of the weight of element j and perform the same check. We keep going until we have no remaining weight.
```
// Backtrack to find selected items
List<Integer> selected = new ArrayList<>();
int remainingWeight = totalW;
for (int i = wt.length; i > 0; i--) {
    if (dp[i][remainingWeight] != dp[i - 1][remainingWeight]) {
        // Item i was selected
        selectedItems.add(i - 1);
        remainingWeight -= wt[i - 1];
    }
}
// Print selected items
System.out.println("Selected items:");
for (int index : selected ) {
    System.out.println ("Item " + index + ": Weight = " + wt[index] + ", Value = " + val[index]);
}
```