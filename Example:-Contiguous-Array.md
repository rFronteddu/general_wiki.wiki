Given a binary array nums, return the maximum length of a contiguous subarray with an equal number of 0 and 1.

## Approach
* Transform the array: Convert all 0s to -1s, so that we can track the sum of the subarray as we iterate through the array.
* Use a HashMap to store the first occurrence of each prefix sum:
  * Keep track of the running sum (prefix sum) as you iterate through the array.
  * If the same prefix sum has been seen before, it means the elements between the two occurrences of the prefix sum must have a sum of 0 (because the prefix sum at the end and the prefix sum at the start are the same).
  * The difference in indices gives the length of the subarray.
  * Track the maximum length: Update the maximum length whenever you find a valid subarray.

```
class Solution {
    public int findMaxLength(int[] nums) {
        // Map to store the first occurrence of each prefix sum
        Map<Integer, Integer> prefixSumMap = new HashMap<>();

        // Start by considering a prefix sum of 0 at index -1
        prefixSumMap.put(0, -1);
        
        int maxLength = 0;
        int sum = 0;
        
        // Traverse the array
        for (int i = 0; i < nums.length; i++) {
            // Treat 0 as -1 and 1 as 1
            sum += (nums[i] == 1) ? 1 : -1;
            
            // If this prefix sum has been seen before, a subarray with sum 0 is found
            if (prefixSumMap.containsKey (sum)) {
                // Calculate the length of the subarray
                int previousIndex = prefixSumMap.get (sum);
                maxLength = Math.max (maxLength, i - previousIndex);
            } else {
                // If this is the first time seeing this prefix sum, record the index
                prefixSumMap.put (sum, i);
            }
        }
        
        return maxLength;
    }
}
```