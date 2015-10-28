# Problem List
[Problems](https://leetcode.com/tag/dynamic-programming/)

# Previous Bugs
1. with optimized space reset the element first before any self-add (+=/ *=) operation.
[Unique Paths](https://leetcode.com/submissions/detail/5631342/),

# Notes
* 1-D, limited look-back recursive relation, we can use constant length array for space optimization.
[House Robber](https://leetcode.com/submissions/detail/44310441/)[Watch out do not mod input array during optimization],
[Climbing Stairs](https://leetcode.com/submissions/detail/44311114/),
[Best Time to Buy and Sell Stock](https://leetcode.com/submissions/detail/44315620/)(DP problem of Max-Diff with previous minValue)

* 2-D, limited look-back recursive relation, we can use 1D linear array for space optimization, but with optimized space reset the element first before any self-add (+=/ *=) operation.
[Unique Paths](https://leetcode.com/submissions/detail/44313103/),
[Unique Paths ii](https://leetcode.com/submissions/detail/44313785/)

