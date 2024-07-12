* [Bubble Sort](https://github.com/rFronteddu/ds_wiki/wiki/Bubble-Sort)
  * Use for simplicity and nearly sorted data (best is O(n)); avoid for large datasets.
* [Heap Sort](https://github.com/rFronteddu/ds_wiki/wiki/Heap-Sort)
  * Use for in-place sorting and worst-case guarantees O (n log n); avoid for stability (preservation of original relative order between equal elements) and average performance concerns.
* [Merge Sort](https://github.com/rFronteddu/general_wiki/wiki/Merge-Sort) 
  * Use for stable sorting, linked lists (does not require random access), and external sorting; avoid when memory is limited (requires extra O(n) space).
* [Quick Sort](https://github.com/rFronteddu/general_wiki/wiki/Quick-Sort)
  * Use for average-case O(n log n) performance, in-place sorting, and randomized data; avoid for worst-case performance and stability.

| Algorithm       | Best Case   | Average Case | Worst Case  |
|-----------------|-------------|--------------|-------------|
| Bubble Sort     | O(n)        | O(n^2)       | O(n^2)      |
| Selection Sort  | O(n^2)      | O(n^2)       | O(n^2)      |
| Insertion Sort  | O(n)        | O(n^2)       | O(n^2)      |
| Merge Sort      | O(n log n)  | O(n log n)   | O(n log n)  |
| Quick Sort      | O(n log n)  | O(n log n)   | O(n^2)      |
| Heap Sort       | O(n log n)  | O(n log n)   | O(n log n)  |
