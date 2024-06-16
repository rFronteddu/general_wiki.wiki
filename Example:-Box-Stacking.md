You are given boxes of different WxLxH and are tasked of stacking as many as you can with the caveat that a box must have strictly smaller WxL than boxes they sit on.

* Consider 1,2,4 and 3,2,5
* first we consider all rotations:

| --- |  W  |  L  |  H  | 
| --- | --- | --- | --- |
| --- |  4  |  2  |  1  |
| --- |  4  |  1  |  2  |
| --- |  2  |  1  |  4  |
| --- |  5  |  3  |  2  |
| --- |  5  |  2  |  3  |
| --- |  3  |  2  |  5  |

* Next we sort them by base area

| --- |  W  |  L  |  H  | WxL |
| --- | --- | --- | --- | --- |
|  0  |  5  |  3  |  2  |  15 |
|  1  |  5  |  2  |  3  | 10  |
|  2  |  4  |  2  |  1  | 8   |
|  3  |  3  |  2  |  5  | 6   |
|  4  |  4  |  1  |  2  | 4   |
|  5  |  2  |  1  |  4  | 2   |

Next we populate 2 arrays, the first one we keep track of the max h, the second the index of the previous box

|  2  |  3  |  1  |  5 | 2  | 4  |
| --- | --- | --- | --- | --- | --- |

```
```