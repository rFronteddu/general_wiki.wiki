Assume to have unlimited coins of different nominations, how many coins to get to a total.

## Improved version
* Total == 13
* Coins: 7, 2, 3, 6

* Stores coins to get to number

| 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  | 11  | 12  | 13  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0   | inf | inf | inf | inf | inf | inf | inf | inf | inf | inf | inf | inf | inf |

* Store previous coin

| 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  | 11  | 12  | 13  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| -1  | -1  | -1  | -1  | -1  | -1  | -1  | -1  | -1  | -1  | -1  | -1  | -1  | -1  |

* j = 0 => coin == 7

| 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  | 11  | 12  | 13  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0   | inf | inf | inf | inf | inf | inf | 1   | inf | inf | inf | inf | inf | inf |

| 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  | 11  | 12  | 13  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| -1  | -1  | -1  | -1  | -1  | -1  | -1  | 0   | -1  | -1  | -1  | -1  | -1  | -1  |

* j = 1 => coin == 2

| 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  | 11  | 12  | 13  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0   | inf | 1   | inf | 2   | inf | 3   | 1   | 4   | 2   | 5   | 3   | 6   | 4   |

| 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  | 11  | 12  | 13  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| -1  | -1  | 1   | -1  | 1   | -1  | 1   | 0   | 1   | 1   | 1   |  1  |  1  | 1   |

* j = 2 => coin == 3

| 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  | 11  | 12  | 13  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0   | inf | 1   | 1   | 2   | 2   | 2   | 1   | 3   | 2   | 2   | 3   | 3   | 3   |

| 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  | 11  | 12  | 13  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| -1  | -1  | 1   | 2   | 1   | 2   | 2   | 0   | 2   | 1   | 2   |  1  |  2  | 2   |


* j = 3 => coin == 6

| 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  | 11  | 12  | 13  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0   | inf | 1   | 1   | 2   | 2   | 1   | 1   | 2   | 2   | 2   | 3   | 2   | 3   |

| 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  | 11  | 12  | 13  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| -1  | -1  | 1   | 2   | 1   | 2   | 3   | 0   | 3   | 1   | 2   |  1  |  3  | 2   |


```
maxCoins(x, total)
   let d[0..total] init to max
   let s[0..total] init to -1

   d[0] = 0 // 0 coins are needed to get a total of 0

    for j = 0 to x.len - 1
        for i = 0 to total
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



## OLD VERSION
```
//   0 1 2 3 4 5 6 7 8 9 10 11
// 1 0 1 2 3 4 5 6 7 8 9 10 11
// 5 0 1 2 3 4 1 2 3 4 5  2 3
// 6 0 1 2 3 4 1 1 2 3 4  2 2
// 8 0 1 2 3 4 1 1 2 1 2  2 2

// c[1..n]
CoinChange(c, total)
    let d[0..c.len, 0..total]
    for i = 0 to c.len
        d[i, 0] = 0

    // assumes we have a coin 1 otherwise we could add another lane and set the cells to inf so when we pick the min
    // we pick from the current row
    for j = 0 to total
        d[0, j] = j

    for i = 1 to c.len
        for j = 1 to total
            if c[i] < j
                d[i,j] = d[i-1, j]
            else 
                d[i,j] = min(d[i-1,j], 1 + d[i, j-c[i]])

    print("Min coins is: " + d[c.len, total])

    chosenCoins = []
    i = c.len
    j = total
    while i > 0 && j > 0
        if dp[i,j] == dp[i-1,j]
            // coin not chosen
            i--
        else 
            chosenCoins.push(c[i])
            j = j - c[i]

    print("Coins chosen:")
    for coin : chosenCoins
        print(coin)
```