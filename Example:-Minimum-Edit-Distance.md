Assume to have two strings, what is the minimum number of edits {add, replace, delete} to get from s1 to s2?

```    
// X = abcdef
// Y = azced
//     a b c d e f
//   0 1 2 3 4 5 6
// a 1 0 1 2 3 4 5
// z 2 1 1 2 3 4 5
// c 3 2 2 1 2 3 4
// e 4 3 3 2 2 2 3
// d 5 4 4 3 2 3 3
// First row/col is how many changes to get from empty string to X/Y
// X[1..n]
// Y[1..m]
MED(X, Y)
    let d[0..X.len, 0..Y.len] be a table
    for i = 1 to X.len
        d[i, 0] = i
    for j = 1 to Y.len
        d[0,j] = j

    for i = 1 to X.len
         for j = 1 to Y.len
             if X[i]==Y[j]
                 // same, no changes needed
                 d[i,j] = d[i-1, j-1]
             else 
                 d[i,j] = 1 + min (d[i-1,j-1], d[i-1, j], d[i,j-1])
                //                   edit        del        add        
    print("Number of operations: " + d[X.len, Y.len])

    i = X.len
    j = Y.len

    l = []
    while i > 0 && j > 0
        if(X[i] == Y[j])
            l.push("same")
            i--
            j--
        else if d[i,j] == 1 + d[i-1,j-1]
            l.push("edit")
        else if d[i,j] == 1 + d[i-1,j]
            l.push("del")
        else
            l.push("add")
    print("Operations:")
    for el : l 
        print(el)
```