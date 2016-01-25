# Problem List
[Problems](https://leetcode.com/tag/backtracking/)

1.  Base condition
2.  Recursive to smaller problem and add on top of subproblem solutions, remember to **reduce duplicates** in merging solutions from different sub-solutions.
3.  If reusing the same data structure across sub-problems, needs to **reset**!
4.  Sometimes requires pre-build dp tables or leverages efficient data structures like trie.

# Previous Bugs
1. Integer.parseInt() will throw exception on empty string: [Restore IP Addresses](https://leetcode.com/submissions/detail/44882060/) [**Good strategy to test trailing prefix zeros**]
2. Concatenating binary representation of integers: [Gray Code] (https://leetcode.com/submissions/detail/44879933/)[**use bit shift operations**]
3. [Word Search II(list of words)](https://leetcode.com/submissions/detail/44989492/): [Array as visited map is more performant, remember to use set to avoid duplicates, try to avoid copy from set to list when unnecessary]
4.  [Palindrome Partitioning (similar as minCut)] (https://leetcode.com/submissions/detail/44974003/)[build palindrome table has to use length as outer loop variable]
5.  [Word Ladder II](https://leetcode.com/submissions/detail/44983858/): forgot to add words; tuning the BFS procedure to **enqueue only once** for every nodes.
    1.  [Word Ladder](https://leetcode.com/submissions/detail/51690831/): length instead of edges, **using StringBuilder to replace characters at specific index, but remember to reset it back!**

6.  [Word Pattern II](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/word_pattern_ii): recursive using back-tracking, remember to **reset** shared premise data across different sub problems. Pattern has been reduced by 1 for sub-problem, be careful in calculating valid recursive length in recursive call.

# Notes
1. Bigger problem built on top of smaller problem using return value.
  1.  [Generate Parentheses](https://leetcode.com/submissions/detail/44727517/):[left/right sub different, merge and build on top]
  2.  [Letter Combinations of a Phone Number](https://leetcode.com/submissions/detail/44725921/):Be careful about base condition empty input, and digits maps to no character.
  3.  [Permutations](https://leetcode.com/submissions/detail/44731252/):Be careful about base condition V.S empty input.
  4.  [Permutations II](https://leetcode.com/submissions/detail/44733171/):Reduce duplicates: using set to filter.
  5.  [Subsets](https://leetcode.com/submissions/detail/44873968/):Be careful about base condition V.S empty input.
  6.  [Subsets II](https://leetcode.com/submissions/detail/44874208/):Reduce duplicates: using set to filter.
  7.  [Combinations](https://leetcode.com/submissions/detail/44872782/): Be careful about base condition V.S empty input; Uses base function and Rec function.
  8.  [Restore IP Addresses](https://leetcode.com/submissions/detail/44882060/): Recursive based on split point. Recursive to next level only when current split is valid.
  9.  [Gray Code](https://leetcode.com/submissions/detail/44879933/): like combination
  10. [Generalized Abbreviation](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/generalized_abbreviation): **Modeling as backtracking** is abit hard, also merge with previous character logic is subtle.

2. Combination Sum: Sort candidates, check target 0, and subCandidate size; input target 0 and recursive target 0 is different! **Worth REDO**
  1.  [Combination Sum](https://leetcode.com/submissions/detail/44759505/): less candidates and/or smaller target
  2.  [Combination Sum II](https://leetcode.com/submissions/detail/44762781/): less candidate or smaller target 
  3.  [Combination Sum III](https://leetcode.com/submissions/detail/44767089/): less candidate or smaller target and also check size of k 
  4.  [Factor Combinations](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/factor_combinations): similar problem, be careful about the boundary 2... i*i <=n, and the condition of merge



3. Chess board Problems:
  1.  [Sudoku Solver](https://leetcode.com/submissions/detail/43310723/): as there is only one solution therefore we can use a second boolean recursive function to recursively place solution.
  2.  [N-Queens](https://leetcode.com/submissions/detail/44738996/): use returned board positions to aggregate sub solutions: when row number is last line build empty of list.
  3.  [N-Queens II](https://leetcode.com/submissions/detail/44738692/): use returned int to aggregate sub solutions: when row number is last line return 1.

4. Chess board Problems extensions: Word Search [maintains three variables: path, pos, visited and board range]
  1.  [Word Search](https://leetcode.com/submissions/detail/44884653/)
  2.  [Word Search II(list of words)](https://leetcode.com/submissions/detail/44989492/): puts words into trie, recursive only with viable prefix. (Array as visited map is more performant, remember to use set to avoid duplicates)

5. Word cut [maintains current Index, and valid substring table]
  1.  [Word Break II] (https://leetcode.com/submissions/detail/44679631/)[check vocabulary to optimize, use substring style table to index]
  2.  [Palindrome Partitioning (similar as minCut)] (https://leetcode.com/submissions/detail/44974003/)[**build palindrome table has to use length as outer loop variable**]
  3.  [Word Pattern II](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/word_pattern_ii): recursive using back-tracking, remember to reset shared premise data across different sub problems.
 
6. Ultimate Graph + backtracking problem [Word Ladder II](https://leetcode.com/submissions/detail/44983858/)[DFS+BFS+BFS tunning]
  1.  use hashtable to store source list information and use DFS to retrieve all paths
  2.  tuning the BFS procedure to **enqueue only once** for every nodes.
  3.  Could be updated to find all paths from one node to another nodes for given graph.

7. [Permutation Sequence](https://leetcode.com/submissions/detail/44771893/): find sequence number using mod by permutation size.

8. [Additive Number](https://leetcode.com/submissions/detail/46639101/): basically use first two split (backtracking) to determine the sequence,  and probe future sequences **REDO**

9. Guarantee To Win Problem: GuaranteeToWin: for any in iteration if there is not GuaranteeToWin
  1.  [Flip Game II](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/flip_game_ii): Memoization can pass 
    1.  [Flip Game](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/flip_game): Simple String Iteration
  2.  [Nim Game](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/nim_game): Space Limit exceeds even with Memoization, needs to find out Math formula pattern.