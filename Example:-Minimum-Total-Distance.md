Get Minimum Total Distance
FULLTIME
There are n distribution centers, all built along a straight line. They plan to build two warehouses to serve the distribution centers. A distribution center has its demands met by the warehouse that is closest to it. Position the warehouses optimally, such that the sum of distances from the distribution centers to their closest warehouse is minimized.

Given an array dist_centers, that represent the positions of the distribution centers, return the minimum sum of distances to their closest warehouses if the warehouses are positioned optimally.

getMinTotalDistance has the following parameter:
* int dist_centers[n] : the locations of the distribution centers

Returns
* int: the minimum sum of distances

## Approach
Key Insights:
* Two Warehouses: We need to place two warehouses optimally to minimize the total distance between each distribution center and its nearest warehouse.
* Median Property: 
  * In the 1D space, the median of a set of points minimizes the sum of absolute distances to those points. 
  * So, if we need to place two warehouses, we can try to group the distribution centers into two clusters and place one warehouse in each cluster's median location.
* Minimizing Distance: The goal is to split the distribution centers into two groups such that the sum of distances from each distribution center to its nearest warehouse is minimized.

Approach:
* Sort the Distribution Centers: Sorting the distribution centers will help in partitioning them into two groups. 
  * We can easily check different potential splits of the sorted distribution centers.
* Optimal Placement: For each possible split of the distribution centers into two groups, we place the first warehouse at the median of the first group and the second warehouse at the median of the second group.
* Calculate Total Distance: For each split, calculate the total distance and track the minimum.

Steps to Solve:
* Sort the distribution centers.

For each possible split point:
* Calculate the median of the left group and the right group.
* Compute the total distance to the closest warehouse.
* Return the minimum sum of distances.

```
public class WarehousePlacement {
    public static int getMinTotalDistance(int[] dist_centers) {
        // Step 1: Sort the distribution centers
        Arrays.sort(dist_centers);
        int n = dist_centers.length;
        int minDistance = Integer.MAX_VALUE;

        // Step 2: Try every possible split point (i.e., from 1 to n-1)
        for (int split = 1; split < n; split++) {
            // Left group [0, split-1], Right group [split, n-1]

            // Step 3: Calculate the median for both groups
            int leftMedian = dist_centers[(split - 1) / 2];  // Median of left group
            int rightMedian = dist_centers[split + (n - split - 1) / 2]; // Median of right group

            // Step 4: Calculate the total distance to the nearest warehouse
            int totalDistance = 0;

            // Calculate distance for the left group to the left median
            for (int i = 0; i < split; i++) {
                totalDistance += Math.abs(dist_centers[i] -> leftMedian);
            }

            // Calculate distance for the right group to the right median
            for (int i = split; i < n; i++) {
                totalDistance += Math.abs(dist_centers[i] - rightMedian);
            }

            // Update the minimum distance
            minDistance = Math.min(minDistance, totalDistance);
        }

        // Return the minimum distance found
        return minDistance;
    }
}
```