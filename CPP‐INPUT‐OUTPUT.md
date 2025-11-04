The io library is part of the C++ std lib that deals wi basic input and output.

To use the functionality defined within the iostream library, we need to include the iostream header at the top of any code file that uses the content defined in iostream, like so:
```
#include <iostream>
```

## std::cout

The iostream library contains a few predefined variables for us to use. One of the most useful is std::cout, which allows us to send data to the console to be printed as text. cout stands for “character output”.

```
#include <iostream> // for std::cout

int main()
{
    std::cout << "Hello world!";
```

* **insertion operator (<<)**: Can be used multiple times in a single statement to concatenate multiple pieces of output.
* **std::endl**: To output a newline. A newline is an OS-specific character or sequence of characters that moves the cursor to the start of the next line.
```
    std::cout << "Hi!" << std::endl; // std::endl will cause the cursor to move to the next line
```

* **std::cout is buffered**: Statements in our program request that output be sent to the console. However, that output is typically not sent to the console immediately. Instead, the requested output “gets in line”, and is stored in a region of memory set aside to collect such requests (called a buffer). Periodically, the buffer is flushed, meaning all of the data collected in the buffer is transferred to its destination (in this case, the console). The opposite of buffered output is unbuffered output. With unbuffered output, each individual output request is sent directly to the output device. Writing data to a buffer is typically fast, whereas transferring a batch of data to an output device is comparatively slow. Buffering can significantly increase performance by batching multiple output requests together to minimize the number of times output has to be sent to the output device.

* **std::endl vs \n**: Using std::endl is often inefficient, as it actually does two jobs: it outputs a newline (moving the cursor to the next line of the console), and it flushes the buffer (which is slow). If we output multiple lines of text ending with std::endl, we will get multiple flushes, which is slow and probably unnecessary. To output a newline without flushing the output buffer, we use \n (inside either single or double quotes), which is a special symbol that the compiler interprets as a newline character. Even though ‘\n’ is represented in source code as two symbols, it is treated by the compiler as a single linefeed (LF) character (with ASCII value 10), and thus is conventionally single quoted (unless embedded into existing double-quoted text).

## std::cin
std::cin is another predefined variable in the iostream library. Whereas std::cout prints data to the console (using the insertion operator << to provide the data), std::cin (which stands for “character input”) reads input from keyboard. We typically use the extraction operator >> to put the input data in a variable (which can then be used in subsequent statements).
```
#include <iostream>  // for std::cout and std::cin

int main()
{
    int x{};       // define variable x to hold user input (and value-initialize it)
    std::cin >> x; // get number from keyboard and store it in variable x
```


Just like it is possible to output more than one bit of text in a single line, it is also possible to input more than one value on a single line:
```
    int x{}; // define variable x to hold user input (and value-initialize it)
    int y{}; // define variable y to hold user input (and value-initialize it)
    std::cin >> x >> y; // get two numbers separated by a whitespace and store in variable x and y respectively
```

* **std::cin is buffered**
