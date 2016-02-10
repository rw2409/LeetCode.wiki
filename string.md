# Problem List
[Problems](https://leetcode.com/tag/string/)

# Previous Bugs
1. [ZigZag Conversion](https://leetcode.com/submissions/detail/46168519/): forgot to initialize array of StringBuilders [GOOD: use array of stringBuilders and mod]
2. [Longest Common Prefix](https://leetcode.com/submissions/detail/46166154/): forgot to break from first non-equal character
3. [Basic Calculator II](https://leetcode.com/submissions/detail/33288862/): SKIPPED, Post-fix expression with +-*/
4. [Compare Version Numbers](https://leetcode.com/submissions/detail/46255247/): multiple version number dot? Range within Integer? Integer comparison or Lexical comparison?
5. [Text Justification](https://leetcode.com/submissions/detail/46260971/): single word not end of line, empty string word (There was also a bug in writing spaces for normal lines) **Worth revisiting all edge cases**
6. [Read N Characters Given Read4](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/read_n_characters_given_read4)
7. [One Edit Distance](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/one_edit_distance): special optimization for one difference, make sure left is always greater than right **REDO**
  1.  Different with [Edit Distance](https://leetcode.com/submissions/detail/44661213/), overkill will TLE

# Notes
1. [Count and Say](https://leetcode.com/submissions/detail/46160631/): first element and last element: key/count
2. [Length of Last Word](https://leetcode.com/submissions/detail/46158871/): find start of a word, and find end of word of the last start of a word.
3. [Longest Palindromic Substring](https://leetcode.com/submissions/detail/46163284/): should tagged as DP. Basic DP problem
  1. This problem can extend to **Longest Palindromic Subsequence**, similar structure DP problem, very similar to LCS.
  1. [Shortest Palindrome](https://leetcode.com/submissions/detail/46249961/): TLE for DP or naive Palindrome solution. C version of naive implementation pass. Could leverage KMP prefix. SKIPPED.
  2.  [Palindrome Permutation](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/palindrome_permutation): count + problem solving
    1.  [Palindrome Permutation II](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/palindrome_partitioning_ii): Check if there is any + Generate Half (then create mirror and add middle character); generating permutations needs recursive and remember to remove duplicates with set; reverse string remember to leverage StringBuilder.

5. [Reverse Words in a String](https://leetcode.com/submissions/detail/46251322/): Trailing/prefixing empty spaces? Multiple spaces between words? Use string split functions. Reverse all and then reverse each word.
  1.  [Reverse Words in a String II](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/reverse_words_in_a_string_ii): no trailing/prefix empty spaces and multi-spaces, do it in place
6. [Read N Characters Given Read4](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/read_n_characters_given_read4): uses index from i to n, and pull from read4() if necessary.**REDO**
  1.  [Read N Characters Given Read4 II - Call multiple times](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/read_n_characters_given_read4_ii_call_multiple_times): uses global variable to maintain status
  2.  [Flatten 2D Vector](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/flatten_2d_vector): Similar but this problem can have multiple leading empty vectors but Read4 empty means finished.
