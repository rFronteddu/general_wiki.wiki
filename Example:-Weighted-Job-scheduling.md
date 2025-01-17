You are given several jobs each with a start and end time and a profit. Given than the jobs may overlap, you are tasked to determine the maximum profit.

* First, you sort the jobs by end time
* job = [start, end, profit]
* After initializing each d cell to the profit of a job. You increment i each time checking which non overlapping combination gives the maximum profit.
* You can use that in the future, once you see that a cell fits you already know the maximum job from that cell

| (1,3) | (2,5) | (4,6) | (6,7) | (5,8) | (7,9) |
| ----  | ----  | ----  | ----  | ----  | ----  |
| 5     | 6     | 5     | 5     | 4     | 11    |


```
// jobs[0..n]
jobSchedule(jobs)
    n = jobs.len
    let d[0..n], p[0..n] be two array as long as the input array
    
    sortByEndTime(jobs)
    
    for i = 0 to n
        d[i] = jobs[i].profit
        p[i] = -1 

    // the search can be optimized to use binary search to find the last non overlapping job before the current job under examination
    for i = 1 to n
        for j = 0 to i - 1
            if (jobs[j].end > jobs[i].start)
                // jobs overlap
                continue
            else    
                // jobs do not overlap
                q = jobs[i].profit + d[j]
                if q > d[i]
                    p[i] = j
                    d[i] = q

    i = findMaxProfitIndex(d)
    print("Max Profit: " + d[i])
    schedule = []
    while (i != -1) {
        schedule.push(i)
        i = p[i]
    }
    print("schedule:")
    for (job : schedule) {
        print(job)
    }
```
