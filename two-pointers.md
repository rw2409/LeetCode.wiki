# Problem List
[Problems](https://leetcode.com/tag/two-pointers/)

# Previous Bugs
1. [Valid Palindrome](https://leetcode.com/submissions/detail/45981674/): always break from loop!**MEETING**

# Notes
1.  [Container With Most Water](https://leetcode.com/submissions/detail/45979704/): **why two pointers work?** Because the shorter edge will never possibly be part of a Max(it's already smaller than current), so it's always safe to discard it.**MEETING**

2.  Use two pointers to maintain boundaries in an array :
  1.  [Sort Colors](https://leetcode.com/submissions/detail/45945610/): use two pointers to track boundary of red/blue, swap. Applicable only to 3 colors.**FAST/SLOW**
  2.  [Move Zeroes](https://leetcode.com/submissions/detail/45982652/): use pointers as boundary **FAST/SLOW**

3. [Implement strStr()](https://leetcode.com/submissions/detail/45983932/): simple word for word match, use pointers as matched boundary **FAST/SLOW**