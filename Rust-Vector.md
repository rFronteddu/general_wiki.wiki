Vec<T>, also known as a vector allows you to store more than one value in a single data structure that puts all the values next to each other in memory. Vectors can only store values of the same type.

To create a new empty vector, we call the Vec::new function:
```
let v: Vec<i32> = Vec::new();
```

More often, you’ll create a Vec<T> with initial values and Rust will infer the type of value you want to store, so you rarely need to do this type annotation. Rust conveniently provides the vec! macro, which will create a new vector that holds the values you give it.

```
let v = vec![1, 2, 3];
```

Because we’ve given initial i32 values, Rust can infer that the type of v is Vec<i32>, and the type annotation isn’t necessary. Next, we’ll look at how to modify a vector.

To create a vector and then add elements to it, we can use the push method:
```
    let mut v = Vec::new();

    v.push(5);
```

As with any variable, if we want to be able to change its value, we need to make it mutable using the mut keyword.

There are two ways to reference a value stored in a vector: via indexing or by using the get method.

```
let v = vec![1, 2, 3, 4, 5];

let third: &i32 = &v[2];
println!("The third element is {third}");

let third: Option<&i32> = v.get(2);
match third {
    Some(third) => println!("The third element is {third}"),
    None => println!("There is no third element."),
}
```

Note a few details here. We use the index value of 2 to get the third element because vectors are indexed by number, starting at zero. Using & and [] gives us a reference to the element at the index value. When we use the get method with the index passed as an argument, we get an Option<&T> that we can use with match.

Rust provides these two ways to reference an element so you can choose how the program behaves when you try to use an index value outside the range of existing elements. 

Recall the rule that states you can’t have mutable and immutable references in the same scope. That rule applies in Listing below, where we hold an immutable reference to the first element in a vector and try to add an element to the end. This program won’t work if we also try to refer to that element later in the function.

```
    let mut v = vec![1, 2, 3, 4, 5];

    let first = &v[0]; // immutable borrow occurs here

    v.push(6); // mutable borrows occurs here - error: cannot borrow as mutable because also borrowed as immutable

    println!("The first element is: {first}"); // immutable borrows occurs here
```

This error is due to the way vectors work: because vectors put the values next to each other in memory, adding a new element onto the end of the vector might require allocating new memory and copying the old elements to the new space, if there isn’t enough room to put all the elements next to each other where the vector is currently stored. In that case, the reference to the first element would be pointing to deallocated memory. The borrowing rules prevent programs from ending up in that situation.

To access each element in a vector in turn, we would iterate through all of the elements rather than use indices to access one at a time. 
```
    let v = vec![100, 32, 57];
    for n_ref in &v {
        // n_ref has type &i32
        let n_plus_one: i32 = *n_ref + 1;
        println!("{n_plus_one}");
    }
```

We can also iterate over mutable references to each element in a mutable vector in order to make changes to all the elements.
```
    let mut v = vec![100, 32, 57];
    for n_ref in &mut v {
        // n_ref has type &mut i32
        *n_ref += 50;
    }
```

To change the value that the mutable reference refers to, we again use the * dereference operator to get to the value in n_ref before we can use the += operator.