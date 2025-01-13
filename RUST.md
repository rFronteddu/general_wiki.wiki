# Rust


Rust brings contemporary developer tools to the systems programming world:

* **Cargo** is Rust’s build system and package manager. Cargo handles a lot of tasks for you, such as building your code, downloading the libraries your code depends on, and building those libraries. (We call the libraries that your code needs dependencies.) Cargo, the included dependency manager and build tool, makes adding, compiling, and managing dependencies painless and consistent across the Rust ecosystem.
* The **Rustfmt formatting tool** ensures a consistent coding style across developers.
The rust-analyzer powers Integrated Development Environment (IDE) integration for code completion and inline error messages.
* Rust files always end with the .rs extension. If you’re using more than one word in your filename, the convention is to use an underscore to separate them. For example, use hello_world.rs rather than helloworld.rs.
* In Rust, packages of code are referred to as **crates.**. 
* Cargo expects your source files to live inside the src directory. The top-level project directory is just for README files, license information, configuration files, and anything else not related to your code. Using Cargo helps you organize your projects. There’s a place for everything, and everything is in its place.

This command will create an executable in target/release instead of target/debug. The optimizations make your Rust code run faster, but turning them on lengthens the time it takes for your program to compile.

## General Concepts
### Constants
Like **immutable variables**, **constants** are values that are bound to a name and are not allowed to change, but there are a few differences between constants and variables. 
* First, you aren’t allowed to use mut with constants. Constants aren’t just immutable by default—they’re always immutable. You declare constants using the const keyword instead of the let keyword, and the type of the value must be annotated. 
* Constants can be used in the global scope, and let can only be used in a function. 
* The last difference is that constants may be set only to a constant expression, not the result of a value that could only be computed at runtime. 

Rust’s naming convention for constants is to use all uppercase with underscores between words.

### Shadowing
* Shadowing is different from marking a variable as mut because we’ll get a compile-time error if we accidentally try to reassign to this variable without using the let keyword. By using let, we can perform a few transformations on a value but have the variable be immutable after those transformations have been completed.
* The other difference between mut and shadowing is that because we’re effectively creating a new variable when we use the let keyword again, **we can change the type of the value but reuse the same name**.

### Data Types
Keep in mind that Rust is a statically typed language, which means that it must know the types of all variables at compile time. The compiler can usually infer what type we want to use based on the value and how we use it. In cases when many types are possible we must add a type annotation, like this:

```
let guess: u32 = "42".parse().expect("Not a number!");
```

A scalar type represents a single value. Rust has four primary scalar types: integers, floating-point numbers, Booleans, and characters. Signed numbers are stored using two’s complement.

