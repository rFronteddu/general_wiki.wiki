# Lists and Cycles => O(n)
A classic problem is to detect if there are cycles in a list. This problem can be solved by using the 2-pointer technique. Imagine two runners. If they are running on a circular path, a faster runner will reach the slower one (see the tortoise and hare math).

To detect the node that starts the cycle, first you use the 2PT to detect if there is a cycle, then reset the slow pointer and advance both 1 step at a time until they meet again.