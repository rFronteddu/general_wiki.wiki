# Intro
An array is a collection of items stored in contiguous memory locations. Since they are stored together, checking through them is straightforward.

* Example: [Maximum Consecutive Ones](https://github.com/rFronteddu/ds_wiki/wiki/Example:-Maximum-Consecutive-Ones)

# Insertion => O(n)
Inserting may require shifting all the other elements which is an operation proportional to the length.

# Linear Search => O(n)
If we check each element of the array to find the index of the element we are looking for we are performing a linear search. In the worst case we have to search through all the elements: => O(n).

There are several better search algorithms that can take advantage of sorted arrays to find a specific index faster.

# In Place Operations
In place operations are operations that minimize space complexity by working directly on the input array.