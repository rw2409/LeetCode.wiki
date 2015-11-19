# Problem List
[Problems](https://leetcode.com/tag/array/)

# Previous Bugs
1. See BSF page for previous bugs

# Notes
1.  Simple Loop Iterative:[Pascal's Triangle](https://leetcode.com/submissions/detail/46348976/);[Pascal's Triangle II](https://leetcode.com/submissions/detail/46350199/)

2.  Maintains continous property during loop: (special first/last element)
[Summary Ranges](https://leetcode.com/submissions/detail/46347668/) simialr as 
  1.  [Count and Say](https://leetcode.com/submissions/detail/46160631/)
  2.  [Length of Last Word](https://leetcode.com/submissions/detail/46158871/)

3.  [Rotate Array](https://leetcode.com/submissions/detail/46340959/): special trick of using reverse O(1) space; make sure k is positive and smaller than total size.

4.  [Product of Array Except Self](https://leetcode.com/submissions/detail/46345535/): special trick of using single variable to multiply everything, and keep in output array as Left-Multiplies/Right-Multiplies except itself. Similar with  [Trapping Rain Water](https://leetcode.com/submissions/detail/46027130/)

5.  2D array update in place trick:
  1.  [Game of Life](https://leetcode.com/submissions/detail/46352397/): Binary result with int data type, could use encoding/decoding in place. (certain bits in binary/decimal used for prev/next)
  2.  [Set Matrix Zeroes](https://leetcode.com/submissions/detail/46344435/): Int result with int data type, could not use encoding. Based on problem property(row, col) we can employ first row/col as a trick for O(m+n) solution.