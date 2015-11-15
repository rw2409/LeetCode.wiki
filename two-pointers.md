# Problem List
[Problems](https://leetcode.com/tag/two-pointers/)

# Previous Bugs
1. [Valid Palindrome](https://leetcode.com/submissions/detail/45981674/): always break from loop!**MEETING**
2. [4Sum](https://leetcode.com/submissions/detail/45986329/): FORGOT to sort.
3. [Remove Duplicates from Sorted Array II](https://leetcode.com/submissions/detail/46015004/): ++count instead of count++
4. 

# Notes
1.  [Container With Most Water](https://leetcode.com/submissions/detail/45979704/): **why two pointers work?** Because the shorter edge will never possibly be part of a Max(it's already smaller than current), so it's always safe to discard it.**MEETING**

2.  Use two pointers to maintain boundaries in an array :
  1.  [Sort Colors](https://leetcode.com/submissions/detail/45945610/): use two pointers to track boundary of red/blue, swap. Applicable only to 3 colors.**FAST/SLOW**
  2.  [Move Zeroes](https://leetcode.com/submissions/detail/45982652/): use pointers as boundary **FAST/SLOW**
  3.  [Merge Sorted Array](https://leetcode.com/submissions/detail/45986833/): use pointers to track size of un-merged sub-array, **TWO-ARRAY-POINTER** **REVERSE THINKING**
  4.  [Remove Element](https://leetcode.com/submissions/detail/45987316/): use pointers to track next-to-be processed element and swapped out target element **MEETING, SWAP**
  5.  [Remove Duplicates from Sorted Array](https://leetcode.com/submissions/detail/46013885/) and [Remove Duplicates from Sorted Array II](https://leetcode.com/submissions/detail/46015004/): **READ/WRITE** two pointers; [Remove Element](https://leetcode.com/submissions/detail/45987316/) Problem could be solved with read/write two pointers more easily.


3.  [Implement strStr()](https://leetcode.com/submissions/detail/45983932/): simple word for word match, use pointers as matched boundary **FAST/SLOW**

4.  X-Sum problem [sort + tow pointer Meet + subRangeRecursive + set to remove duplicates] **MEET pointers, this is faster, easier and more flexible than hashtable solution**
  1.  [3Sum](https://leetcode.com/submissions/detail/45985285/): use set to remove duplicates, correct subArray
  2.  [4Sum](https://leetcode.com/submissions/detail/45986329/): double nested loop of the above
  3.  [3Sum Closest](https://leetcode.com/submissions/detail/45985809/): keep track of minDiff (in terms of abs value)

5.  Palindrome Problems:
  1.  [Valid Palindrome](https://leetcode.com/submissions/detail/45981674/): **MEETING Pointers**
  2.  [Palindrome Linked List](https://leetcode.com/submissions/detail/45987759/): check length + (reverse only small half)  **Reverse + COMPARE Pointers**

6.  **Fast/Slow** Pointers:
  1.  [Remove Nth Node From End of List](https://leetcode.com/submissions/detail/46008529/):to maintain distance k
  2.  [Linked List Cycle](https://leetcode.com/submissions/detail/46009400/): to detect cycle
  3.  [Better implementation of Linked List Cycle II](https://leetcode.com/submissions/detail/42667556/): check if fast pointer null instead of fast/slow equality
  4.  [Rotate List](https://leetcode.com/submissions/detail/46022149/): good implementation to maintain distance k, joining

7.  **TWO BUCKETS** [Partition List](https://leetcode.com/submissions/detail/46016378/)