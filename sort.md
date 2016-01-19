# Problem List
[Problems](https://leetcode.com/tag/sort/)

# Previous Bugs
1. [Insert Interval](https://leetcode.com/submissions/detail/26888753/) **REDO**
  1.  Overlap check: Left/Right which is greater. This could be replaced by checking if MAX(start) <= MIN(end)
  2.  Merge is essentially MIN(start), MAX(end)
  3.  It's very easy to forget when input interval is empty!!!

2. [Sort List](https://leetcode.com/submissions/detail/45966614/) **middle split recursive to left when size = 1**,similar as [Convert Sorted List to Binary Search Tree](https://leetcode.com/submissions/detail/42628339/)

3. [Largest Number](https://leetcode.com/submissions/detail/45946878/): Remove duplicate leading zeros. **When merge strings as final integer string, watch out for potential leading duplicate zeros**

# Notes
1.  Interval problems: [Insert Interval](https://leetcode.com/submissions/detail/26888753/); [Merge Intervals](https://leetcode.com/submissions/detail/45896048/): keep in mind on overlap function: make sure test left/right which is greater.
  1.  [Meeting Rooms](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/meeting_rooms): sort + nearest two overlap or not
  2.  [Meeting Rooms II](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/meeting_rooms_ii): Two sorted types of events or use a priorityQueue ordered by finish time **CHECK**

2.  Sort Implementations:
  1.  InsertionSort: Simplest to implement for naive sort, use helper list
  2.  MergeSort: Pay attention to recursive bug above
  3.  Radix Sort: [Maximum Gap](https://leetcode.com/submissions/detail/45951838/) Implementation: how to get each digit for a number?(use mod/div), remember to deal with empty bucket

3.  When dealing with Anagrams, try to sort characters in words first, typically will make code easier:
   [Valid Anagram](https://leetcode.com/submissions/detail/41419770/), [Group Anagrams](https://leetcode.com/submissions/detail/43304171/)

4.  [Sort Colors](https://leetcode.com/submissions/detail/45945610/): three values, constant space using swap + two pointers (The use of while loop on different different input to increment index or not is very good) 
  1.  [Wiggle Sort](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/wiggle_sort): leverage the example, use the extreme case to guarantee. **Needs REDO by leveraging the optimal solution below**
  2.  [Wiggle Sort II](https://leetcode.com/submissions/detail/49543532/)
    1.  [O(NLogN) time, O(N) space]: sort and use mid value to split. **REDO**
    2.  [O(N) time, O(N) space] **Solution**?

5.  [Largest Number](https://leetcode.com/submissions/detail/45946878/): overriding compare function to sort to achieve the goal. **Watch out for this compareTo function**, use lambda expression for compareTo

6.  [Best Meeting Point](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/best_meeting_point): reduces to 1D to investigate and then extend back to 2D.