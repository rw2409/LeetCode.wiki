# Problem List
[Problems](https://leetcode.com/tag/bit-manipulation/)

# Previous Bugs
1. [Power of Two x&(x-1) == 0](https://leetcode.com/submissions/detail/32455928/): What about non positive?
2. [**Single Number III**](https://leetcode.com/submissions/detail/41717793/): split array into two groups by 1 bit in the xor. **REDO**
3. [Number of 1 Bits](https://leetcode.com/submissions/detail/45423015/): 
4. [Reverse Bits](https://leetcode.com/submissions/detail/45423863/): good for do ret shift first; Integer.SIZE
5. [Repeated DNA Sequences](https://leetcode.com/submissions/detail/45426264/): index start/end, **duplicated results**!!!
6. [Bitwise AND of Numbers Range](https://leetcode.com/submissions/detail/45431973/): use end to trade back to non zero start of range for each bit; how to generate leading 0xffff*; use bit-1 to add trailing 1s to the right of current bit  **REDO**!!!


# Notes
1.  [Majority Element](https://leetcode.com/submissions/detail/44050021/): Voting/canceling algorithm
2.  XOR properties: a^a = 0, a^0 = a
  1.  [Single Number](https://leetcode.com/submissions/detail/45416508/)
  2.  [Missing Number](https://leetcode.com/submissions/detail/41527352/)
  3.  [**Single Number III**](https://leetcode.com/submissions/detail/41717793/): split array into two groups by 1 bit in the xor. **REDO**
3.  Single Number extensions:
  1.  [Single Number II](https://leetcode.com/submissions/detail/45419897/): properties of each bit of sum value of all numbers?(considering they are three pairs, the solution is extensible to n pairs)

4. Count 1s or reverse bits: use &1 to get last bit; use >>> and test for 0 or shift for Integer.SIZE.

5. Encoding into string: [Repeated DNA Sequences](https://leetcode.com/submissions/detail/45426264/)

6. How to get right most 1 for given binary number: num & (-num) from [Binary Indexed Tree](http://www.hawstein.com/posts/binary-indexed-trees.html)

7. [Maximum Product of Word Lengths](https://leetcode.com/submissions/detail/48226750/):
  1.  Simple O(N^2) enumeration to test, cache length firstly
  2.  **How to use Bit Manipulation to optimize?**
