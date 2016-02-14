# Problem List
[Problems](https://leetcode.com/tag/linked-list/)

# Previous Bugs
1. Add Two Numbers: <https://leetcode.com/submissions/detail/42327108/>
1. Merge k Sorted Lists: <https://leetcode.com/submissions/detail/42561979/> [PriorityQueue]
1. Reverse Nodes in k-Group: <https://leetcode.com/submissions/detail/42599726/> [Recursion || iterative]
1. Rotate List: <https://leetcode.com/submissions/detail/42603511/>
1. Remove Duplicates from Sorted List: <https://leetcode.com/submissions/detail/42606974/>
1. [Palindrome Linked List](https://leetcode.com/submissions/detail/42626618/) [linear time, constant space?]
  1.    [Good Implementation](https://leetcode.com/submissions/detail/45987759/): check length + (reverse only small half)  **Keep track of how many reversed, need to skip one or not, easy to follow the loop**
1. Convert Sorted List to Binary Search Tree: <https://leetcode.com/submissions/detail/42628339/>
1. Sort List: <https://leetcode.com/submissions/detail/42678129/> **DOUBLE BUG**
2. [Odd Even Linked List](https://leetcode.com/submissions/detail/50971965/): bug for dealing with second half.

# Notes
* Create a [Dummy Header](https://github.com/rw2409/LeetCode/blob/master/algo/src/wr/leetcode/algo/add_two_numbers/Solution.java#L11) (with two pointers helper and ret, helper moves as list is being appended); When a problem involves removal/modification, head to list could be changed, therefore always need a dummy head. Be aware of the difference using dummy header to add new node in sequence or reverse sequence.

* Two pointer [fast, slow] for [rotate-list](https://leetcode.com/problems/rotate-list/) and [remove-nth-node-from-end-of-list](https://leetcode.com/problems/remove-nth-node-from-end-of-list/). Watch for N is greater than length of the list and N is equal to 0.

* Null cannot initiate a stream

* Sorting differences: Bubble, Selection, Insertion

* TEST CASE: Null, single node, multiple nodes

* [Index table](https://www.dropbox.com/sc/c3z8k533to21ivx/AADxn8M5lU-lR-Ndr5WysE1ja)

* find n indexed (starting with 0) node of list:
`
List node = header;
for ( int i = 0; i < n; ++i) { node = node.next}; node is the n indexed node now.
`
* [Reverse Nodes in k-Group](https://leetcode.com/submissions/detail/53470270/): watch out for hasMorethanK implementation; using two helpers, one for entire list the other for group/pair of k. remember to advance helper of entire list after connecting with group helper.
  * [Swap Nodes in Pairs](https://leetcode.com/submissions/detail/53468453/): very similar, 