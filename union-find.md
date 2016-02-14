# Problem List
[Problems](https://leetcode.com/tag/union-find/)

# Previous Bugs
1. See BSF page for previous bugs

# Notes
* [Union/Find (Disjoint Set)](http://www.cs.cornell.edu/~wdtseng/icpc/notes/graph_part4.pdf), Be careful about implementation
  * **Union can both update right or rootOf(right) pointing to rootOf(left)**
  * Find works with Path compression
* [Number of Islands II](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/number_of_islands_ii): add/remove counter by checking set group id.
  * No need for BFS if union always check the root level nodes.
  * Use Map to represent group for dis-joint set to save time and space if board is sparse.
* [Number of Connected Components in an Undirected Graph](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/number_of_connected_components_in_an_undirected_graph): 
  * No need for BFS if union always group the root level nodes.