# Problem List
[Problems](https://leetcode.com/tag/binary-search/)

# Previous Bugs
1. Find Peak Element: <https://leetcode.com/submissions/detail/43961603/> [Infinite Loop]
2. Dungeon Game: <https://leetcode.com/submissions/detail/44011202/> [Reverse Input Check]
3. [BinarySearch + DP solution NLog(N)](https://leetcode.com/submissions/detail/46651521/) **REDO!!**
4. [Count of Smaller Numbers After Self](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/count_of_smaller_numbers_after_self) **REDO!!**: investigate other tree data-structure, sortedArray + binary search is a good data structure to find smaller/bigger etc.


# Notes
* Search in Rotated Sorted Array (branch based on array shape, How to deal with case when a[mid] == a[start]? have to consider relationship between a[mid] and a[start] due to how mid is calculated.) 
[Search in Rotated Sorted Array](https://leetcode.com/submissions/detail/43948805/),
[Search in Rotated Sorted Array II](https://leetcode.com/submissions/detail/43948179/),
[Find Minimum in Rotated Sorted Array](https://leetcode.com/submissions/detail/43953633/),
[Find Minimum in Rotated Sorted Array II](https://leetcode.com/submissions/detail/43955006/),
**BUG in Find min, REDO findMin split standard is different with search**

* Search Range in Sorted Array (maintain boundary during binary search)
[Search Insert Position](https://leetcode.com/submissions/detail/43963269/),
[Search for a Range](https://leetcode.com/submissions/detail/43964422/),
[Search a 2D Matrix](https://leetcode.com/submissions/detail/43965956/)
  *  [Count of Smaller Numbers After Self](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/count_of_smaller_numbers_after_self) comparing with modified BST (with count and treeSize), sortedArray + binary search is a good data structure to find smaller/bigger etc.


* Math-Operation using BinarySearch -- watch out for integer overflow
[Divide Two Integers](https://leetcode.com/submissions/detail/44008031/),
[Pow(x, n)](https://leetcode.com/submissions/detail/43967528/),
[Sqrt(x)](https://leetcode.com/submissions/detail/44005853/)

* **TRY TO REDO WITH BINARY SEARCH**
[Minimum Size Subarray Sum](https://leetcode.com/submissions/detail/44013963/)

* Practical non-standard BinarySearch 
[First Bad Version](https://leetcode.com/submissions/detail/44015745/) [What if first one?],
[Search a 2D Matrix II](https://leetcode.com/submissions/detail/44046727/) [2-D binary search],
[Find the Duplicate Number](https://leetcode.com/submissions/detail/44048887/)[what is mid-1 count range?],
[H-Index II](https://leetcode.com/submissions/detail/44098498/)[what is binary search split standard?(two decreasing functions, one above 0 and the other below 0, boundary check) -- **must redo**]

* Practical non-standard BinarySearch (continue)
[Median of Two Sorted Arrays](https://leetcode.com/submissions/detail/44081006/)[sorted and then compare with sum of median sequence]

* [Smallest Rectangle Enclosing Black Pixels](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/smallest_rectangle_enclosing_black_pixels): Traverse to find boundaries. Is there any BinarySearch solution?