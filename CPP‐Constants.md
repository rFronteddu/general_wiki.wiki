A constant is a value that may not be changed during the program’s execution.

C++ supports two different kinds of constants:
* **Named constants/symbolic constants** are constant values that are associated with an identifier.
* **Literal constants** are constant values that are not associated with an identifier.

## Named Constants
There are three ways to define a named constant in C++:

* **Constant variables**
* **Object-like macros with substitution text**
* **Enumerated constants**

To declare a constant variable, we place the const keyword (called a “const qualifier”) adjacent to the object’s type (because it is more conventional to do so):
```
const double gravity { 9.8 };
```

The type of an object includes the const qualifier, so when we define const double gravity { 9.8 }; the type of gravity is const double. Const variables must be initialized when you define them, and then that value can not be changed via assignment.

More common in C++ is to use intercapped names with a ‘k’ prefix (e.g. kEarthGravity).

Function parameters can be made constants via the const keyword
```
void printInt(const int x)
{
    std::cout << x << '\n';
}
```

Making a function parameter constant enlists the compiler’s help to ensure that the parameter’s value is not changed inside the function. However, in modern C++ we don’t make value parameters const because we generally don’t care if the function changes the value of the parameter (since it’s just a copy that will be destroyed at the end of the function anyway). The const keyword also adds a small amount of unnecessary clutter to the function prototype. Don’t use const for value parameters. When using pass by reference, and pass by address, proper use of const is important.

A function’s return value may also be made const:
```
const int getValue()
{
    return 5;
}
```
For fundamental types, the const qualifier on a return type is simply ignored. For other types (which we’ll cover later), there is typically little point in returning const objects by value, because they are temporary copies that will be destroyed anyway. Returning a const value can also impede certain kinds of compiler optimizations (involving move semantics), which can result in lower performance. **Don’t use const when returning by value.**

Make variables constant whenever possible. Exception cases include by-value function parameters and by-value return types, which should generally not be made constant.

## Object-like macros with substitution text

