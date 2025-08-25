A program is a set of computer instructions that perform a particular task. C is a machine independent language that compilers can read and translate into assembly language, generating machine specific code. C code is organize into routines, each of which perform a task. Large programs comprise many separate source modules each with its own routines and data structures. A variable is a location in memory which can be referenced by a symbolic name. The linker (see below) worries about where to put variables in memory. Pointers are variables that contain the address, the location in memory of other data. C allows you to bundle together related variables into structures. 

## Linkers
Linkers are programs that link together several object modules and libraries to form a single, coherent, program. Object modules (one could be the logic of a DB, the other the CLI code, etc) are the machine code output from an assembler or compiler and contain executable machine code and data together with information that allows the linker to combine the modules together to form a program. 

## OS
An Operative System is a set of cooperating set of functions that together give the user a coherent view of the system.

### Memory Management
The OS make a small amount of physical memory behave like rather more memory. This apparently large memory is known as virtual memory. The system divides the memory into easily handled pages and swaps these pages onto a HD as the system runs. The SW does not notice because of multi-processing.

### Processes