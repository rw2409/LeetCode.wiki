# Problem List
[Problems](https://leetcode.com/tag/breadth-first-search/)

# Previous Bugs
1.[Surrounded Regions](https://leetcode.com/submissions/detail/45298397/), [Number of Islands](https://leetcode.com/submissions/detail/45301230/)
[**visited check difference for BFS/DFS, See differences between board problems using dfs or backtracking**]

# Notes
1.[Surrounded Regions](https://leetcode.com/problems/surrounded-regions/) [**use board char type to set different labels to mark visited/to-be-processed/no-need-to-process; another optimization is to only process starting from boundaries**]

2.Similar problem of [Number of Islands](https://leetcode.com/submissions/detail/45301264/) : coloring the visited board: used as visited label

3.BFS to find all **shortest** paths to dest [Remove Invalid Parentheses](https://leetcode.com/submissions/detail/45307725/): double buffer and stops at right time; use stack to test valid parentheses; check visited before enqueue.