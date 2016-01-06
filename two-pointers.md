# Problem List
[Problems](https://leetcode.com/tag/two-pointers/)

# Previous Bugs
1. [Valid Palindrome](https://leetcode.com/submissions/detail/45981674/): always break from loop!**MEETING**
2. [4Sum](https://leetcode.com/submissions/detail/45986329/): FORGOT to sort.
3. [Remove Duplicates from Sorted Array II](https://leetcode.com/submissions/detail/46015004/): ++count instead of count++
4. [3Sum Smaller](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/three_sum_smaller): **REDO/CHECK**: What happens when head/tail meets?

# Notes
1.  Container Problem:
  1.  [Container With Most Water](https://leetcode.com/submissions/detail/45979704/): **why two pointers work?** Because the shorter edge will never possibly be part of a Max(it's already smaller than current), so it's always safe to discard it.**MEETING**
  2.  [Trapping Rain Water](https://leetcode.com/submissions/detail/46027130/): different from the problem above in that middle points will affect result, but for 'Container With Most Water' only edge matters.
    1.  **TWO MAX ARRAY**: optimization on-top of n^2 double pointer solution
    2.  **Stack Solution**: [Sol1](https://leetcode.com/submissions/detail/46055525/) and [Sol2](https://leetcode.com/submissions/detail/26418788/): keep track of decreasing range

2.  Use two pointers to maintain boundaries in an array :
  1.  [Sort Colors](https://leetcode.com/submissions/detail/45945610/): use two pointers to track boundary of red/blue, swap. Applicable only to 3 colors.**FAST/SLOW**
    1.  [First Missing Positive](https://leetcode.com/submissions/detail/46428675/) is another similar **SWAP TRICK**

  2.  [Move Zeroes](https://leetcode.com/submissions/detail/45982652/): use pointers as boundary **FAST/SLOW**
  3.  [Merge Sorted Array](https://leetcode.com/submissions/detail/45986833/): use pointers to track size of un-merged sub-array, **TWO-ARRAY-POINTER** **REVERSE THINKING**
  4.  [Remove Element](https://leetcode.com/submissions/detail/45987316/): use pointers to track next-to-be processed element and swapped out target element **MEETING, SWAP**
  5.  [Remove Duplicates from Sorted Array](https://leetcode.com/submissions/detail/46013885/) and [Remove Duplicates from Sorted Array II](https://leetcode.com/submissions/detail/46015004/): **READ/WRITE** two pointers; [Remove Element](https://leetcode.com/submissions/detail/45987316/) Problem could be solved with read/write two pointers more easily.

3.  [Implement strStr()](https://leetcode.com/submissions/detail/45983932/): simple word for word match, use pointers as matched boundary **FAST/SLOW**

4.  X-Sum problem [sort + tow pointer Meet + subRangeRecursive + set to remove duplicates] **MEET pointers, this is faster, easier and more flexible than hashtable solution**
  0.  [Two Sum II - Input array is sorted](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/two_sum_ii_input_array_is_sorted): base case
  1.  [3Sum](https://leetcode.com/submissions/detail/45985285/): use set to remove duplicates, correct subArray
  2.  [4Sum](https://leetcode.com/submissions/detail/45986329/): double nested loop of the above
  3.  [3Sum Closest](https://leetcode.com/submissions/detail/45985809/): keep track of minDiff (in terms of abs value)
  4.  [3Sum Smaller](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/three_sum_smaller): **REDO/CHECK**: how to deal with bigger/smaller during pointers merging? 
  5.  [Two Sum III - Data structure design](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/two_sum_iii_data_structure_design): use hashTable is better since add is less expensive.


5.  Palindrome Problems:
  1.  [Valid Palindrome](https://leetcode.com/submissions/detail/45981674/): **MEETING Pointers**
  2.  [Palindrome Linked List](https://leetcode.com/submissions/detail/45987759/): check length + (reverse only small half)  **Reverse + COMPARE Pointers**

6.  **Fast/Slow** Pointers:
  1.  [Remove Nth Node From End of List](https://leetcode.com/submissions/detail/46008529/):to maintain distance k
  2.  [Linked List Cycle](https://leetcode.com/submissions/detail/46009400/): to detect cycle
  3.  [Better implementation of Linked List Cycle II](https://leetcode.com/submissions/detail/42667556/): check if fast pointer null instead of fast/slow equality
  4.  [Rotate List](https://leetcode.com/submissions/detail/46022149/): good implementation to maintain distance k, joining

7.  **TWO BUCKETS** [Partition List](https://leetcode.com/submissions/detail/46016378/)

8.  **TWO MOVING-BOUNDARY POINTERS**: keep max/min interval
  1.  [Longest Substring Without Repeating Characters](https://leetcode.com/submissions/detail/46024393/)
    1.  Extension: [Longest Substring with At Most Two Distinct Characters](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/longest_substring_without_repeating_characters)
  1.  [Minimum Size Subarray Sum](https://leetcode.com/submissions/detail/46025407/): for loop + inner while
    1.  Similar but different solution: [Maximum Size Subarray Sum Equals k](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/maximum_size_subarray_sum_equals_k): cannot apply two pointers, need to use hashtable. Hashtable is good for specific sum value K.
    1.  Extension: [Minimum Window Substring](https://leetcode.com/submissions/detail/46034063/): condition check is a map comparison instead of simple integer, but idea is still the same

9. [Substring with Concatenation of All Words](https://leetcode.com/submissions/detail/46030769/): Not really use any two pointer solution. Just simply check substring with a word hist-gram