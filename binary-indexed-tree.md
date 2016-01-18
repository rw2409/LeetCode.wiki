# Problem List
[Problems](https://leetcode.com/tag/binary-indexed-tree/)

# Previous Bugs
1. [Range Sum Query 2D - Mutable](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/range_sum_query_2d_mutable): What if input is one dimension empty array? Can survive bad input?


# Notes
1.  [BinaryIndexedTrees](http://www.hawstein.com/posts/binary-indexed-trees.html)
  1. [Range Sum Query - Mutable](https://leetcode.com/submissions/detail/46733790/): array/binary-indexed-tree index difference; keep track of changed values; difference between update/sum iteration **REDO**
  2. [Range Sum Query 2D - Mutable](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/range_sum_query_2d_mutable): an array of binaryIndexedTrees.
    * **Any more efficient solution?**

2.  Reduce duplicates + sorted processing + Binary Indexed Tree is used for counting with duplicates
  1.  [Count of Smaller Numbers After Self](https://leetcode.com/submissions/detail/47623479/)
  1.  [Count of Range Sum](https://leetcode.com/problems/count-of-range-sum/submissions/)
  These all can be replaced with a binary search tree implementation with count, however, the BST tree may not be implemented as balanced tree.