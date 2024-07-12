* [Insertion sort](https://github.com/rFronteddu/general_wiki/wiki/Insertion-Sort)
  * Use in very small data sets, especially when nearly sorted, 
* [Bubble Sort](https://github.com/rFronteddu/ds_wiki/wiki/Bubble-Sort)
  * Use for simplicity and nearly sorted data (best is O(n)); avoid for large datasets.
* [Selection Sort](https://github.com/rFronteddu/general_wiki/wiki/Selection-Sort)
  * for small datasets or when memory writes are costly 
* [Heap Sort](https://github.com/rFronteddu/ds_wiki/wiki/Heap-Sort)
  * Use for in-place sorting and worst-case guarantees O (n log n); avoid for stability (preservation of original relative order between equal elements) and average performance concerns.
* [Merge Sort](https://github.com/rFronteddu/general_wiki/wiki/Merge-Sort) 
  * Use for stable sorting, linked lists (does not require random access), and external sorting; avoid when memory is limited (requires extra O(n) space).
* [Quick Sort](https://github.com/rFronteddu/general_wiki/wiki/Quick-Sort)
  * Use for average-case O(n log n) performance, in-place sorting, and randomized data; avoid for worst-case performance and stability.

| Algorithm       | Best Case    | Average Case | Worst Case   | Description                                            |
|-----------------|--------------|--------------|--------------|--------------------------------------------------------|
| Bubble Sort     | O(n)         | $O(n^2)$     | $O(n^2)$     | **Best:** Input is already sorted.                     |
|                 |              |              |              | **Worst:** Input is reverse sorted.                    |
| Selection Sort  | $O(n^2)$     | $O(n^2)$     | $O(n^2)$     | All cases are the same due to its fixed nature.        |
| Insertion Sort  | O(n)         | $O(n^2)$     | $O(n^2)$     | **Best:** Input is already sorted.                     |
|                 |              |              |              | **Worst:** Input is reverse sorted.                    |
| Merge Sort      | O(n log n)   | O(n log n)   | O(n log n)   | Always performs in O(n log n) time due to merging.     |
| Quick Sort      | O(n log n)   | O(n log n)   | $O(n^2)$     | **Best:** Pivot divides array evenly.                  |
|                 |              |              |              | **Average:** Random pivot selection.              |
|                 |              |              |              | **Worst:** Poor pivot selection (e.g., sorted input).  |
| Heap Sort       | O(n log n)   | O(n log n)   | O(n log n)   | Always O(n log n) due to heap property maintenance.    |
