# Problem List
[Problems](https://leetcode.com/tag/topological-sort/)

# Previous Bugs
1.  **REDO** [Alien Dictionary](https://leetcode.com/submissions/detail/48156329/)
  1.  Survive from invalid edge input
  2.  Check total nodes number is equal to sorted nodes

# Notes
1.  Topological Sort: in fact is to identifies sources and then BFS (Remember to check total nodes is equal to sorted nodes or not)
  1.  [Course Schedule I](https://leetcode.com/submissions/detail/45281857/)[check set size]
  2.  [Course Schedule II](https://leetcode.com/submissions/detail/45283665/)[use one additional list]
  3.  **REDO** [Alien Dictionary](https://leetcode.com/submissions/detail/48156329/): translate order to edges

1.  [Graph Valid Tree](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/graph_valid_tree): edge number (circle, removed duplicated edges already?) and connection; alternatives to use topological sort **How to implement Toplogical sort?**

2.  [Minimum Height Trees](https://leetcode.com/submissions/detail/48378577/): cut edges with outmost nodes layer by layer, similar as toplogical sort.
  * Better solution: find diameter of the tree-graph and the root is median nodes along the diameter
  * For every tree-graph, use double BFS to get diameter of the graph.