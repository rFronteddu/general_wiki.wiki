## Given an array of n integers, find and print its number of negative subarrays on a new line.
### Core Concept Prefix Sums
1. Let $A$ be the original array of size $n$.
2. Compute the prefix sum array $S$, where $S[i]$ is the sum of elements from index $0$ to $i$ (with $S[0] = 0$ and length $n+1$).
3. The sum of any subarray from index $j$ to $i$ (where $j \le i$) is given by $S[i+1] - S[j]$.
4. For this subarray sum to be negative, we need:

$$S[i+1] - S[j] < 0 \implies S[j] > S[i+1]$$

This means finding the number of negative subarrays is identical to finding the number of pairs $(j, k)$ such that $j < k$ and $S[j] > S[k]$. 

### Optimal Algorithm ($O(n \log n)$ via Merge Sort)
You can count these pairs efficiently using a modified Merge Sort algorithm:
- Step 1: Generate the prefix sum array $S$ of size $n+1$.
- Step 2: Pass the prefix sum array into a recursive merge sort function.
- Step 3: During the merge step, when comparing elements from the left half and the right half: 
  - If the element in the right half is smaller than the element in the left half, it means all remaining elements in the left half are also greater (since the left half is sorted).
  - Add the count of remaining left-half elements to your total negative subarray count.
- Step 4: Return the total accumulated count.