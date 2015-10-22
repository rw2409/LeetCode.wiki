# Problem List
[Problems](https://leetcode.com/tag/tree/)

# Previous Bugs
1. Word Search II: <https://leetcode.com/submissions/detail/43142719/> [Array Implementation ]

# Notes
## Tree Traversal
* In-Order/Post-Order/Pre-Order: Recursive + Iterative using Stack <https://github.com/rw2409/LeetCode/wiki/stack>
* Level-Order/Zig-Zag: [BFS](http://www.cnblogs.com/easonliu/p/4454213.html),
[double buffer](https://leetcode.com/submissions/detail/42723837/),
[Level-Order-Bottom](https://leetcode.com/submissions/detail/43712721/)
* Recover from Inorder and [Post-Order](https://leetcode.com/submissions/detail/43621301/) or [Pre-Order](https://leetcode.com/submissions/detail/43619306/), not necessarily BST. If BST, could leverage binary search to speedup
* [Recover swapped notes](https://leetcode.com/submissions/detail/24312420/)

## Single Tree Recursive:
* information pass: top-down [Validate Binary Search Tree](https://leetcode.com/submissions/detail/43516304/)
* information pass: bottom-up
[Maximum Depth of Binary Tree](https://leetcode.com/submissions/detail/43517457/),
[Minimum Depth of Binary Tree](https://leetcode.com/submissions/detail/43623294/)(different with maxDepth)
* bottom-up: different left/right child tree
[Unique Binary Search Trees](https://leetcode.com/submissions/detail/43518992/), 
[Unique Binary Search Trees II](https://leetcode.com/submissions/detail/43521439/)
(Watch out for the copy behavior and case when n == 0 or 1)

## Two-Tree Comparison:
* Recursive--check for null root (single, both, none):
[Same Tree](https://leetcode.com/submissions/detail/33293055/)
and [Symmetric Tree](https://leetcode.com/submissions/detail/43514983/)