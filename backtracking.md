# Problem List
[Problems](https://leetcode.com/tag/backtracking/)
1.  Base condition
2.

# Previous Bugs
1. TBD: [Name](LINK) [**REDO?**]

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

2. Combination Sum: Sort candidates, check target 0, and subCandidate size; input target 0 and recursive target 0 is different! **Worth REDO**
  1.  [Combination Sum](https://leetcode.com/submissions/detail/44759505/): less candidates and/or smaller target
  2.  [Combination Sum II](https://leetcode.com/submissions/detail/44762781/): less candidate or smaller target 
  3.  [Combination Sum III](https://leetcode.com/submissions/detail/44767089/): less candidate or smaller target and also check size of k 

3. Chess board Problems:
  1.  [Sudoku Solver](https://leetcode.com/submissions/detail/43310723/): as there is only one solution therefore we can use a second boolean recursive function to recursively place solution.
  2.  [N-Queens](https://leetcode.com/submissions/detail/44738996/): use returned board positions to aggregate sub solutions: when row number is last line build empty of list.
  3.  [N-Queens II](https://leetcode.com/submissions/detail/44738692/): use returned int to aggregate sub solutions: when row number is last line return 1.

4. [Permutation Sequence](https://leetcode.com/submissions/detail/44771893/): find sequence number using mod by permutation size.

  