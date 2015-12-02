# Problem List
[Problems](https://leetcode.com/tag/stack/)

# Previous Bugs
1. Simplify Path: <https://leetcode.com/submissions/detail/42701646/>
2. Min Stack: <https://leetcode.com/submissions/detail/42815935/>

# Notes
* Using a stack keep track of a non-decreasing region(holes in between will be higher than both left/right neighbors):[Trapping Rain Water](https://leetcode.com/submissions/detail/26418788/),[Largest Rectangle in Histogram](https://leetcode.com/submissions/detail/42710773/),[Maximal Rectangle](https://leetcode.com/submissions/detail/42717637/)

* Using one or more stack to do iterative tree traversal:
[Binary Tree Inorder Traversal](https://leetcode.com/submissions/detail/42722223/),
[Binary Search Tree Iterator](https://leetcode.com/submissions/detail/42820642/),
[Binary Tree Preorder Traversal](https://leetcode.com/submissions/detail/42719115/),
[Binary Tree Postorder Traversal](https://leetcode.com/submissions/detail/42720376/)

* While Zig-zag is using double buffer 
[Binary Tree Zigzag Level Order Traversal](https://leetcode.com/submissions/detail/42723837/)

* Reverse Polish expression ([Conversion Algorithm](http://csis.pace.edu/~wolf/CS122/infix-postfix.htm)) :
[Convert infix to postfix: Basic Calculator](https://leetcode.com/submissions/detail/33287588/) 
[Evaluate postfix: Evaluate Reverse Polish Notation](https://leetcode.com/submissions/detail/26422561/)

* Parentheses problems:
[Longest Valid Parentheses](https://leetcode.com/submissions/detail/44628669/) Stack solution to maintain unmatched characters, very similar with valid Parentheses problem. 1D DP solution exist as well.

* [Verify Preorder Sequence in Binary Search Tree] **REDO**(https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/verify_preorder_sequence_in_binary_search_tree):
  1.  Reuse array to simulate stack
  2.  use stack to keep track of min
  3.  Verify InOrder? just check it's sorted.
  4.  Verify PostOrder? reverse the input, check max instead of min, similar implementation as preorder