In Kotlin:
* fun is used to declare a function
* The main() function is where your program starts from
* The body of a function is written within curly braces {}
* println() and print() functions print their arguments to standard output

```
fun main() {
    println("Hello, world!")
    // Hello, world!
}
```

You can declare:
* **Read-only** variables with val
* **Mutable** variables with var

You can use **template expressions** to access data stored in variables and other objects, and convert them into strings. A string value is a sequence of characters in double quotes ". Template expressions always start with a dollar sign $.

To evaluate a piece of code in a template expression, place the code within curly braces {} after the dollar sign $.

```
println("There are $customers customers")
// There are 10 customers

println("There are ${customers + 1} customers")
// There are 11 customers
```

You can use templates both in multiline and escaped strings. However, multiline strings don't support backslash escaping. To insert the dollar sign $ in a multiline string before any symbol allowed at the beginning of an identifier, use the following syntax:
```
val price = """
${'$'}_9.99
"""
```

To avoid ${'$'} sequences in strings, you can use the Experimental multi-dollar string interpolation feature:
```
val KClass<*>.jsonSchema : String
    get() = $$"""
    {
      "$schema": "https://json-schema.org/draft/2020-12/schema",
      "$id": "https://example.com/product.schema.json",
      "$dynamicAnchor": "meta",
      "title": "$${simpleName ?: qualifiedName ?: "unknown"}",
      "type": "object"
    }
    """
```

## When﻿
Use when when you have a conditional expression with multiple branches.

To use when:

* Place the value you want to evaluate within parentheses ().

* Place the branches within curly braces {}.
* Use -> in each branch to separate each check from the action to take if the check is successful.

* when can be used either as a statement or as an expression. A statement doesn't return anything but performs actions instead.

For example the following print "Greeting"

```
val obj = "Hello"
when (obj) {
    // Checks whether obj equals to "1"
    "1" -> println("One")
    // Checks whether obj equals to "Hello"
    "Hello" -> println("Greeting")
    // Default statement
    else -> println("Unknown")     
}
```

Note that all branch conditions are checked sequentially until one of them is satisfied. So only the first suitable branch is executed.


An expression returns a value that can be used later in your code.

Here is an example of using when as an expression. The when expression is assigned immediately to a variable which is later used with the println() function:

​```
val obj = "Hello"    
val result = when (obj) {
    // If obj equals "1", sets result to "one"
    "1" -> "One"
    // If obj equals "Hello", sets result to "Greeting"
    "Hello" -> "Greeting"
    // Sets result to "Unknown" if no previous condition is satisfied
    else -> "Unknown"
}
println(result)
// Greeting
```

when can also be used without a subject.

This example uses a when expression without a subject to check a chain of Boolean expressions:

```
fun main() {
    val trafficLightState = "Red" // This can be "Green", "Yellow", or "Red"
​
    val trafficAction = when {
        trafficLightState == "Green" -> "Go"
        trafficLightState == "Yellow" -> "Slow down"
        trafficLightState == "Red" -> "Stop"
        else -> "Malfunction"
    }
​
    println(trafficAction)
    // Stop
}
```

However, you can have the same code but with trafficLightState as the subject:

```
fun main() {
    val trafficLightState = "Red" // This can be "Green", "Yellow", or "Red"
​
    val trafficAction = when (trafficLightState) {
        "Green" -> "Go"
        "Yellow" -> "Slow down"
        "Red" -> "Stop"
        else -> "Malfunction"
    }
​
    println(trafficAction)  
    // Stop
}
```

Using when with a subject makes your code easier to read and maintain. When you use a subject with a when expression, it also helps Kotlin check that all possible cases are covered. Otherwise, if you don't use a subject with a when expression, you need to provide an else branch.## Ranges﻿
* To create a range in Kotlin is to use the .. operator. For example, 1..4 is equivalent to 1, 2, 3, 4.
* To declare a range that doesn't include the end value, use the ..< operator. For example, 1..<4 is equivalent to 1, 2, 3.
* To declare a range in reverse order, use downTo. For example, 4 downTo 1 is equivalent to 4, 3, 2, 1.
* To declare a range that increments in a step that isn't 1, use step and your desired increment value. For example, 1..5 step 2 is equivalent to 1, 3, 5.

You can also do the same with Char ranges:
* 'a'..'d' is equivalent to 'a', 'b', 'c', 'd'
* 'z' downTo 's' step 2 is equivalent to 'z', 'x', 'v', 't'

## Single-expression functions﻿
To make your code more concise, you can use single-expression functions. For example, the sum() function can be shortened:
```
fun sum(x: Int, y: Int): Int {
    return x + y
}
​
fun main() {
    println(sum(1, 2))
    // 3
}
```

Can become: 

```
fun sum(x: Int, y: Int) = x + y
​
fun main() {
    println(sum(1, 2))
    // 3
}
```

