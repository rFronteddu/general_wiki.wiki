```
int add(int a, int b) {
    while (b != 0) {
        int carry = a & b;  // Identifies positions where carry is generated.
        a = a ^ b;  // Adds without considering carry.
        b = carry << 1;  // Moves carry to the next higher bit position to be added in the next iteration.
    }
    return a;
}
```