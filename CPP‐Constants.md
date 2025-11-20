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
Prefer constant variables to preprocessor macros. 
* The biggest issue is that macros don’t follow normal C++ scoping rules. Once a macro is #defined, all subsequent occurrences of the macro’s name in the current file will be replaced. If that name is used elsewhere, you’ll get macro substitution where you didn’t want it. This will most likely lead to strange compilation errors.
* Second, it is often harder to debug code using macros. Although your source code will have the macro’s name, the compiler and debugger never see the macro because it has already been replaced before they run. Many debuggers are unable to inspect a macro’s value, and often have limited capabilities when working with macros.
* Third, macro substitution behaves differently than everything else in C++. Inadvertent mistakes can be easily made as a result.

## Using constant variables throughout a multi-file program
### Nomenclature: type qualifiers
A type qualifier (sometimes called a qualifier for short) is a keyword that is applied to a type that modifies how that type behaves. The const used to declare a constant variable is called a const type qualifier (or const qualifier for short). As of C++23, C++ only has two type qualifiers: const and volatile.

The volatile qualifier is used to tell the compiler that an object may have its value changed at any time. This rarely-used qualifier disables certain types of optimizations.
