Assume to have unlimited coins of different nominations, what is the minimum number of coins to get to a total.

```
maxCoins(x, total)
   let d[0..total] init to max
   let s[0..total] init to -1

   Arrays.sort(x)

   for i = 0 to total
       for coin : x
           if coin > i:
               break;
           q = 1 + d[i - x[j]]
           if q < d[i]
               d[i] = q
               s[i] = j
   if d[total] == max
        print("Not possible to reach total with coins")
        return

    
    while total != 0
        print("coin: " + x[s[total]] 
        total = total - x[s[total]]
```