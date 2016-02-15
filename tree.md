# Problem List
[Problems](https://leetcode.com/tag/tree/)

# Previous Bugs
1. [Balanced Binary Tree](https://leetcode.com/submissions/detail/43715286/), watch for definition of balanced.
1. [Path Sum: definition of path](https://leetcode.com/submissions/detail/43724806/)
1. [Path Sum ii: order of parent/child nodes](https://leetcode.com/submissions/detail/43727560/)
1. [Populating Next Right Pointers in Each Node](https://leetcode.com/submissions/detail/43731707/),
  * [Populating Next Right Pointers in Each Node II](https://leetcode.com/submissions/detail/43733100/) worth redoing: **from right to left** to avoid null check, **use conditional operation** to avoid null check.
1. [Count Complete Tree Nodes](https://leetcode.com/submissions/detail/43913103/) Algorithm and bug
1. [Binary Tree Maximum Path Sum](https://leetcode.com/submissions/detail/53511619/):MetaData (**For null node: pathSum use max negative, singlePath use 0**)

# Notes
## Tree Traversal
* In-Order/Post-Order/Pre-Order: Recursive + Iterative using Stack <https://github.com/rw2409/LeetCode/wiki/stack>       
[Serialize and Deserialize Binary Tree](https://leetcode.com/submissions/detail/51559819/): Pre-Order or Post-Order is useful.

* Level-Order/Zig-Zag: [BFS](http://www.cnblogs.com/easonliu/p/4454213.html),
[double buffer](https://leetcode.com/submissions/detail/42723837/),
[Level-Order-Bottom](https://leetcode.com/submissions/detail/43712721/),
[Binary Tree Right Side View](https://leetcode.com/submissions/detail/43833413/)

* Recover from Inorder and [Post-Order](https://leetcode.com/submissions/detail/43621301/) or [Pre-Order](https://leetcode.com/submissions/detail/43619306/), not necessarily BST. If BST, could leverage binary search to speedup

* [Recover swapped notes](https://leetcode.com/submissions/detail/24312420/)

* [Flatten Binary Tree to Linked List(connect after recursive calls)](https://leetcode.com/submissions/detail/43729931/)
  * Do rightChild first and then leftChild.
* [Kth Smallest Element in a BST](https://leetcode.com/submissions/detail/43821396/)

* [Binary Tree Vertical Order Traversal](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/binary_tree_vertical_order_traversal): using O(N) heap to hold all properties for all nodes, and then sort by property (height, wdith_index, visit_order), use visit_order to break tie!
  *  Any better solution than O(N) space O(NLogN) using Hashtable?

## Single Tree Recursive:
* information pass: top-down
[Validate Binary Search Tree](https://leetcode.com/submissions/detail/43516304/)
,[Path Sum](https://leetcode.com/submissions/detail/43724806/)
,[Path Sum ii](https://leetcode.com/submissions/detail/43727560/)

* information pass: bottom-up (watch out for recursive base is leaf node or null node)
[Maximum Depth of Binary Tree](https://leetcode.com/submissions/detail/43517457/)
,[Minimum Depth of Binary Tree](https://leetcode.com/submissions/detail/43623294/)(different with maxDepth)
,[Binary Tree Paths](https://leetcode.com/submissions/detail/43815902/)
,[Sum Root to Leaf Numbers](https://leetcode.com/submissions/detail/43824640/) (no naive simple recursive)
,[Binary Tree Maximum Path Sum](https://leetcode.com/submissions/detail/53511619/):MetaData (For null node: pathSum use max negative, singlePath use 0 )
,[Binary Tree Longest Consecutive Sequence](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/longest_consecutive_sequence):MetaData
,[Count Univalue Subtrees](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/count_univalue_subtrees):MetaData


* bottom-up: different left/right child tree
[Unique Binary Search Trees](https://leetcode.com/submissions/detail/43518992/), 
[Unique Binary Search Trees II](https://leetcode.com/submissions/detail/43521439/),
(Watch out for the copy behavior and case when n == 0 or 1)

* [Lowest Common Ancestor of a Binary Search Tree](https://leetcode.com/submissions/detail/43827770/)
  *  [**Lowest Common Ancestor of a Binary Tree**](https://leetcode.com/submissions/detail/32963014/)(return value of the recursive function has actually changed!) [Recent solution](https://leetcode.com/submissions/detail/32963014/)

[Count Complete Tree Nodes](https://leetcode.com/submissions/detail/43913103/)
  *  Tree Transform: [Binary Tree Upside Down](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/binary_tree_upside_down): figure out the right transform and do it from child to parent! **REDO**


* bottom-up: Modification
[Invert Binary Tree](https://leetcode.com/submissions/detail/43833971/)


## Two-Tree Comparison:
* Recursive--check for null root (single, both, none):
[Same Tree](https://leetcode.com/submissions/detail/33293055/)
and [Symmetric Tree](https://leetcode.com/submissions/detail/43514983/)
  *  [Symmetric Tree](https://leetcode.com/submissions/detail/43514983/): NonRecursive solution: using BFS