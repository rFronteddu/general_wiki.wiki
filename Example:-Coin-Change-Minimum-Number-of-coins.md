Assume to have unlimited coins of different nominations, how many coins to get to a total.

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