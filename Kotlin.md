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
