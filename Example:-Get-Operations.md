There are n processes. The i-th process has resource[i] number of resources. All the resource[i] are distinct. The CPU wants the processes to be arranged in increasing order of their resource[i] . The CPU does several operations to make this.

In each operation, the CPU selects an integer x and a process with number of resources x . It then places all processes with resource values less than x before the processes with resource values greater than or equal to x , maintaining their original order i.e. the relative order between processes having resource value less than x should be maintained and the same applies for processes having resource value greater than or equal to x .

Find the lexicographically smallest sequence of Xs that the CPU chooses, such that it takes the minimum number of operations to complete the task.

Note: If the minimum number of operations = 0, then return a sequence only containing the integer -1.

## Approach

Sorting and Partitioning:
* If the processes are sorted by their resource values, no operations are required, so return [-1] in this case.
* Otherwise, the CPU can perform a partitioning operation by choosing an x value that divides the processes into two groups, one with values less than x and another with values greater than or equal to x.

Greedy Approach:
* A greedy strategy is to always select the smallest x (smallest resource value) at each partitioning step, thereby ensuring the lexicographically smallest sequence of operations.

Recursive Partitioning:
* Each time we pick the smallest x, we essentially divide the processes into two subproblems: 
  * one where we need to sort the processes with resources less than x
  * one where we sort those with resources greater than or equal to x.
* This recursive partitioning stops when there are no more elements to partition (i.e., the processes in that group are already sorted).

The sequence of x values chosen during the partitioning forms the final answer. If no partitioning is necessary, return [-1].
* Check if Already Sorted: If the resources[] array is already sorted, return [-1].
* Recursive Partitioning: Use a helper function to recursively partition the processes and collect the chosen x values.

```
import java.util.ArrayList;
import java.util.List;

public class CPUProcessSorter {

    public static List<Integer> getMinOperations(int[] resources) {
        // Step 1: Check if already sorted
        if (isSorted(resources)) {
            List<Integer> result = new ArrayList<>();
            result.add(-1); // No operation needed
            return result;
        }

        // Step 2: Perform recursive partitioning to collect chosen x values
        List<Integer> result = new ArrayList<>();
        partitionAndCollect(resources, 0, resources.length - 1, result);

        return result;
    }

    // Helper function to recursively partition and collect chosen x values
    private static void partitionAndCollect(int[] resources, int left, int right, List<Integer> result) {
        if (left >= right) {
            return; // No more partitioning needed
        }

        // Step 3: Find the minimum value in the current range to partition around
        int minIdx = left;
        for (int i = left + 1; i <= right; i++) {
            if (resources[i] < resources[minIdx]) {
                minIdx = i;
            }
        }

        // Add the chosen x value (resource[minIdx]) to the result
        result.add(resources[minIdx]);

        // Step 4: Partition the array into two parts and recursively solve both
        // Part 1: Elements less than resource[minIdx]
        partitionAndCollect(resources, left, minIdx - 1, result);

        // Part 2: Elements greater than or equal to resource[minIdx]
        partitionAndCollect(resources, minIdx + 1, right, result);
    }

    // Helper function to check if an array is sorted
    private static boolean isSorted(int[] resources) {
        for (int i = 1; i < resources.length; i++) {
            if (resources[i] < resources[i - 1]) {
                return false;
            }
        }
        return true;
    }
}
```