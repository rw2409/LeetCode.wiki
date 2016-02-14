# Problem List
[Problems](https://leetcode.com/tag/breadth-first-search/)

# Previous Bugs
1.[Surrounded Regions](https://leetcode.com/submissions/detail/45298397/), [Number of Islands](https://leetcode.com/submissions/detail/45301230/)
[**visited check difference for BFS/DFS, See differences between board problems using dfs or backtracking**]
  * For surrounded regions, it's easier to start with edge 0 and BFS, and reset all other zeros. 

2.[Walls and Gates](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/walls_and_gates): TLE caused by not filtering gates.

# Notes
1.[Surrounded Regions](https://leetcode.com/problems/surrounded-regions/) [**use board char type to set different labels to mark visited/to-be-processed/no-need-to-process; another optimization is to only process starting from boundaries**]

2.Similar problem of [Number of Islands](https://leetcode.com/submissions/detail/45301264/) : coloring the visited board: used as visited label
  1.  [Walls and Gates](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/walls_and_gates): updating each node with smallest distance.
  1.  BFS from candidate starts: [Shortest Distance from All Buildings] (https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/shortest_distance_from_all_buildings): only enqueue valid candidates (not walls, doors) to improve performance.

3.BFS to find all **shortest** paths to dest [Remove Invalid Parentheses](https://leetcode.com/submissions/detail/45307725/): double buffer and stops at right time; use stack to test valid parentheses; check visited before enqueue.

4.[Smallest Rectangle Enclosing Black Pixels](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/smallest_rectangle_enclosing_black_pixels): Traverse to find boundaries. Is there any BinarySearch solution?

5.[Number of Connected Components in an Undirected Graph](https://github.com/rw2409/LeetCode/tree/master/algo/src/wr/leetcode/algo/number_of_connected_components_in_an_undirected_graph): BFS + disjointSet