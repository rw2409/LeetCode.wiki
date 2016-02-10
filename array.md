# Problem List
[Problems](https://leetcode.com/tag/array/)

# Previous Bugs
1.  [Spiral Matrix](https://leetcode.com/submissions/detail/46441849/):watch out for boundary use n-1 instead of n
2.  [Majority Element II](https://leetcode.com/submissions/detail/46431819/): Concurrent iterating set, duplicates caused by bad way to add to result **WORTH REDO**
3.  [First Missing Positive](https://leetcode.com/submissions/detail/46428675/): check for null **AND** not empty instead of **OR**: in-place solution is another **swap trick** **Leverage index to value map!** **REDO!!!**
4.  [Missing Ranges](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/missing_ranges): last element is n-1 instead of n
5.  [Find the Celebrity](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/find_the_celebrity): find the candidate, but needs two validation!!!
6.  [Shortest Word Distance](https://leetcode.com/submissions/detail/51432727/): optimal should leverage find minimum distance between two sorted lists.

# Notes
1.  Simple Loop Iterative:[Pascal's Triangle](https://leetcode.com/submissions/detail/46348976/);[Pascal's Triangle II](https://leetcode.com/submissions/detail/46350199/)

2.  Maintains continous property during loop: (special first/last element)
[Summary Ranges](https://leetcode.com/submissions/detail/46347668/) simialr as 
  1.  [Missing Ranges](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/missing_ranges): good catch for duplicated elements and when there is no ranges from array, **Worth REDO**
  2.  [Count and Say](https://leetcode.com/submissions/detail/46160631/)
  3.  [Length of Last Word](https://leetcode.com/submissions/detail/46158871/)

3.  [Rotate Array](https://leetcode.com/submissions/detail/46340959/): special trick of using reverse O(1) space; make sure k is positive and smaller than total size.

4.  [Product of Array Except Self](https://leetcode.com/submissions/detail/46345535/): special trick of using single variable to multiply everything, and keep in output array as Left-Multiplies/Right-Multiplies except itself. Similar with  [Trapping Rain Water](https://leetcode.com/submissions/detail/46027130/)

5.  2D array update in place trick:
  1.  [Game of Life](https://leetcode.com/submissions/detail/46352397/): Binary result with int data type, could use encoding/decoding in place. (certain bits in binary/decimal used for prev/next)
  2.  [Set Matrix Zeroes](https://leetcode.com/submissions/detail/46344435/): Int result with int data type, could not use encoding. Based on problem property(row, col) we can employ first row/col as a trick for O(m+n) solution.
    * further optimization could be done with in-place solution (first column/row as buffer) and two variables. Each variable represents firstRow impact on firstCol and firstCol impacts on firstRow

6.  Spiral Matrix Traversal of 2D matrix; watch out for boundary use n-1 instead of n!
  1.  [Rotate Image](https://leetcode.com/submissions/detail/46439070/): nice impl; left-upper coordinate and index on spiral line
  2.  [Spiral Matrix II](https://leetcode.com/submissions/detail/46440969/): Reverse of 1; watch out for 1-by-1 matrix special case: do not loop on spiral line
  3.  [Spiral Matrix](https://leetcode.com/submissions/detail/46441849/): Watch out for case whether width or heigh is finished first, check the other

7.  [Majority Element II](https://leetcode.com/submissions/detail/46431819/): similar idea as [Majority Element](https://leetcode.com/submissions/detail/44050021/), but only reduce with other 2 different chars. Some additional check validation needed as well!!**WORTH REDO**
  1.  Similar with [Find the Celebrity](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/find_the_celebrity): every comparison reduces the problem by 1

8.  [Next Permutation](https://leetcode.com/submissions/detail/46437005/): good problem solving, find bigger after smaller; (but which bigger? smallest bigger! what if no bigger?), sort using examples.

