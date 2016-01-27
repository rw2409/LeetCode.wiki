# Problem List
[Problems](https://leetcode.com/tag/design/)

# Previous Bugs
1. [Find Median from Data Stream](https://leetcode.com/submissions/detail/46622120/): Always add to minHeap, use for priorityQueue, remember to restructure for every push!!!**REDO**
2. [Peeking Iterator](https://leetcode.com/submissions/detail/46656082/): One element is enough, but a very easy bug 
  1.  [Flatten 2D Vector](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/flatten_2d_vector): multiple empty vector?
  2.  [Zigzag Iterator](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/zigzag_iterator): naive not initialized NPE bug; keep alive iterators in ArrayList and watch for size and index to iterators. **It's easier to check at constructor to make sure all stored iterators a alive. And then every time when it calls next() just make sure finished iterators are dropped.**
  3. **SUMMARY**: comparing the above questions with BSTIterator: data source (topNode) + state (Stack) + advance function (pushAllLeftToStack()). The problems above can be easily modeled in similar way. Pay attention also to make sure in constructor, filter out the useless input data such as empty strings/iterators in ZigZag/2DVectors.

3. [Serialize and Deserialize Binary Tree](https://leetcode.com/submissions/detail/46658998/): Easily mis-use index for substrings. **REDO? Using a property of Binary tree pre-order iteration sequence to generate a string (with null node using special notation), deserializing the data using the same matter**
   
4. [Range Sum Query 2D - Immutable](https://leetcode.com/submissions/detail/46728875/): empty one dimension array input initialize empty array and return empty gracefully
5. [Range Sum Query - Mutable](https://leetcode.com/submissions/detail/46733790/): array/binary-indexed-tree index difference; keep track of changed values; difference between update/sum iteration **REDO**

# Notes
1.  Range Sum Query:
  1.  [Range Sum Query - Immutable](https://leetcode.com/submissions/detail/46726085/): cumulative sum array, pay attention to range/index
  2.  [Range Sum Query 2D - Immutable](https://leetcode.com/submissions/detail/46728875/): 2-D cumulative sum array, pay attention to range/index and extra attention to one dimension/empty matrix
  3.  [Range Sum Query - Mutable](https://leetcode.com/submissions/detail/46733790/): [Binary Indexed Tree](http://www.hawstein.com/posts/binary-indexed-trees.html), initialization using update, index difference, keep track of updated values and pay attention to difference between sum/update loop

2.  [LRU Cache](https://leetcode.com/submissions/detail/46739719/)
  * DoubleListNode (include key), can have method removeFromList, when empty prev/next points to self
  * MapValue {DoubleListNode, cachedValue}
  * capacity, map, and DoubleListNode helper to keep track of head/tail of accessList
  * Remember to moveToHead for set/get, and removeFromTail when size exceeds capacity

3. [Serialize and Deserialize Binary Tree](https://leetcode.com/submissions/detail/51559819/): [Serialize and Deserialize Binary Tree](https://leetcode.com/submissions/detail/46658998/): Pre-Order or Post-Order is useful.
  *  [Encode and Decode Strings](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/encode_and_decode_strings): simply for each string put "len$data". clarifying if need to distinguish between empty string and null