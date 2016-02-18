# Problem List
[Problems](https://leetcode.com/tag/heap/)

# Previous Bugs
1. Sliding Window Maximum: <https://leetcode.com/problems/sliding-window-maximum/> _**[MUST REDO LINEAR SOLUTION]**_
1. Kth Largest Element in an Array: <https://leetcode.com/submissions/detail/42929155/> [ BETTER METHOD: Divide&Conquer]
1. Kth Ugly Number: <https://leetcode.com/problems/ugly-number-ii/> [Heap or DP]
2. [Find Median from Data Stream](https://leetcode.com/submissions/detail/46622120/): Always add to minHeap, use for priorityQueue, remember to restructure for every push!!!**REDO**

# Notes
1.  Merging or k-th largest/minimum element
2.  [Meeting Rooms II](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/meeting_rooms_ii):
  * Solution 1: translate meetings into events and sort by time, maintains a count. **(meeting ends before meeting starts while sorting!)**
  * Solution 2: maintains a heap of intervals sorted by finish time. keep track of max size of the heap while iterating meetings.