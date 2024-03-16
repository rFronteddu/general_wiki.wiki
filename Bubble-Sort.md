![bubble sort](https://upload.wikimedia.org/wikipedia/commons/c/c8/Bubble-sort-example-300px.gif)

Bubble sort goes through an entire array and compares each neighboring number. It then swaps the numbers and keeps doing so until the list is in order.

```
int [] bubbleSort (int[] nums) {
    for (int i = 0; i < nums.length; i++) {
        for (int j = 1; j < nums.length; j++) {
            if (nums[j-1] > nums[j]) {
                int larger = nums[i-1];
                nums[i-1] = nums[i];
                nums[i] = larger;
            }
        }
    }
    return nums;
}
```