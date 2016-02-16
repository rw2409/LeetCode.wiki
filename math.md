# Problem List
[Problems](https://leetcode.com/tag/math/)

# Previous Bugs
1.  [Plus One](https://leetcode.com/submissions/detail/45618509/): reset value at each iteration
2.  [Happy Number](https://leetcode.com/problems/happy-number/) **REDO**
3.  [Rectangle Area](https://leetcode.com/submissions/detail/45719657/) **REDO**
4.  [Factorial Trailing Zeroes](https://leetcode.com/submissions/detail/45721975/): Overflow
5.  [Count Primes](https://leetcode.com/submissions/detail/45726660/): should not multiply only primes, mod with primes by not multiply by only primes.
6.  [Number of Digit One](https://leetcode.com/submissions/detail/45732494/): **REDO**: do not over complicate it.
7.  [Excel Sheet Column Title](https://leetcode.com/submissions/detail/45816666/): **REDO**: rewrite values using the representation with 26
8.  [Integer to English Words](https://leetcode.com/submissions/detail/45824419/): block may contains empty string which can cause extra spaces. Use Collectors.joinning() to join strings.
9.  [Fraction to Recurring Decimal](https://leetcode.com/submissions/detail/45828703/):  **REDO**, check bug in link
10. [Strobogrammatic Number II](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/strobogrammatic_number_ii): Number should have no leading 0s; pairs should include 0; one digit match should not contain 6 with 9

# Notes
1.  Same DataType value change: watch out for overflow, can use bigger data type say Long
  1.  [Reverse Integer](https://leetcode.com/submissions/detail/45521089/)
  2.  [Palindrome Number](https://leetcode.com/submissions/detail/45522797/): requirements for neg? can test itself with its reverse
  3.  [Happy Number](https://leetcode.com/submissions/detail/30798051/): overflow caused by square.
  4.  [Factorial Trailing Zeroes](https://leetcode.com/submissions/detail/45721975/) overflows by multiplication

2.  [String to Integer (atoi)](https://leetcode.com/submissions/detail/45527016/) String to data type: watch out for overflow, can **NOT** use bigger data type as it might overflow as well. We should be able to break once exceeds integer_max * 10.
  1.  Watch out for overflow
  2.  trailing prefix/postfix of digits
  3.  optional sign
  4.  empty string
  5.  In each check above, make sure not exceeding the length; could be separate loops to do checks above; good to ret *= 10 first in each iteration

3.  Roman & Integer conversion
  1.  [Roman to Integer](https://leetcode.com/submissions/detail/45530198/): check for each char if its value is smaller than its next (if exists), use +1/-1
  2.  [Integer to Roman](https://leetcode.com/submissions/detail/45532542/): use mod = 10^n to get each decimal value, for [4,9] and the rest use different behavior; make sure to update mod and int num correctly and keep track of how many chars mapped to mod needs to be appended.

4.  String/List addition: from right to left, if any of left/right/carry is not empty, iteratively add to front of list (remember to reset value each iteration but maintains carry); finally convert list to string
  1.  [Plus One](https://leetcode.com/submissions/detail/45618509/)
  2.  [Add Binary](https://leetcode.com/submissions/detail/45620393/)
  3.  [Add Two Numbers](https://leetcode.com/submissions/detail/42327108/)
  4.  [Multiply Strings](https://leetcode.com/submissions/detail/45626326/): **carry > 0** instead of >=

5.  Excel problems: firstly use powers of 26 to represent the value.
  * [Excel Sheet Column Title](https://leetcode.com/submissions/detail/53614788/): always get rid of the last field, treating 0 as 26! reduce and divide!
  * [Excel Sheet Column Number](https://leetcode.com/submissions/detail/45812573/): this is easy once figure out the representation!

6.  [Add Digits](https://leetcode.com/submissions/detail/41529403/) check all inputs from 0 to k

7.  [Bulb Switcher](https://leetcode.com/submissions/detail/48438697/): further look into the relationship, understand when it can be flipped.

8.  IGNORED: [Basic Calculator](https://leetcode.com/submissions/detail/33287588/); [Valid Number](https://leetcode.com/problems/valid-number/)

9. [Power of Three](https://leetcode.com/problems/power-of-three/): Recursive or use **trick** of round(Math.log())

_In general if you ever need to do +/-/* or any operation on integer or any datatype, be aware of possible overflows._