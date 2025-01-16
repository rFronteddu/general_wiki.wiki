# Rust
* [Ownership](https://github.com/rFronteddu/general_wiki/wiki/Rust-Ownership)
* [Slices](https://github.com/rFronteddu/general_wiki/wiki/Rust-Slice-Type)
* [Data Types](https://github.com/rFronteddu/general_wiki/wiki/Rust-Data-Types)

* **Cargo** is Rust’s build system and package manager.
* The **Rustfmt formatting tool** ensures a consistent coding style across developers.
* The **rust-analyzer** powers IDE integration for code completion and inline error messages.
* If you’re using more than one word in your filename, use an underscore to separate them.
* In Rust, packages of code are referred to as **crates.**. 
* Cargo expects source files to live inside the src directory. 
* The top-level project directory is just for README files, license information, configuration files, and anything else not related to your code.

## General Concepts
### Constants
* Like **immutable variables**, **constants** are values that are bound to a name and are not allowed to change, but there are a few differences between constants and variables. 
* You aren’t allowed to use mut with constants. Constants aren’t just immutable by default—they’re always immutable. You declare constants using the const keyword instead of the let keyword, and the type of the value must be annotated. 
* Constants can be used in the global scope while let can only be used in a function. 
* Constants may be set only to a constant expression, not the result of a value that could only be computed at runtime. 
* Rust’s naming convention for constants is to use all uppercase with underscores between words.

### Shadowing
* Shadowing is commonly used to **change the type of the value but reuse the same name** (for example from mutable to immutable).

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