# Problem List
[Problems](https://leetcode.com/tag/dynamic-programming/)

# Watch out for:
1. Input Check direction
1. Table size: boundary size
2. Indexing: start/end
3. Indexing condition range: array out of boundary
4. Special Return Value(empty, first or last), return value index 
5.[Super Ugly Number](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/super_ugly_number): Watch out for potential **duplicates**!!! **How to solve with HEAP**?


# Previous Bugs
1. with optimized space reset the element first before any self-add (+=/ *=) operation.
[Unique Paths](https://leetcode.com/submissions/detail/5631342/),
2. Recursive relation is wrong: [Triangle](https://leetcode.com/submissions/detail/44422280/)
4. [Maximum Product Subarray](https://leetcode.com/submissions/detail/44516562/)[consider locMin, locMax as there is negative values, watch out for single element input array!!!]
5. [Maximum Subarray](https://leetcode.com/submissions/detail/44517689/)[input empty array check wrong!! Did the reverse!!]
6. [Interleaving String](https://leetcode.com/submissions/detail/44663972/):Indexing two strings with a third string, len: n, array: n+1, loop: i = 0...n, access str.at(i-1), (i,j) starting(0,0) and ends (m,n)
7. [Distinct Subsequences](https://leetcode.com/submissions/detail/44669411/): recursive check out-of-boundary
8. [Scramble String](https://leetcode.com/submissions/detail/44667309/): return value table indexing
9. [Regular Expression Matching](https://leetcode.com/submissions/detail/44718871/): empty string matches non-empty pattern!!! not only non-empty strings
10.  [Nim Game](https://leetcode.com/submissions/detail/46616946/): linear relationship, but could drive a formula so no need to use 0(N) space.
11.  [Longest Increasing Subsequence](https://leetcode.com/submissions/detail/46525780/): Deriving recursive relationship BUG 
12.  [Paint House II](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/paint_house_ii): Find MinColor when dealing with single color? **CHECK**: find minColor with skip is your friend! because you need to skip real min to find submin as well.
13.  [Paint Fence](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/paint_fence): 1-D recursive relationship, similar as Fibnacci, watch out for base case!

# Notes
1. 1-D, limited look-back recursive relation, we can use constant length array for space optimization.
  1. [Decode Ways](https://leetcode.com/submissions/detail/44507219/) [Base case and valid str check: miss **training zero REDO** ]
  * Clarify what to do with empty string
  * Can use String comparison to limit to str between "10" and "26"
  1. [House Robber](https://leetcode.com/submissions/detail/44310441/): Watch out do not mod input array during optimization
  1. [House Robber ii](https://leetcode.com/submissions/detail/44318305/): circle, split into two execution of linear version
  1. [Maximum Subarray](https://leetcode.com/submissions/detail/44517717/): loc/glo solution linear time constant space
  1. [Maximum Product Subarray](https://leetcode.com/submissions/detail/44516954/): The same as above
  1. [Climbing Stairs](https://leetcode.com/submissions/detail/44311114/)
  1. [Best Time to Buy and Sell Stock](https://leetcode.com/submissions/detail/44315620/)(DP problem of Max-Diff with previous minValue)
  1. [Strobogrammatic Number II](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/strobogrammatic_number_ii)
  1.  [Paint House](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/paint_house): simple mutual-exclusive relationship
    1.  [Paint House II](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/paint_house_ii): O(NK) solution is tricky: leveraging everyone but firstColor can work with firstColor
    2.  [Paint Fence](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/paint_fence): 1-D recursive relationship, similar as Fibnacci, watch out for base case!

1. 1-D/2-D, max/min problem, use loc/glo optimal correlation
  1. [House Robber](https://leetcode.com/submissions/detail/44310441/): Watch out do not mod input array during optimization
  1. [House Robber ii](https://leetcode.com/submissions/detail/44318305/): circle, split into two execution of linear version
  1. [Maximum Subarray](https://leetcode.com/submissions/detail/44517717/): Two pointer, divide conquer solution available as well.
  1. [Maximum Product Subarray](https://leetcode.com/submissions/detail/44516954/): 2D recursive relationship solution TLE.
  1. [Longest Valid Parentheses](https://leetcode.com/submissions/detail/44624850/): 2D recursive relationship solution TLE, 1D loc solution works but the relationship is very tricky. **REDO**
  1. [Best Time to Buy and Sell Stock IV](https://leetcode.com/submissions/detail/53280918/):**Critical is for local when last buy happen on day i-1 or not**
     1. [k = 1 : Best Time to Buy and Sell Stock I](https://leetcode.com/submissions/detail/44315620/)
     1. [k = Infinity: Best Time to Buy and Sell Stock II](https://leetcode.com/submissions/detail/23615217/)
     1. [k = 2: Best Time to Buy and Sell Stock III](https://leetcode.com/submissions/detail/44655973/)
     1. [cooldown after sell: Best Time to Buy and Sell Stock with Cooldown](https://leetcode.com/submissions/detail/53282357/): **WATCH OUT FOR i <=3**
  1.  [Longest Increasing Subsequence](https://leetcode.com/submissions/detail/46526097/):
     1. [Normal DP solution N^2](https://leetcode.com/submissions/detail/46526097/)
     1. [Sort + LCS solution N^2](https://leetcode.com/submissions/detail/46640852/)
     1. [BinarySearch + DP solution NLog(N)](https://leetcode.com/submissions/detail/46651521/)
  1.  [Longest Palindrome Subset](http://www.careercup.com/question?id=5705610449387520): similar as LCS

1. 1-D, full range recursive relation, has to be linear space. Could be looking back or look-forward approach
  1. [Perfect Squares](https://leetcode.com/submissions/detail/44323064/)
  1. [Ugly Number II](https://leetcode.com/submissions/detail/42933514/) Optimization using separate queues or look-forward approach with a heap (**heap solution is in general appropriate for DP look-forward apporach**).
    1.  [Super Ugly Number](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/super_ugly_number): Watch out for potential **duplicates**!!! [Ugly Number II Implementation](https://leetcode.com/submissions/detail/42933514/) happens to eliminate duplicates. **How to solve with HEAP**?

  1.  [Coin Change](https://leetcode.com/submissions/detail/49159611/)

  1. [Palindrome Partitioning II](https://leetcode.com/submissions/detail/44674756/): use reverse direction to facilitate calculation.


1. 2-D, limited look-back recursive relation, we can use 1D linear array for space optimization, but with optimized space reset the element first before any self-add (+=/ *=) operation.
  1. [Unique Paths](https://leetcode.com/submissions/detail/44313103/),
  1. [Unique Paths ii](https://leetcode.com/submissions/detail/44313785/)
  1. [Minimum Path Sum](https://leetcode.com/submissions/detail/44319978/)
  1. [Edit Distance](https://leetcode.com/submissions/detail/44661213/): add, remove, replace(equal or not)
  1. [Interleaving String](https://leetcode.com/submissions/detail/44663972/): left or right
  1. [Distinct Subsequences](https://leetcode.com/submissions/detail/44669411/): recursive check out-of-boundary
  1. [Scramble String](https://leetcode.com/submissions/detail/44667309/): return value table indexing
  1. [Burst Balloons](https://leetcode.com/submissions/detail/48374073/): **Special** in that problem is modeled as for substring (start, end) with edge excluded, then the recursive relationship is easier to find.

1. Two String related question: 2D recursive relationship, build table using size of the string as base condition is empty strings. Accessing values will be index-1, return value will need to use length as well. Watch out for loop condition and recursive relationship condition 
  1. [Edit Distance](https://leetcode.com/submissions/detail/44661213/): add, remove, replace(equal or not)
  1. [Interleaving String](https://leetcode.com/submissions/detail/44663972/): left or right
  1. [Distinct Subsequences](https://leetcode.com/submissions/detail/44669411/): recursive check out-of-boundary
  1. [Scramble String](https://leetcode.com/submissions/detail/44667309/): return value table indexing
  1. [Palindrome Partitioning II](https://leetcode.com/submissions/detail/44674756/): tabling palindrome indexes
  1. [Word Break II](https://leetcode.com/submissions/detail/44679631/): tabling and accessing all under valid range control, (i,j) follows substring indexing convention.
  1. [Regular Expression Matching](https://leetcode.com/submissions/detail/44718871/): condition branching; complex recursive relationship
  1. [Wildcard Matching](https://leetcode.com/submissions/detail/44721144/): condition branching


1. 2-D, limited look-back recursive relation, use a queue and double buffer to trim recursive call numbers and reduce full 2D scan. Watch out for implementation array access and keep track of valid length[Maximal Square](https://leetcode.com/submissions/detail/44512749/)
  * [Maximal Square](https://leetcode.com/submissions/detail/53913127/): very similar with paint fence!

1. 2-D problem but 1D look-back recursive relation, special structure so that we can reuse one array by reverse order 
  1. [Triangle](https://leetcode.com/submissions/detail/44422280/)[has special structure so we can reuse the same array]

1. [Word Break II](https://leetcode.com/submissions/detail/44679631/): dp and backtracking combo

1. Expression matching: recursive to smaller pattern string to match **REDO**
  1. [Regular Expression Matching](https://leetcode.com/submissions/detail/44718871/): condition branching; complex recursive relationship
  1. [Wildcard Matching](https://leetcode.com/submissions/detail/44721144/): condition branching

1. Edge not included:
  1.  [Burst Balloons](https://leetcode.com/submissions/detail/48374073/): **Special** in that problem is modeled as for substring (start, end) with edge excluded, then the recursive relationship is easier to find. Input array needs to extend by 1 both left/right filling 1. **REDO**