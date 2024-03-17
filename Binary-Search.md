Binary search consists of checking a condition vs mid element and then halving the search space accordingly.

A successful binary search has 3 parts:
* Collection is sorted
* Loop or recursion search
* Determine viable candidates the in remaining space

# Templates
## Template 1
[SQRT](https://github.com/rFronteddu/ds_wiki/wiki/Example:-SQRT), [Search In Rotated Sorted Array](https://github.com/rFronteddu/ds_wiki/wiki/Search-in-Rotated-Sorted-Array)

Template #1 is used to search for an element or condition which can be determined by accessing a single index in the array.
* Most basic and elementary form of Binary Search
* Search Condition can be determined without comparing to the element's neighbors (or use specific elements around it)
* No post-processing required because at each step, you are checking to see if the element has been found. If you reach the end, then you know the element is not found

```
int binarySearch(int[] nums, int target){
    if(nums == null || nums.length == 0)
        return -1;

    int left = 0, right = nums.length - 1;
    while(left <= right){
        // Prevent (left + right) overflow
        int mid = left + (right - left) / 2;
        if(nums[mid] == target){ return mid; }
        else if(nums[mid] < target) { left = mid + 1; }
        else { right = mid - 1; }
    }
    // End Condition: r + 1 == l => l > r
    return -1;
}
```

## Template 2
[Find Peak](https://github.com/rFronteddu/ds_wiki/wiki/Example:-Find-Peak), [Find Minimum In Rotated Sorted Array](https://github.com/rFronteddu/ds_wiki/wiki/Find-Minimum-In-Rotated-Sorted-Array)

* An advanced way to implement Binary Search.
* Use the element's right neighbor to determine if the condition is met and decide whether to go left or right
* Guarantees Search Space is at least 2 in size at each step
* Post-processing required. Loop/Recursion ends when you have 1 element left. Need to assess if the remaining element meets the condition.


```
int binarySearch(int[] nums, int target){
    if(nums == null || nums.length == 0)
        return -1;

    int left = 0, right = nums.length - 1;
    while(left < right) {
        // Prevent (left + right) overflow
        int mid = left + (right - left) / 2;
        if(nums[mid] == target){ return mid; }
        else if(nums[mid] < target) { left = mid + 1; }
        else { right = mid; }
    }
    
    // Post-processing:
    // End Condition: left == right
    if(nums[left] == target) return left;
    return -1;
}
```

## Template 3
[Search For Range](https://github.com/rFronteddu/ds_wiki/wiki/Example:-Search-for-a-Range), [Find K Closest Elements](https://github.com/rFronteddu/ds_wiki/wiki/Example:-Find-K-Closest-Elements)

* An alternative way to implement Binary Search
* Use the element's neighbors to determine if the condition is met and decide whether to go left or right
* Guarantees Search Space is at least 3 in size at each step
* Post-processing required. Loop/Recursion ends when you have 2 elements left. Need to assess if the remaining elements meet the condition.

```
int binarySearch(int[] nums, int target) {
    if (nums == null || nums.length == 0)
        return -1;

    int left = 0, right = nums.length - 1;
    while (left + 1 < right){
        // Prevent (left + right) overflow
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) {
            return mid;
        } else if (nums[mid] < target) {
            left = mid;
        } else {
            right = mid;
        }
    }

    // Post-processing:
    // End Condition: left + 1 == right
    if(nums[left] == target) return left;
    if(nums[right] == target) return right;
    return -1;
}
```