![image](https://github.com/user-attachments/assets/832398a6-1dac-46ca-bc1a-c9e22ca4c7e6)

The primary situation in which you’d use isize or usize is when indexing some sort of collection. isize and usize types depend on the architecture of the computer your program is running on, which is denoted in the table as “arch”: 64 bits if you’re on a 64-bit architecture and 32 bits if you’re on a 32-bit architecture.

when you’re compiling in release mode with the --release flag, Rust does not include checks for integer overflow that cause panics. Instead, if overflow occurs, Rust performs two’s complement wrapping. In short, values greater than the maximum value the type can hold “wrap around” to the minimum of the values the type can hold. In the case of a u8, the value 256 becomes 0, the value 257 becomes 1, and so on. The program won’t panic, but the variable will have a value that probably isn’t what you were expecting it to have. Relying on integer overflow’s wrapping behavior is considered an error.

To explicitly handle the possibility of overflow, you can use these families of methods provided by the standard library for primitive numeric types:
* Wrap in all modes with the wrapping_* methods, such as wrapping_add.
* Return the None value if there is overflow with the checked_* methods.
* Return the value and a boolean indicating whether there was overflow with the overflowing_* methods.
* Saturate at the value’s minimum or maximum values with the saturating_* methods.

Rust also has two primitive types for floating-point numbers, which are numbers with decimal points. Rust’s floating-point types are f32 and f64, which are 32 bits and 64 bits in size, respectively. The default type is f64 because on modern CPUs, it’s roughly the same speed as f32 but is capable of more precision. All floating-point types are signed. Floating-point numbers are represented according to the IEEE-754 standard. The f32 type is a single-precision float, and f64 has double precision.

Rust supports the basic mathematical operations you’d expect for all the number types: addition, subtraction, multiplication, division, and remainder. Integer division truncates toward zero to the nearest integer. 

As in most other programming languages, a Boolean type in Rust has two possible values: true and false. Booleans are one byte in size. The Boolean type in Rust is specified using bool.

Rust’s char type is the language’s most primitive alphabetic type. 

Note that we specify char literals with single quotes, as opposed to string literals, which use double quotes. Rust’s char type is four bytes in size and represents a Unicode Scalar Value, which means it can represent a lot more than just ASCII. Accented letters; Chinese, Japanese, and Korean characters; emoji; and zero-width spaces are all valid char values in Rust. Unicode Scalar Values range from U+0000 to U+D7FF and U+E000 to U+10FFFF inclusive. However, a “character” isn’t really a concept in Unicode, so your human intuition for what a “character” is may not match up with what a char is in Rust.

Compound types can group multiple values into one type. Rust has two primitive compound types: tuples and arrays.

A tuple is a general way of grouping together a number of values with a variety of types into one compound type. Tuples have a fixed length: once declared, they cannot grow or shrink in size.

We create a tuple by writing a comma-separated list of values inside parentheses. Each position in the tuple has a type, and the types of the different values in the tuple don’t have to be the same. We’ve added optional type annotations in this example:

```
fn main() {
    let tup: (i32, f64, u8) = (500, 6.4, 1);
}
```

The variable tup binds to the entire tuple because a tuple is considered a single compound element. To get the individual values out of a tuple, we can use pattern matching to destructure a tuple value, like this:

```
fn main() {
    let tup = (500, 6.4, 1);

    let (x, y, z) = tup;

    println!("The value of y is: {y}");
}
```

This is called destructuring because it breaks the single tuple into three parts. We can also access a tuple element directly by using a period (.) followed by the index of the value we want to access

```
fn main() {
    let x: (i32, f64, u8) = (500, 6.4, 1);

    let five_hundred = x.0;

    let six_point_four = x.1;

    let one = x.2;
}
```

The tuple without any values has a special name, unit. This value and its corresponding type are both written () and represent an empty value or an empty return type. Expressions implicitly return the unit value if they don’t return any other value.

Additionally, we can modify individual elements of a mutable tuple. For example:

```
fn main() {
    let mut x: (i32, i32) = (1, 2);
    x.0 = 0;
    x.1 += 5;
}
```

Another way to have a collection of multiple values is with an array. Unlike a tuple, every element of an array must have the same type. Unlike arrays in some other languages, arrays in Rust have a fixed length.

We write the values in an array as a comma-separated list inside square brackets:

```
fn main() {
    let a = [1, 2, 3, 4, 5];
}
```

Arrays are useful when you want your data allocated on the stack rather than the heap or when you want to ensure you always have a fixed number of elements. An array isn’t as flexible as the vector type, though. A vector is a similar collection type provided by the standard library that is allowed to grow or shrink in size.

You write an array’s type using square brackets with the type of each element, a semicolon, and then the number of elements in the array, like so:
```
let a: [i32; 5] = [1, 2, 3, 4, 5];
```

Here, i32 is the type of each element. After the semicolon, the number 5 indicates the array contains five elements.

You can also initialize an array to contain the same value for each element by specifying the initial value, followed by a semicolon, and then the length of the array in square brackets, as shown here:
```
let a = [3; 5];
```
The array named a will contain 5 elements that will all be set to the value 3 initially. This is the same as writing let a = [3, 3, 3, 3, 3]; but in a more concise way.

When you attempt to access an element using indexing, Rust will check that the index you’ve specified is less than the array length. If the index is greater than or equal to the length, Rust will panic. This check has to happen at runtime, especially in this case, because the compiler can’t possibly know what value a user will enter when they run the code later.

This is an example of Rust’s memory safety principles in action. In many low-level languages, this kind of check is not done, and when you provide an incorrect index, invalid memory can be accessed. Rust protects you against this kind of error by immediately exiting instead of allowing the memory access and continuing.

### Functions
The fn keyword, which allows you to declare new functions. Rust code uses snake case as the conventional style for function and variable names, in which all letters are lowercase and underscores separate words. Rust doesn’t care where you define your functions, only that they’re defined somewhere in a scope that can be seen by the caller. When a function has parameters, you can provide it with concrete values for those parameters. Technically, the concrete values are called arguments, but in casual conversation, people tend to use the words parameter and argument interchangeably for either the variables in a function’s definition or the concrete values passed in when you call a function. In function signatures, you must declare the type of each parameter. When defining multiple parameters, separate the parameter declarations with commas.

```
fn another_function(x: i32) {
    println!("The value of x is: {x}");
}
```

Function bodies are made up of a series of statements optionally ending in an expression. Because Rust is an expression-based language, this is an important distinction to understand. 

* **Statements** are instructions that perform some action and do not return a value.
* **Expressions** evaluate to a resultant value.

Statements do not return values. Therefore, you can’t assign a let statement to another variable, as the following code tries to do; you’ll get an error. This is different from what happens in other languages, such as C and Ruby, where the assignment returns the value of the assignment. In those languages, you can write x = y = 6 and have both x and y have the value 6; that is not the case in Rust.

```
fn main() {
    let y = {
        let x = 3;
        x + 1
    };

    println!("The value of y is: {y}");
}
```
This expression:
```
{
    let x = 3;
    x + 1
}
```
is a block that, in this case, evaluates to 4. That value gets bound to y as part of the let statement. Note that the x + 1 line doesn’t have a semicolon at the end. Expressions do not include ending semicolons. If you add a semicolon to the end of an expression, you turn it into a statement, and it will then not return a value.

Functions can return values to the code that calls them. We don’t name return values, but we must declare their type after an arrow (->). In Rust, the return value of the function is synonymous with the value of the final expression in the block of the body of a function. You can return early from a function by using the return keyword and specifying a value, but most functions return the last expression implicitly.

```
fn five() -> i32 {
    5
}

fn main() {
    let x = five();

    println!("The value of x is: {x}");
}
```
There are two important bits: first, the line let x = five(); shows that we’re using the return value of a function to initialize a variable. Second, the five function has no parameters and defines the type of the return value. The body of the function is a lonely 5 with no semicolon because it’s an expression whose value we want to return.

### Flow Control

All if expressions start with the keyword if, followed by a condition. Blocks of code associated with the conditions in if expressions are sometimes called arms, just like the arms in match expressions. Optionally, we can also include an else expression, which we chose to do here, to give the program an alternative block of code to execute should the condition evaluate to false. It’s also worth noting that the condition in this code must be a bool. Using too many else if expressions can clutter your code, so if you have more than one, you might want to refactor your code using a match for example.

```
fn main() {
    let number = 3;

    if number < 5 {
        println!("condition was true");
    } else {
        println!("condition was false");
    }
}
```

Because if is an expression, we can use it on the right side of a let statement to assign the outcome to a variable. If the types are mismatched we’ll get an error.

```
fn main() {
    let condition = true;
    let number = if condition { 5 } else { 6 };

    println!("The value of number is: {number}");
}
```

Rust has three kinds of loops: loop, while, and for. The loop keyword tells Rust to execute a block of code over and over again forever or until you explicitly tell it to stop.

You might also need to pass the result of that operation out of the loop to the rest of your code. To do this, you can add the value you want returned after the break expression you use to stop the loop; that value will be returned out of the loop so you can use it, as shown here:

```
fn main() {
    let mut counter = 0;

    let result = loop {
        counter += 1;

        if counter == 10 {
            break counter * 2;
        }
    };

    println!("The result is {result}");
}
```

If you have loops within loops, break and continue apply to the innermost loop at that point. You can optionally specify a loop label on a loop that you can then use with break or continue to specify that those keywords apply to the labeled loop instead of the innermost loop. Loop labels must begin with a single quote. Here’s an example with two nested loops:

```
fn main() {
    let mut count = 0;
    'counting_up: loop {
        println!("count = {count}");
        let mut remaining = 10;

        loop {
            println!("remaining = {remaining}");
            if remaining == 9 {
                break;
            }
            if count == 2 {
                break 'counting_up;
            }
            remaining -= 1;
        }

        count += 1;
    }
    println!("End count = {count}");
}
```

While:
```
fn main() {
    let mut number = 3;

    while number != 0 {
        println!("{number}!");

        number -= 1;
    }

    println!("LIFTOFF!!!");
}
```

You can use a for loop and execute some code for each item in a collection:
```
fn main() {
    let a = [10, 20, 30, 40, 50];

    for element in a {
        println!("the value is: {element}");
    }
}
```

Here’s what the countdown would look like using a for loop and another method we’ve not yet talked about, rev, to reverse the range:
```
fn main() {
    for number in (1..4).rev() {
        println!("{number}!");
    }
    println!("LIFTOFF!!!");
}
```

### Ownership

Rust’s goal is to compile programs into efficient binaries that require as few runtime checks as possible. Therefore Rust does not check at runtime whether a variable is defined before being used. Instead, Rust checks at compile-time. A foundational goal of Rust is to ensure that your programs never have undefined behavior. A secondary goal of Rust is to prevent undefined behavior at compile-time instead of run-time. Rust provides a particular way to think about memory. Ownership is a discipline for safely using memory within that way of thinking.

* **Variables live in frames**. A frame is a mapping from variables to values within a single scope, such as a function. 
* **Frames are organized into a stack** of currently-called-functions. 
* After a function returns, Rust deallocates the function’s frame. (Deallocation is also called freeing or dropping, and we use those terms interchangeably.) This sequence of frames is called a stack because the most recent frame added is always the next frame freed.

To transfer access to data without copying it, Rust uses pointers. 
* **A pointer is a value that describes a location in memory**. The value that a pointer points-to is called its pointee. One common way to make a pointer is to allocate memory in the heap. The heap is a separate region of memory where data can live indefinitely. Heap data is not tied to a specific stack frame. Rust provides a construct called Box for putting data on the heap.

Stack frames are automatically managed by Rust. When a function is called, Rust allocates a stack frame for the called function. When the call ends, Rust deallocates the stack frame.

Heap data is allocated when calling Box::new(..). Rust does not allow programs to manually deallocate memory. Instead, Rust automatically frees a box’s heap memory. 

**When a is bound to Box::new([0; 1_000_000])**, we say that **a owns the box**. The statement let b = a moves ownership of the box from a to b. Given these concepts, Rust’s policy for freeing boxes is more accurately described as:
* **Box deallocation principle:** If a variable owns a box, when Rust deallocates the variable’s frame, then Rust deallocates the box’s heap memory. 

Boxes are used by Rust data structures. If you move a variable, Rust will stop you from using that variable later. More generally, the compiler will enforce this principle:
* **Moved heap data principle**: if a variable x moves ownership of heap data to another variable y, then x cannot be used after the move. One way to avoid moving data is to clone it using the .clone() method.

Ownership is primarily a discipline of heap management:
* All heap data must be owned by exactly one variable.
* Rust deallocates heap data once its owner goes out of scope.
* Ownership can be transferred by **moves**, which **happen on assignments and function calls**.
* Heap data can only be accessed through its current owner, not a previous owner.

### References
Ownership, boxes, and moves provide a foundation for safely programming with the heap. However, move-only APIs can be inconvenient to use. The expression &m1 uses the ampersand operator to create a reference to (or “borrow”) m1. The type of the greet parameter g1 is changed to &String, meaning “a reference to a String”.

**References are non-owning pointers***, because they do not own the data they point to. The underlying mechanism is the dereference operator, written with an asterisk (*). You probably won’t see the dereference operator very often when you read Rust code. Rust implicitly inserts dereferences and references in certain cases, such as calling a method with the dot operator.

For example, this program shows two equivalent ways of calling the i32::abs and str::len (string length) functions:

```
let x: Box<i32> = Box::new(-1);

let x_abs1 = i32::abs(*x); // explicit dereference
let x_abs2 = x.abs();      // implicit dereference
assert_eq!(x_abs1, x_abs2);

let r: &Box<i32> = &x;
let r_abs1 = i32::abs(**r); // explicit dereference (twice)
let r_abs2 = r.abs();       // implicit dereference (twice)
assert_eq!(r_abs1, r_abs2);

let s = String::from("Hello");
let s_len1 = str::len(&s); // explicit reference
let s_len2 = s.len();      // implicit reference
assert_eq!(s_len1, s_len2);
```

Pointers are a powerful and dangerous feature because they enable aliasing. Aliasing is accessing the same data through different variables.
But combined with mutation, we have a recipe for **disaster**. One variable can “pull the rug out” from another variable in many ways, for example:
* By deallocating the aliased data, leaving the other variable to point to deallocated memory.
* By mutating the aliased data, invalidating runtime properties expected by the other variable.
* By concurrently mutating the aliased data, causing a data race with nondeterministic behavior for the other variable.

Rust follows a basic principle: 
* **Pointer Safety Principle:** data should never be aliased and mutated at the same time. Data can be aliased. Data can be mutated. But data cannot be both aliased and mutated. 

For example, Rust enforces this principle for boxes (owned pointers) by disallowing aliasing. Assigning a box from one variable to another will move ownership, invalidating the previous variable. Owned data can only be accessed through the owner — no aliases.

However, because references are non-owning pointers, they need different rules than boxes to ensure the Pointer Safety Principle. By design, references are meant to temporarily create aliases. Rust ensures the safety of references through the borrow checker.

The core idea behind the borrow checker is that variables have three kinds of permissions on their data:
* Read (R): data can be copied to another location.
* Write (W): data can be mutated.
* Own (O): data can be moved or dropped.

These permissions don’t exist at runtime, only within the compiler. They describe how the compiler “thinks” about your program before the program is executed.

* **By default, a variable has read/own permissions (RO) on its data**. **If** a variable is **annotated with let mut**, then it **also** has the **write permission** (W). The key idea is that **references can temporarily remove these permissions**.
* The goal of these permissions is to ensure that data cannot be mutated if it is aliased. Creating a reference to data (“borrowing” it) causes that data to be temporarily read-only until the reference is no longer in use.
* Rust uses these permissions in its borrow checker. The borrow checker looks for potentially unsafe operations involving references. 
* The references we have seen so far are read-only immutable references (also called shared references). Immutable references permit aliasing but disallow mutation. However, it is also useful to temporarily provide mutable access to data without moving it.

```
let mut v: Vec<i32> = vec![1, 2, 3];     //  v     +R +W +O
let num: &i32 = &v[2];                   //  v      R -W -O
                                         //  num   +R  - +O
                                         // *num   +R  -  -

println!("Third element is {}", *num);   //  v      R +W +O
                                         //  num   -R  - -O
                                         // *num   -R  -  -



v.push(4);                               //  v     -R -W -O
```

First, why do you see both num and *num? **Because accessing data through a reference is not the same as manipulating the reference itself**. For example, note that we can assign a different reference to x_ref but we cannot mutate the data it points.

```
let x = 0;            //  x       +R   - +O
let mut x_ref = &x;   //  x        R   - -O
                      //  x_ref   +R  +W +O
                      // *x_ref   +R   -  -

```

More generally, **permissions are defined on places and not just variables**. 
A place is anything you can put on the left-hand side of an assignment. 

Places include:
* Variables, like a.
* Dereferences of places, like *a.
* Array accesses of places, like a[0].
* Fields of places, like a.0 for tuples or a.field for structs (discussed next chapter).
* Any combination of the above, like *((*a)[0].1).

Second, why do places lose permissions when they become unused? Because **some permissions are mutually exclusive**. If you write num = &v[2], then v cannot be mutated or dropped while num is in use. But that doesn’t mean it’s invalid to use num again.


Recall the Pointer Safety Principle: data should not be aliased and mutated. The goal of these permissions is to ensure that data cannot be mutated if it is aliased. Creating a reference to data (“borrowing” it) causes that data to be temporarily read-only until the reference is no longer in use.

Rust uses these permissions in its borrow checker. The borrow checker looks for potentially unsafe operations involving references.

```
let mut v: Vec<i32> = vec![1, 2, 3]; //  v       +R +W +O
let num: &i32 = &v[2];               //  v        R -W -O
                                     //  num     +R  - +O
                                     // *num     +R  -  -

v.push(4); // the mutating operation v.push(4) requires that v is readable and writable. However v does not have
           // write permission (it is borrowed by num). Trying to compile would result in cannot borrow v as mutable
           // because it is also borrowed as immutable. The underlying issue is that num could be invalidated by push.
println!("Third element is {}", *num);
```

Mutable References Provide Unique and Non-Owning Access to Data. The references we have seen so far are read-only immutable references (also called shared references). Immutable references permit aliasing but disallow mutation. The mechanism for temporarily provide mutable access to data without moving is called mutable references (also called unique references). 

```
let mut v: Vec<i32> = vec![1, 2, 3]; //  v   +R +W +O
let num: &mut i32 = &mut v[2];       //  v   -R -W -O
                                     //  num +R  - +O                   
                                     // *num +R +W  -  
*num += 1; // requires R and W

println!("Third element is {}", *num); //  v   +R +W +O
                                       //  num -R  - -O                   
                                       // *num -R -W  -  
// after the previous statement only v permissions are still required.

println!("Vector is now {:?}", v);  //  v   -R -W -O
// after the previous statement v permissions are no longer required.
```
A mutable reference is created with the &mut operator. The type of num is written as &mut i32. Compared to immutable references, you can see two important differences in the permissions:
* When num was an immutable reference, v still had the R permission. Now that num is a mutable reference, v has lost all permissions while num is in use.
* When num was an immutable reference, the place *num only had the R permission. Now that num is a mutable reference, *num has also gained the W permission.

The first observation is what makes mutable references safe. **Mutable references allow mutation but prevent aliasing**. The borrowed place v becomes temporarily unusable, so effectively not an alias.

The second observation is what makes mutable references useful. v[2] can be mutated through *num. For example, *num += 1 mutates v[2]. Note that *num has the W permission, but num does not. num refers to the mutable reference itself, e.g. num cannot be reassigned to a different mutable reference.

Mutable references can also be temporarily “downgraded” to read-only references.

```
let mut v: Vec<i32> = vec![1, 2, 3]; //  v   +R +W +O

let num: &mut i32 = &mut v[2];       //  v   -R -W  -O
                                     // *num +R +W   -                   
                                     //  num +R  -  +O
  
let num2: &i32 = &*num;              // *num   R -W   -
                                     // *num2 +R  -   -                   
                                     //  num   R  -  -O
                                     //  num2 +R  -  +O

println!("{} {}", *num, *num2); 
// after the previous statement no permission is necessary
```

In this program, the borrow &*num removes the W permission from *num but not the R permission, so println!(..) can read both *num and *num2.

**Permission are returned at the end of a reference's lifetime**. We said above that a reference changes permissions while it is “in use”. The phrase “in use” is describing a reference’s lifetime, or the range of code spanning from its birth (where the reference is created) to its death (the last time(s) the reference is used). In the previous examples, a lifetime has been a contiguous region of code. However, once we introduce control flow, this is not necessarily the case.

As a part of the Pointer Safety Principle, the borrow checker enforces that **data must outlive any references to it**. Rust enforces this property in two ways. The first way deals with references that are created and dropped within the scope of a single function. Since Rust knows how long references live, it can check from mismatches in permissions. When references are either input to a function, or output from a function Rust needs a different enforcement mechanism, **the flow permission F**. The F permission is expected whenever an expression uses an input reference or returns an output reference. Unlike the RWO permissions, F does not change throughout the body of a function. A reference has the F permission if it’s allowed to be used (that is, to flow) in a particular expression. For example, let’s say we change first to a new function first_or that includes a default parameter:

```
fn first_or(strings: &Vec<String>, default: &String) -> &String {
    if strings.len() > 0 { // .len requires R F
        &strings[0] // requires R F
    } else {
        default // requires R F
    }
}
```

This function no longer compiles (expected named lifetime parameter error), because the expressions &strings[0] and default lack the necessary F permission to be returned. The message “missing lifetime specifier” is a bit mysterious, but the help message provides some useful context. If Rust just looks at the function signature, it doesn’t know whether the output &String is a reference to either strings or default.

If Rust didn't check this the following could cause undefined behavior:
```
fn main() {
    let strings = vec![];
    let default = String::from("default");
    let s = first_or(&strings, &default);
    drop(default);
    println!("{}", s); // unsafe, first_or allows default to flow into s but default was dropped. Rust would only
                       // allow this to compile if it was sure default could not flow into the return value.
}
```

To specify whether default can be returned, Rust provides a mechanism called **lifetime parameters**. For now, it’s enough to know that: (1) input/output references are treated differently than references within a function body, and (2) Rust uses a different mechanism, the F permission, to check the safety of those references. The flow permission also comes into place if you try to borrow a variable from the stack at the end of a function, that reference would be invalidated at the end of the function so Rust rejects that code with missing lifetime specifier error. 

Summarizing:
* References provide the ability to read and write data without consuming ownership of it. References are created with borrows (& and &mut) and used with dereferences (*), often implicitly.

However, references can be easily misused. Rust’s borrow checker enforces a system of permissions that ensures references are used safely:
* All variables can read, own, and (optionally) write their data.
* Creating a reference will transfer permissions from the borrowed place to the reference.
* Permissions are returned once the reference’s lifetime has ended.
* Data must outlive all references that point to it.

## Tidbits

* Creating a new project with cargo:
```
cargo new hello_cargo
cd hello_cargo
```

* Building with cargo
```
cargo build
```

This command creates an executable file in target/debug/hello_cargo (or target\debug\hello_cargo.exe on Windows) rather than in your current directory. Because the default build is a debug build, Cargo puts the binary in a directory named debug.

Running cargo build for the first time also causes Cargo to create a new file at the top level: Cargo.lock. This file keeps track of the exact versions of dependencies in your project. This project doesn’t have dependencies, so the file is a bit sparse. You won’t ever need to change this file manually; Cargo manages its contents for you.

Use --release to build with optimizations

```
cargo build --release
```

This command will create an executable in target/release instead of target/debug. The optimizations make your Rust code run faster, but turning them on lengthens the time it takes for your program to compile.


* Compile and run in one command
```
cargo run
```

* Check code without building executable
```
cargo check
```

* Mutable/Immutable variables
```
let apples = 5; // immutable
let mut bananas = 5; // mutable
```

* Mutable string
```
let mut guess = String::new();
``` 

The :: syntax in the ::new line indicates that new is an associated function of the String type. An associated function is a function that’s implemented on a type, in this case String. This new function creates a new, empty string. You’ll find a new function on many types because it’s a common name for a function that makes a new value of some kind.

* Updating TOML
```
cargo update
```

When you do want to update a crate, Cargo provides the command update, which will ignore the Cargo.lock file and figure out all the latest versions that fit your specifications in Cargo.toml. Cargo will then write those versions to the Cargo.lock file. 

## Managing Code
Managing Code in Rust: Summary
Rust's module system helps organize and manage code, determining scope, privacy, and naming conventions. The main elements include packages, crates, modules, and paths:

### Packages
* Bundles one or more crates with functionality.
* Contains a Cargo.toml file to manage builds.
* Created using cargo new <project-name>.

### Crates
* Smallest unit compiled by Rust, producing a library or executable.
* Binary crates:
  * Have a main function and compile to executables (e.g., command-line tools).
* Library crates:
  * Define reusable functionality and don’t include a main function.
* Crates can include modules and submodules.

### Modules
* Organize code hierarchically within crates.
* Defined with the mod keyword, e.g., mod garden.
* Can contain items like structs, enums, traits, functions, and constants.
* Control privacy:
  * Default is private (internal use only).
  * Use pub to make modules or items public.
* Declared inline, in files (e.g., src/garden.rs), or nested under directories.


### Paths
* Used to access module contents:
  * Absolute paths start from the crate root, e.g., crate::module::item.
  * Relative paths start from the current module, using self, super, or an identifier.
* Privacy restricts item access based on location in the module tree.

### Key Module Features
* Declaring Submodules: Modules can have submodules declared inline or in separate files.
* use Keyword: Creates shortcuts to reduce repetition for long paths. Supports aliases with as.
* Re-exporting: Combine pub with use to make imported items accessible to external code.
* Glob Imports: Use * to bring all public items into scope.

### Packages with Both Binary and Library Crates
* Use src/main.rs for the binary crate and src/lib.rs for the library crate.
* Best practice: keep minimal code in the binary crate, delegating functionality to the library crate to enable reuse.

### File Organization
* Modules don’t compile individually; only crates are compiled.
* Rust expects files and directories to mirror the module tree.
* mod declarations are not like "includes" in other languages; they define the structure for the compiler to follow.