# Problem List
[Problems](https://leetcode.com/tag/string/)

# Previous Bugs
1. [ZigZag Conversion](https://leetcode.com/submissions/detail/46168519/): forgot to initialize array of StringBuilders [GOOD: use array of stringBuilders and mod]
2. [Longest Common Prefix](https://leetcode.com/submissions/detail/46166154/): forgot to break from first non-equal character
3. [Basic Calculator II](https://leetcode.com/submissions/detail/33288862/): SKIPPED, Post-fix expression with +-*/
4. [Compare Version Numbers](https://leetcode.com/submissions/detail/46255247/): multiple version number dot? Range within Integer? Integer comparison or Lexical comparison?
5. [Text Justification](https://leetcode.com/submissions/detail/46260971/): single word not end of line, empty string word (There was also a bug in writing spaces for normal lines) **Worth revisiting all edge cases**; pass total spaces info to serialize function, how to deal with single word?
  * [Solution](https://leetcode.com/submissions/detail/54117526/): distinguish between consumed/required, **Remember to upate required when create new str**. 
6. [Read N Characters Given Read4](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/read_n_characters_given_read4)
7. [One Edit Distance](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/one_edit_distance): special optimization for one difference, make sure left is always greater than right **REDO**
  1.  Different with [Edit Distance](https://leetcode.com/submissions/detail/44661213/), overkill will TLE

# Notes
1. [Count and Say](https://leetcode.com/submissions/detail/46160631/): first element and last element: key/count
2. [Length of Last Word](https://leetcode.com/submissions/detail/46158871/): find start of a word, and find end of word of the last start of a word.
3. Palindromic Problems Summary: 
  1. [Longest Palindromic Substring](https://leetcode.com/submissions/detail/46163284/): should tagged as DP. Basic DP problem
    * This problem can extend to **Longest Palindromic Subsequence**, similar structure DP problem, very similar to LCS.
  2.  [Palindrome Partitioning (similar as minCut)] (https://leetcode.com/submissions/detail/44974003/)
    * *build palindrome table has to use length as outer loop variable*
    1. [Palindrome Partitioning II](https://leetcode.com/submissions/detail/44674756/)
      * use reverse direction to facilitate calculation.

4. Palindromic Problems Summary: 
  1. [Longest Palindromic Substring](https://leetcode.com/submissions/detail/46163284/): should tagged as DP. Basic DP problem
    * This problem can extend to **Longest Palindromic Subsequence**, similar structure DP problem, very similar to LCS.
  2.  [Palindrome Partitioning (similar as minCut)] (https://leetcode.com/submissions/detail/44974003/)
    * *build palindrome table has to use length as outer loop variable* 
    1. [Palindrome Partitioning II](https://leetcode.com/submissions/detail/44674756/)
      * use reverse direction to facilitate calculation.
  3. [Shortest Palindrome](https://leetcode.com/submissions/detail/46249961/): TLE for DP or naive Palindrome solution. C version of naive implementation pass. Could leverage KMP prefix. SKIPPED.
  4. [Palindrome Permutation](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/palindrome_permutation): count + problem solving
    *.  [Palindrome Permutation II](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/palindrome_partitioning_ii): Check if there is any + Generate Half (then create mirror and add middle character); generating permutations needs recursive and remember to remove duplicates with set; reverse string remember to leverage StringBuilder.
  5. [Palindrome Number](https://leetcode.com/submissions/detail/45522797/)
    * Do it in-place: reverse(int n) and compare if it is the same
    * reverse(int n) very similar used in atoi, mod/div/multiply
    * consider neg/overflow etc; needs to use long type
    * reverse(int n) is another interesting problem
  6. [Palindrome Linked List](https://leetcode.com/submissions/detail/42626618/) [linear time, constant space?]
    * Similar idea as Palindrome Number, but need to do it in place.
    * Need to leverage reverse linked list by half and skip middle node.
    * [Good Implementation](https://leetcode.com/submissions/detail/45987759/): check length + (reverse only small half)  **Keep track of how many reversed, need to skip one or not, easy to follow the loop**
  7. [Valid Palindrome](https://leetcode.com/submissions/detail/45981674/): 
    * **MEETING Pointers**, skip invalid ones, match ignore cases
    * break from the first not match.

5. Palindrome Cont.: Reverse Summary 
  1. [Reverse Words in a String](https://leetcode.com/submissions/detail/46251322/): Trailing/prefixing empty spaces? Multiple spaces between words? Use string split functions. Reverse all and then reverse each word.
    1. [Reverse Words in a String II](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/reverse_words_in_a_string_ii): no trailing/prefix empty spaces and multi-spaces, do it in place
  3. [Rotate Array](https://leetcode.com/submissions/detail/46340959/): special trick of using reverse O(1) space; make sure k is positive and smaller than total size.

6. [Read N Characters Given Read4](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/read_n_characters_given_read4): uses index from i to n, and pull from read4() if necessary.**REDO**
  1.  [Read N Characters Given Read4 II - Call multiple times](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/read_n_characters_given_read4_ii_call_multiple_times): uses global variable to maintain status
  2.  [Flatten 2D Vector](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/flatten_2d_vector): Similar but this problem can have multiple leading empty vectors but Read4 empty means finished.