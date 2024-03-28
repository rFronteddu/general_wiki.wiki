# Merge Sort
A classic examples of the divide-and-conquer algorithm.

The merge sort algorithm can be divided into three steps, like all divide-and-conquer algorithms:
1. Divide the given unsorted list into several sublists.  (Divide)
2. Sort each of the sublists recursively.  (Conquer)
3. Merge the sorted sublists to produce new sorted list.  (Combine)

## Top-down approach
![](https://assets.leetcode.com/uploads/2019/04/15/topdown_mergesort.png)

In the first step, we divide the list into two sublists, then we recursively sort the sublist in the previous step. Finally we merge the sorted sublists in the above step repeatedly to obtain the final list of sorted elements.

The recursion would reach the base case where the input list is either empty or contains a single element.

Merging two sorted lists can be done in linear time complexity O(N) where N is the total lengths of the two lists to merge.

![](https://assets.leetcode.com/uploads/2019/04/06/merge_sort_merge.gif)

```
import java.util.Arrays;
public class Solution {
    
    public int [] merge_sort(int [] input) {
      if (input.length <= 1) {
        return input;
      }
      int pivot = input.length / 2;
      int [] left_list = merge_sort(Arrays.copyOfRange(input, 0, pivot));
      int [] right_list = merge_sort(Arrays.copyOfRange(input, pivot, input.length));
      return merge(left_list, right_list);
    }
    
    public int [] merge(int [] left_list, int [] right_list) {
      int [] ret = new int[left_list.length + right_list.length];
      int left_cursor = 0, right_cursor = 0, ret_cursor = 0;

      while (left_cursor < left_list.length && 
             right_cursor < right_list.length) {
        if (left_list[left_cursor] < right_list[right_cursor]) {
          ret[ret_cursor++] = left_list[left_cursor++];
        } else {
          ret[ret_cursor++] = right_list[right_cursor++];
        }
      }
      // append what is remain the above lists
      while (left_cursor < left_list.length) {
        ret[ret_cursor++] = left_list[left_cursor++];
      }
      while (right_cursor < right_list.length) {
        ret[ret_cursor++] = right_list[right_cursor++];
      }  
      return ret;
    }
}
```