## Processing a Series of Items with Iterators
The iterator pattern allows you to perform some task on a sequence of items in turn. An iterator is responsible for the logic of iterating over each item and determining when the sequence has finished. When you use iterators, you don’t have to reimplement that logic yourself. In Rust, iterators are lazy, meaning they have no effect until you call methods that consume the iterator to use it up. Once we’ve created an iterator, we can use it in a variety of ways.


```
    let v1 = vec![1, 2, 3];
    // explicit creation of iterator, this is done implicitly in a for each
    let v1_iter = v1.iter();

    for val in v1_iter {
        println!("Got: {val}");
    }
```

### The Iterator Trait and the next Method