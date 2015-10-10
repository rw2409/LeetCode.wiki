# Problem List
[Problems](https://leetcode.com/tag/linked-list/)

# Core Problems
1.<https://leetcode.com/problems/reverse-nodes-in-k-group/>

# Previous Bugs
1. Add Two Numbers: <https://leetcode.com/submissions/detail/42327108/>
1. Merge k Sorted Lists: <https://leetcode.com/submissions/detail/42561979/> [PriorityQueue]

# Notes
* Create a [Dummy Header](https://github.com/rw2409/LeetCode/blob/master/algo/src/wr/leetcode/algo/add_two_numbers/Solution.java#L11) (with two pointers helper and ret, helper moves as list is being appended); When a problem involves removal/modification, head to list could be changed, therefore always need a dummy head.

* Null cannot initiate a stream

* TEST CASE: Null, single node, multiple nodes
