# Problem List
[Problems](https://leetcode.com/tag/stack/)

# Previous Bugs
1. Simplify Path: <https://leetcode.com/submissions/detail/42701646/>
2. Min Stack: <https://leetcode.com/submissions/detail/42815935/>

# Notes
* Using a stack keep track of a non-decreasing region(holes in between will be higher than both left/right neighbors):[Trapping Rain Water](https://leetcode.com/submissions/detail/26418788/),[Largest Rectangle in Histogram](https://leetcode.com/submissions/detail/42710773/),[Maximal Rectangle](https://leetcode.com/submissions/detail/42717637/)
  * [Maximal Square](https://leetcode.com/submissions/detail/53913127/): how to solve? Different from max rectang
  * **REDO** [Remove Duplicate Letters](https://leetcode.com/submissions/detail/48502436/): using stack to keep track of minimum characters so far. Together with dictionary counter.
  * [Create Maximum Number](https://leetcode.com/submissions/detail/49262078/): recursive + greedy, how to find the max number with size K in string?(leveraging stack to keep track of no increasing region)

* Using one or more stack to do iterative tree traversal:
[Binary Tree Inorder Traversal](https://leetcode.com/submissions/detail/42722223/),
[Binary Search Tree Iterator](https://leetcode.com/submissions/detail/42820642/),
[Binary Tree Preorder Traversal](https://leetcode.com/submissions/detail/42719115/),
[Binary Tree Postorder Traversal](https://leetcode.com/submissions/detail/42720376/)
  *  [Inorder Successor in BST](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/inorder_successor_in_bst)
    1.  Method1: O(N) time: in-order iterate and find next
    2.  Method2: O(LogN) time: use stack to keep track of biggers along path and check smallest bigger parents or smallest bigger child, similar as [Nearest K nodes](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/closest_binary_search_tree_value_ii) problem. But this solution cannot deal with duplicated nodes in BST
    3. In general, successor for 
      * General Binary Tree: if no parent pointer, O(N), otherwise O(h)
      * BST: does not require parent pointer, always O(h)

* While Zig-zag is using double buffer 
[Binary Tree Zigzag Level Order Traversal](https://leetcode.com/submissions/detail/42723837/)

* Reverse Polish expression ([Conversion Algorithm](http://csis.pace.edu/~wolf/CS122/infix-postfix.htm)) :
[Convert infix to postfix: Basic Calculator](https://leetcode.com/submissions/detail/33287588/) 
[Evaluate postfix: Evaluate Reverse Polish Notation](https://leetcode.com/submissions/detail/26422561/)

* Parentheses problems:
[Longest Valid Parentheses](https://leetcode.com/submissions/detail/44628669/) Stack solution to maintain unmatched characters, very similar with valid Parentheses problem. 1D DP solution exist as well.

* **REDO**[Verify Preorder Sequence in Binary Search Tree](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/verify_preorder_sequence_in_binary_search_tree):
  1.  Reuse array to simulate stack
  2.  use stack to keep track of min
  3.  Verify InOrder? just check it's sorted.
  4.  Verify PostOrder? reverse the input, check max instead of min, similar implementation as preorder

* **REDO** Close nodes in a BST 
  1.  [Single node](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/closest_binary_search_tree_value)
methods: only need to keep track of min distance along path. We can also use bigger/smaller stack to keep tack of all biggers/smallers
  2.  [Nearest K nodes](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/closest_binary_search_tree_value_ii) Two methods: O(N) time: iterate+heap; O(LogN) time: smaller/bigger stacks and iterative to prev/next
