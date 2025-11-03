* **Statements**: A computer program is a sequence of instructions that tell the computer what to do. A **statement** is a type of instruction that causes the program to perform some action. Statements are the smallest independent unit of computation in the C++ language. Most (but not all) statements in C++ end in a semicolon.
* **Function**: In C++, statements are typically grouped into units called functions. A function is a collection of statements that get executed sequentially (in order, from top to bottom).

Every C++ program must have a special function named main (all lower case letters). When the program is run, the statements inside of main are executed in sequential order. Programs typically terminate (finish running) after the last statement inside function main has been executed (though programs may abort early in some circumstances, or do some cleanup afterwards).

* **Identifier**: The name of a function is called its identifier
* **Data value**: single piece of data such a numbers (5, -6), characters between single-quotes ('a', 'H'), and text ("hello", "H"). 
* **Literals**: Values that are placed directly into the source code. Literals are read-only values. 

When we run a program, the OS loads the program into RAM. Any data that is hardcoded into the program itself is loaded at this point. The OS also reserves some RAM for the program to use while running (such as for storing values entered by the users, data read from network, etc) so that they can be used again later.

* **Objects and variables**: In C++, direct memory access is discouraged. Instead, we access memory indirectly through an object. An object represents a region of storage (typically RAM or a CPU register) that can hold a value. Objects also have associated properties. By using objects we can avoid worrying about where in memory those object are placed. Object can be unnamed (anonymous) but often they are named using an identifier. An object with a name is called a **variable**.
* **Definition**: To use a variable, we need to tell the compiler we want one through a declaration statement called **definition** (for example: int x;). At compile-time, the compiler makes a note that we want to use a variable with a certain identifier and whenever we use it later on the compiler can retrieve or update that variable. A variable created via a definition statement is said to be defined at the point where the definition statement is placed.
* **Allocation**: At **runtime** each object is given an actual storage location that it can use to store values. The process of reserving storage for an object's use is called allocation.
* **Data Type**: Determines what kind of value the object will store. In C++ the type of an object must be known at compile-time and cannot be changed without recompiling the program (so the compiler knows how much memory that object requires).
* **Assignment**: After a variable has been defined, you can give it a value using the = operator. This process is called assignment, = is the assignment operator. By default, assignment copies the value of the right-hand side of the = operator to the variable on the left-hand side of the operator. This is called **copy-assignment**.
* **Initialization**: The process of specifying an initial value for an object. The syntax used to initialize an object is called an **initializer**. Informally, the initial value is often called an initializer as well. For example in int width { 5 }; width is the variable, { 5 } is the initializer, and 5 is the initial value.

Initialization is not straight-forward, here are 5 common forms of initialization:
```
int a; // default-initialization (no initializer)

// traditional initialization forms:
int b = 5; // copy-initialization
int c ( 6 ); // direct-initialization

// modern initialization
int d { 7 }; // direct-list-initialization
int e {}; // value-initialization
```

As of C++17, copy-initialization, direct-initialization, and direct-list-initialization behave identically in most cases.

## Ubstabtuatuib
The term instantiation is a fancy word that means a variable has been created (allocated) and initialized (this includes default initialization). An instantiated object is sometimes called an instance. Most often, this term is applied to class type objects, but it is occasionally applied to objects of other types as well.