## Lambda expressions﻿
Kotlin allows you to write even more concise code for functions by using lambda expressions.

For example, the following uppercaseString() function:

fun uppercaseString(text: String): String {
    return text.uppercase()
}

fun main() {
    println(uppercaseString("hello"))
    // HELLO
}
```
Can also be written as a lambda expression:

```
fun main() {
    val upperCaseString = { text: String -> text.uppercase() }
    println(upperCaseString("hello"))
    // HELLO
}
```

Lambda expressions are written within curly braces {}.

Within the lambda expression, you write:
* The parameters followed by an ->.
* The function body after the ->.


If you declare a lambda without parameters, then there is no need to use ->. For example:
```
{ println("Log message") }
```

## Function types﻿
Functions themselves also have a type. Kotlin's type inference can infer a function's type from the parameter type. But there may be times when you need to explicitly specify the function type. The compiler needs the function type so that it knows what is and isn't allowed for that function.

The syntax for a function type has:
* Each parameter's type written within parentheses () and separated by commas ,.
* The return type written after ->.
* For example: (String) -> String or (Int, Int) -> Int.

This is what a lambda expression looks like if a function type for upperCaseString() is defined:

```
val upperCaseString: (String) -> String = { text -> text.uppercase() }

fun main() {
    println(upperCaseString("hello"))
    // HELLO
}
```

If your lambda expression has no parameters then the parentheses () are left empty. For example: () -> Unit

You must declare parameter and return types either in the lambda expression or as a function type. Otherwise, the compiler won't be able to know what type your lambda expression is.

For example, the following won't work:

```
val upperCaseString = { str -> str.uppercase() }
```

Invoke separately﻿
Lambda expressions can be invoked on their own by adding parenthesis

```
println({ text: String -> text.uppercase() }("hello"))
// HELLO
```

## Trailing lambdas﻿
As you have already seen, if a lambda expression is the only function parameter, you can drop the function parentheses (). If a lambda expression is passed as the last parameter of a function, then the expression can be written outside the function parentheses (). In both cases, this syntax is called a trailing lambda.

For example, the .fold() function accepts an initial value and an operation:
```
// The initial value is zero. 
// The operation sums the initial value with every item in the list cumulatively.
println(listOf(1, 2, 3).fold(0, { x, item -> x + item })) // 6
​
// Alternatively, in the form of a trailing lambda
println(listOf(1, 2, 3).fold(0) { x, item -> x + item })  // 6
```

Another lambda: repeat an action n times
```
fun repeatN(n: Int, action: () -> Unit) {
    for (i in 1..n) {
        action()
    }
}

fun main() {
    repeatN(5) {
        println("Hello")
    }
}
```

# Classes
## Properties﻿
Characteristics of a class's object can be declared in properties. You can declare properties for a class:
* Within parentheses () after the class name.
```
class Contact(val id: Int, var email: String)
```
* Within the class body defined by curly braces {}.
```
class Contact(val id: Int, var email: String) {
    val category: String = ""
}
````

Prefer read-only (val). You can declare properties without val or var within parentheses but these properties are not accessible after an instance has been created. The content contained within parentheses () is called the class header. You can use a trailing comma when declaring class properties.

Just like with function parameters, class properties can have default values:
```
class Contact(val id: Int, var email: String = "example@gmail.com") {
    val category: String = "work"
}
```

## Create instance﻿
To create an object from a class, you declare a class instance using a constructor.

By default, Kotlin automatically creates a constructor with the parameters declared in the class header.

```
class Contact(val id: Int, var email: String)

fun main() {
    val contact = Contact(1, "mary@gmail.com")
}
```

## Data classes﻿
Kotlin has data classes which are particularly useful for storing data. Data classes have the same functionality as classes, but they come automatically with additional member functions. These member functions allow you to easily print the instance to readable output, compare instances of a class, copy instances, and more. As these functions are automatically available, you don't have to spend time writing the same boilerplate code for each of your classes.

To declare a data class, use the keyword data:
```
data class User(val name: String, val id: Int)
```

The most useful predefined member functions of data classes are:
* toString():  Prints a readable string of the class instance and its properties.
* equals() or ==: Compares instances of a class.
* copy(): Creates a class instance by copying another, potentially with some different properties.

To compare data class instances, use the equality operator ==.

To create a copy of a data class instance and change some properties, call the copy() function on the instance and add replacement values for properties as function parameters.
```
val user = User("Alex", 1)

// Creates an exact copy of user
println(user.copy())       
// User(name=Alex, id=1)

// Creates a copy of user with name: "Max"
println(user.copy("Max"))  
// User(name=Max, id=1)

// Creates a copy of user with id: 3
println(user.copy(id = 3)) 
// User(name=Alex, id=3)
```

