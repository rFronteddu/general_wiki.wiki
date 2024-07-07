Given an array arr[] containing 2*N+2 positive numbers, out of which 2*N numbers exist in pairs whereas the other two number occur exactly once and are distinct. Find the other two numbers. Return in increasing order.

We remember that
* n^n == 0
* n^0 = n
* ^ is cumulative and associative

* First, calculate the XOR of all the array elements. xor = arr[0]^arr[1]^arr[2]…..arr[n-1]
* The xor will only contain the bits that are different between x and y
* We can use xor & (-xor) to isolate the rightmost set bit in xor which identify the difference between x and y.
* We can now isolate two sets
  * Elements with the same bit set at the chosen position as in xor
  * Elements with the opposite bit at the chosen position as in xor
* Since x and y differ at the chosen bit position, one will be in group 1 and the other in group 2
* Now we XOR all elements in each group, and you are left with x and y.
* We now xor x and y to remove the common part

```
public static int[] get2NonRepeatingNos(int[] nums) {
    int diff = 0;

    // all the duplicate items cancelled each other leaving only the xor between x and y.
    for (int num : nums) {
        diff ^= num;
    }
 

    // isolate the rightmost bit in diff, this bit will be different because x != y
    diff &= -diff;

    int x = 0;
    int y = 0;
    
    // remove the shared parts from the two groups to reconstruct the original numbers
    // the two groups are the one naturally formed when the bit is set and when it is not
    for (int num : nums) {
        if((num & diff) == 0) {
            // the bit is not set
            x ^= num;   
        } else {
            y ^= num;
        }
    }

    return x < y ? new int [2]{x, y} : new int [2]{y, x}
}
```