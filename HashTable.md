# Problem List
[Problems](https://leetcode.com/tag/hash-table/)

# Previous Bugs
1. Longest Substring Without Repeating Characters: <https://leetcode.com/submissions/detail/43298286/>
1. Group Anagrams: <https://leetcode.com/submissions/detail/43304171/>
1. 4SUM: <https://leetcode.com/submissions/detail/43316374/>
1. Duplicates check: <https://leetcode.com/submissions/detail/43319113/>
1. Max Points on a Line: [Origin? and where to put map?](https://leetcode.com/submissions/detail/43320851/), [max instead of sum](https://leetcode.com/submissions/detail/51710043/)

1. Happy Number: <https://leetcode.com/submissions/detail/30798051/> [Practice]
1. Minimum Window Substring: <https://leetcode.com/submissions/detail/43370543/>
1. Repeated DNA Sequences: <https://leetcode.com/submissions/detail/43379601/>
1. Count Primes: <https://leetcode.com/submissions/detail/30801678/> [UNDRE STAND the mark-off algorithm]
1. Substring with Concatenation of All Words <https://leetcode.com/submissions/detail/43409059/>
1. [Sparse Matrix Multiplication](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/sparse_matrix_multiplication)**REDO? Map of Map to save even further space, use transpose to have reusable code**
1. [Unique Word Abbreviation](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/unique_word_abbreviation)**Understand the problem, implementation has some minorBug REDO**
1.  [Shortest Word Distance II](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/shortest_word_distance_iii): BUG: forgot to put to map

# Notes
* [SUDOKU column mapping using 3-d array](https://leetcode.com/submissions/detail/43307925/)[SUDOKU SOLVER RECURRSIVE](https://leetcode.com/submissions/detail/43310723/)
* [Word Pattern](https://leetcode.com/problems/word-pattern/) and [Isomorphic Strings]
(https://leetcode.com/problems/isomorphic-strings/) same problem: Map + Set + length match
  *  [Word Pattern II](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/word_pattern_ii): recursive using back-tracking, remember to reset shared premise data across different sub problems.

* [H-Index-unsorted-sol1](https://leetcode.com/submissions/detail/43415455/), see H-Index2 for binary search on sorted input solution
* [Fraction to Recurring Decimal](https://leetcode.com/submissions/detail/43420188/) Emulating dividing
* When dealing with Anagrams, try to sort words first, typically will make code easier:
   [Valid Anagram](https://leetcode.com/submissions/detail/41419770/), [Group Anagrams](https://leetcode.com/submissions/detail/43304171/)
* Simple HashCode count: [Bulls and Cows](https://leetcode.com/submissions/detail/46618924/)

# Usage:
1.  Counting
  1.  [Longest Substring with At Most Two Distinct Characters](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/longest_substring_with_at_most_two_distinct_characters): count of occurances
  2.  [Palindrome Permutation](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/palindrome_permutation): count + problem solving
    1.  [Palindrome Permutation II](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/palindrome_partitioning_ii): Check if there is any + Generate Half (then create mirror and add middle character); generating permutations needs recursive and remember to remove duplicates with set; reverse string remember to leverage StringBuilder.

  3.  [Two Sum III - Data structure design](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/two_sum_iii_data_structure_design): count + equal pair check!!

2.  Mapping/Mirror identity relation
  1.  [Group Shifted Strings](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/group_shifted_strings): group identity, watch out for shifting out of range; attention to requirements of sorting
  2.  [Strobogrammatic Number](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/strobogrammatic_number): pair, two meet pointers **BUG: forogt 0**
    1. [Strobogrammatic Number II](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/strobogrammatic_number_ii): leading 0s and one digit has bugs!!
    1.  [Strobogrammatic Number III](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/strobogrammatic_number_iii): follow up
  3. [Maximum Size Subarray Sum Equals k](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/maximum_size_subarray_sum_equals_k): O(N)solution: sum value is key, indexes are of the same group, needs to be sorted in reverse index sequence.

3.  Word Distance
  1.  [Shortest Word Distance](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/shortest_word_distance)
  2.  [Shortest Word Distance II](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/shortest_word_distance_ii): check requirement, same word same pos need to skip
  3.  [Shortest Word Distance II](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/shortest_word_distance_iii): BUG: forgot to put to map

4.  [Binary Tree Vertical Order Traversal](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/binary_tree_vertical_order_traversal): using O(N) heap to hold all properties for all nodes, and then sort by property (height, wdith_index, visit_order), use visit_order to break tie!
  *  Any better solution than O(N) space O(NLogN) using Hashtable?