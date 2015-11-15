# Problem List
[Problems](https://leetcode.com/tag/sort/)

# Previous Bugs
1. [Insert Interval](https://leetcode.com/submissions/detail/26888753/) **REDO**
  1.  Left/Right which is greater.

2. [Sort List](https://leetcode.com/submissions/detail/45966614/) **middle split recursive to left when size = 1**,similar as [Convert Sorted List to Binary Search Tree](https://leetcode.com/submissions/detail/42628339/)


# Notes
1.  Interval problems: [Insert Interval](https://leetcode.com/submissions/detail/26888753/); [Merge Intervals](https://leetcode.com/submissions/detail/45896048/): keep in mind on overlap function: make sure test left/right which is greater.

2.  Sort Implementations:
  1.  InsertionSort: Simplest to implement for naive sort, use helper list
  2.  MergeSort: Pay attention to recursive bug above
  3.  Radix Sort: [Maximum Gap](https://leetcode.com/submissions/detail/45951838/) Implementation: how to get each digit for a number?(use mod/div), remember to deal with empty bucket