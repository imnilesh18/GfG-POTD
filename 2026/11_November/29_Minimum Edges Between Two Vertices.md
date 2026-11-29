# 🟢 Minimum Edges Between Two Vertices

[![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-298D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white)](https://www.geeksforgeeks.org/problems/minimum-number-of-edges-between-two-vertices/1)
[![Difficulty: Easy](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge)](https://www.geeksforgeeks.org/problems/minimum-number-of-edges-between-two-vertices/1)
[![Accuracy: 69.62%](https://img.shields.io/badge/Accuracy-69.62%25-blue?style=for-the-badge)](https://www.geeksforgeeks.org/problems/minimum-number-of-edges-between-two-vertices/1)
[![Points: 2](https://img.shields.io/badge/Points-2-orange?style=for-the-badge)](https://www.geeksforgeeks.org/problems/minimum-number-of-edges-between-two-vertices/1)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 📋 Problem Statement

Given an undirected graph represented by an adjacency list `adj[][]` and two vertices `u` and `v`, find the **minimum number of edges** in a path from vertex `u` to vertex `v`.

If no path exists between the two vertices, return `-1`.

- **Expected Time Complexity:** `O(V + E)`
- **Expected Auxiliary Space:** `O(V)`
- **Company Tags:** `NPCI`

---

## 🧪 Examples

### Example 1
```text
Input: adj[][] = [[1], [0, 2], [1, 3], [2, 4, 5], [3, 5], [4, 3]], u = 2, v = 5
Output: 2
Explanation: The path between vertex 2 and vertex 5: 2 -> 3 -> 5, has 2 edges.
```

### Example 2
```text
Input: adj[][] = [[2, 3], [2], [1, 0], [0], [5], [4]], u = 1, v = 5
Output: -1
Explanation: There is no path between the two vertices.
```

<details>
<summary><b>📖 Example Breakdown (Example 1)</b></summary>

1. **Graph Structure (`V = 6`):**
   - `0` connects to `[1]`
   - `1` connects to `[0, 2]`
   - `2` connects to `[1, 3]`
   - `3` connects to `[2, 4, 5]`
   - `4` connects to `[3, 5]`
   - `5` connects to `[4, 3]`
2. **Start at `u = 2` (0 edges):**
   - Queue: `[2]`, Distances: `dist[2] = 0`
3. **Level 1 (1 edge away from `2`):**
   - Neighbors of `2` are `1` and `3`.
   - Mark `dist[1] = 1` and `dist[3] = 1`. Queue: `[1, 3]`
4. **Level 2 (2 edges away from `2`):**
   - Pop `1` $\rightarrow$ visits `0` (`dist[0] = 2`).
   - Pop `3` $\rightarrow$ visits `4` (`dist[4] = 2`) and `5` (`dist[5] = 2`).
5. **Target Found (`v = 5`):**
   - Vertex `5` is reached at distance `2` via the path `2 -> 3 -> 5`. Return `2`.

</details>

---

## 🔒 Constraints

> - $2 \le \text{adj.size()} \le 10^5$
> - $0 \le \text{adj}[i][j], u, v < \text{adj.size()}$
> - $u \ne v$

---

## 💡 Solution Approach

### Optimal Approach: Breadth-First Search (BFS)

Because every edge in an unweighted graph has an identical cost of `1`, **Breadth-First Search (BFS)** naturally explores vertices in non-decreasing order of their edge distance from `u`. Starting from `u`, all vertices at distance `1` are visited before any vertex at distance `2`, and so on. Thus, the very first time we encounter `v`, we are guaranteed to have found the minimum number of edges between `u` and `v`.

```cpp
// Intuition: Since the graph is unweighted, Breadth-First Search (BFS) explores vertices level by level, guaranteeing that the first time we reach v from u is via the shortest path (minimum edges).
// Approach: Initialize a distance array with -1 and push source vertex u into a queue with distance 0. Pop vertices level by layer, set each unvisited neighbor's distance to curr_dist + 1, and return immediately once v is reached. If the queue empties without reaching v, return -1.
// Time Complexity: O(V + E), where V is the number of vertices and E is the number of edges, as each vertex and edge is processed at most once.
// Space Complexity: O(V) for the distance vector and the BFS queue in the worst case.
class Solution {
  public:
    int minEdges(vector<vector<int>> &adj, int u, int v) {
        int n = adj.size();
        vector<int> dist(n, -1); // Tracks minimum edges from u; -1 indicates unvisited
        queue<int> q;

        dist[u] = 0; // Distance from source vertex u to itself is 0
        q.push(u);

        while (!q.empty()) {
            int curr = q.front();
            q.pop();

            // Traverse all adjacent vertices of the current vertex
            for (int neighbor : adj[curr]) {
                if (dist[neighbor] == -1) {
                    dist[neighbor] = dist[curr] + 1;
                    if (neighbor == v) {
                        return dist[neighbor]; // Shortest path to target v found
                    }
                    q.push(neighbor);
                }
            }
        }

        return -1; // No path exists between u and v
    }
};

/*
*
* Dry Run
*
* Input: adj = [[1], [0, 2], [1, 3], [2, 4, 5], [3, 5], [4, 3]], u = 2, v = 5
*
* Initialization:
* n = 6
* dist = [-1, -1, -1, -1, -1, -1]
* dist[2] = 0, q = [2]
*
* Step 1:
* Pop curr = 2, q = []
* Neighbor 1: dist[1] == -1 -> dist[1] = 1, q = [1]
* Neighbor 3: dist[3] == -1 -> dist[3] = 1, q = [1, 3]
*
* Step 2:
* Pop curr = 1, q = [3]
* Neighbor 0: dist[0] == -1 -> dist[0] = 2, q = [3, 0]
* Neighbor 2: dist[2] != -1 -> skipped
*
* Step 3:
* Pop curr = 3, q = [0]
* Neighbor 2: dist[2] != -1 -> skipped
* Neighbor 4: dist[4] == -1 -> dist[4] = 2, q = [0, 4]
* Neighbor 5: dist[5] == -1 -> dist[5] = 2, neighbor == v (5) -> returns 2
*
* Output: 2
*
*/
```

---

## 🔑 Key Insights

- **Why BFS over DFS?** Depth-First Search (DFS) explores as deep as possible along a branch before backtracking, meaning the first path it finds to `v` is not necessarily the shortest. Finding the shortest path with DFS would require exploring all possible paths, whereas BFS guarantees optimality on first discovery.
- **Combined Visited & Distance Tracking:** Initializing `dist` with `-1` eliminates the need for a separate `visited` boolean array while directly storing the shortest edge count.
- **Early Termination:** Returning `dist[neighbor]` as soon as `neighbor == v` avoids unnecessary traversal of remaining vertices in the same or deeper BFS levels.

---

## 🚀 Further Exploration

- [Shortest Path in Undirected Graph](https://www.geeksforgeeks.org/problems/shortest-path-in-undirected-graph-having-unit-distance/1) — Compute shortest edge distances from a single source to **all** vertices.
- [BFS of Graph](https://www.geeksforgeeks.org/problems/bfs-traversal-of-graph/1) — Standard Breadth-First Search traversal.
- [Shortest Source to Destination Path](https://www.geeksforgeeks.org/problems/shortest-source-to-destination-path3544/1) — Apply level-order BFS on a 2D binary grid.

---

## 📚 References

- **Original Problem:** [Minimum Edges Between Two Vertices — GeeksforGeeks](https://www.geeksforgeeks.org/problems/minimum-number-of-edges-between-two-vertices/1)
- **Algorithm Reference:** [Breadth-First Search (BFS) Shortest Path in Unweighted Graph](https://www.geeksforgeeks.org/shortest-path-unweighted-graph/)

---

## 👨‍💻 Author

- **GitHub:** [imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

![Graph](https://img.shields.io/badge/Topic-Graph-blueviolet?style=flat-square)
![BFS](https://img.shields.io/badge/Algorithm-BFS-informational?style=flat-square)
![DFS](https://img.shields.io/badge/Topic-DFS-lightgrey?style=flat-square)
![Shortest Path](https://img.shields.io/badge/Concept-Shortest_Path-success?style=flat-square)
![NPCI](https://img.shields.io/badge/Company-NPCI-orange?style=flat-square)
![GeeksforGeeks](https://img.shields.io/badge/Platform-GeeksforGeeks-298D46?style=flat-square)