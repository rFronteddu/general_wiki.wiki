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
* The individual characters you enter as input are added to the end of an input buffer (inside std::cin). The enter key (pressed to submit the data) is also stored as a '\n' character.
* The extraction operator ‘>>’ removes characters from the front of the input buffer and converts them into a value that is assigned (via copy-assignment) to the associated variable. This variable can then be used in subsequent statements.
* Each line of input data in the input buffer is terminated by a '\n' character.

1. If std::cin is not in a good state (e.g. the prior extraction failed and std::cin  has not yet been cleared), no extraction is attempted, and the extraction process aborts immediately.
2. Leading whitespace characters are discarded from the input buffer.
3. If the input buffer is now empty, operator >> will wait for the user to enter more data. Any leading whitespace is discarded from the entered data.
4. operator >> then extracts as many consecutive characters as it can, until it encounters either a newline character or a character that is not valid for the variable being extracted to.

The result of the extraction process is as follows:
* If the extraction aborted in step 1, then no extraction attempt occurred. Nothing else happens.
* If any characters were extracted in step 4 above, extraction is a success. The extracted characters are converted into a value that is then copy-assigned to the variable.
* If no characters could be extracted in step 4 above, extraction has failed. The object being extracted to is copy-assigned the value 0 (as of C++11), and any future extractions will immediately fail (until std::cin is cleared).

Any non-extracted characters (including newlines) remain available for the next extraction attempt.

* Note: std::cin and std::cout always go on the left-hand side of the operator.

## Example
```
#include <iostream>  // for std::cout and std::cin

int main()
{
    std::cout << "Enter a number: "; // ask user for a number
    int x{}; // define variable x to hold user input
    std::cin >> x; // get number from keyboard and store it in variable x
    std::cout << "You entered " << x << '\n';

    return 0;
}
```
* If we input a letter, it prints 0 becuase an integer can't hold a letter, so extraction fails. x is assigned 0.
* If we put a number with a fractional part, the fractional part is dropped (not rounded), note that narrowing conversions are only disallowed during list-initialization.
* A very big number: most likely it will print the biggest number an int can hold.
* 1234abc: only the number will be printed, letters are left for future extraction
* abc1234: it will print zero because int can't hold a character so the process will fail
* " 123": The leading space willb e skipped and ne number printed

## Debugging
When printing information for debugging purposes, use std::cerr instead of std::cout. One reason for this is that std::cout may be buffered, which means a bit of time may pass between when you ask std::cout to output text and when it actually does. If you output using std::cout and then your program crashes immediately afterward, std::cout may or may not have actually output yet. This can mislead you about where the issue is. On the other hand, std::cerr is unbuffered, which means anything you send to it will output immediately.

You can also force cout to not buffer with:
```
#ifdef DEBUG
std::cout << std::unitbuf; // enable automatic flushing for std::cout (for debugging)
#endif
```

## Floating Numbers
```
#include <iomanip> // for output manipulator std::setprecision()
#include <iostream>

int main()
{
    std::cout << std::setprecision(17); // show 17 digits of precision
    std::cout << 3.33333333333333333333333333333333333333f <<'\n'; // f suffix means float
    std::cout << 3.33333333333333333333333333333333333333 << '\n'; // no suffix means double

    return 0;
}
```

## Printing bool
Use std::boolalpha to print true or false

By default, std::cin only accepts numeric input for Boolean variables: 0 is false, and 1 is true. Any other numeric value will be interpreted as true, and will cause std::cin to enter failure mode. Any non-numeric value will be interpreted as false and will cause std::cin to enter failure mode.

To allow std::cin to accept the words false and true as inputs, you must first input to std::boolalpha.

Note that we use std::cin >> std::boolalpha; to input bool values as true or false, and std::cout << std::boolalpha; to output bool values as true or false. These are independent controls that can be turned on (using std::boolalpha) or off (using std::noboolalpha) separately.