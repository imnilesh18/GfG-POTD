# 🔴 Minimum Weight Cycle

[![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-298D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white)](https://www.geeksforgeeks.org/problems/minimum-weight-cycle/1)
[![Difficulty](https://img.shields.io/badge/Difficulty-Hard-red?style=for-the-badge)](https://www.geeksforgeeks.org/problems/minimum-weight-cycle/1)
[![Accuracy](https://img.shields.io/badge/Accuracy-57.0%25-blue?style=for-the-badge)](https://www.geeksforgeeks.org/problems/minimum-weight-cycle/1)
[![Submissions](https://img.shields.io/badge/Submissions-22K%2B-informational?style=for-the-badge)](https://www.geeksforgeeks.org/problems/minimum-weight-cycle/1)
[![Points](https://img.shields.io/badge/Points-8-orange?style=for-the-badge)](https://www.geeksforgeeks.org/problems/minimum-weight-cycle/1)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 📋 Problem Statement

Given an undirected and weighted graph represented by an adjacency list `adj[][][]`, where `adj[u]` contains pairs `[v, w]` representing an edge between vertices `u` and `v` with weight `w`.

Find the **minimum weight cycle** in the graph and return its total weight.

> **Note:** The graph is guaranteed to contain at least one cycle.

---

## 🧪 Examples

### Example 1

```text
Input: adj[][][] = [
  [[1, 2], [4, 3]],
  [[0, 2], [2, 2], [3, 1], [4, 1]],
  [[1, 2], [3, 4]],
  [[1, 1], [2, 4]],
  [[1, 1], [0, 3]]
]
Output: 6
Explanation: Minimum-weighted cycle is 0 -> 1 -> 4 -> 0 with a total weight of 6 (2 + 1 + 3).
```

### Example 2

```text
Input: adj[][][] = [
  [[1, 3], [4, 1]],
  [[0, 3], [2, 2], [4, 2], [3, 1]],
  [[1, 2], [3, 3]],
  [[1, 1], [4, 2], [2, 3]],
  [[0, 1], [1, 2], [3, 2]]
]
Output: 5
Explanation: Minimum-weighted cycle is 1 -> 3 -> 4 -> 1 with a total weight of 5 (1 + 2 + 2).
```

<details>
<summary><b>📖 Example Breakdown (Example 1)</b></summary>

1. **Graph Structure (`V = 5`):**
   - `0 — 1` (weight `2`)
   - `0 — 4` (weight `3`)
   - `1 — 2` (weight `2`)
   - `1 — 3` (weight `1`)
   - `1 — 4` (weight `1`)
   - `2 — 3` (weight `4`)
2. **Candidate Cycles Found:**
   - Cycle `0 -> 1 -> 4 -> 0`: `2 + 1 + 3 = 6`
   - Cycle `1 -> 2 -> 3 -> 1`: `2 + 4 + 1 = 7`
   - Combined outer cycle `0 -> 1 -> 2 -> 3 -> 1 -> 4 -> 0` is non-simple and heavier.
3. **Result:**
   - Taking the minimum across all simple cycles yields `6`.

</details>

---

## 🔒 Constraints & Expected Complexities

> - `3 ≤ adj.size() ≤ 100`
> - `0 ≤ adj[i][j][0] < adj.size()`
> - `0 ≤ adj[i][j][1] ≤ 10^3`
> - `adj[i][j].size() = 2`

- **Expected Time Complexity:** $\mathcal{O}(E \cdot (V + E) \log V)$
- **Expected Auxiliary Space:** $\mathcal{O}(V + E)$

---

## 💡 Solution Approaches

### Edge Removal + Dijkstra's Shortest Path (Optimal)

Every simple cycle in an undirected graph must contain at least one edge `(u, v)` with weight `w`. If we temporarily ignore that direct edge `(u, v)` from the graph, any remaining path between `u` and `v` combined with `(u, v)` forms a valid cycle. Finding the shortest path between `u` and `v` without using `(u, v)` gives the minimum-weight cycle passing through `(u, v)`.

```cpp
// Intuition: Every cycle contains at least one edge (u, v). Removing (u, v) and finding the shortest path between u and v gives the lightest cycle passing through that edge.
// Approach: Iterate over each unique undirected edge (u, v) with weight w (where u < v). Run Dijkstra's algorithm from u to v while ignoring edge (u, v), then update the minimum cycle weight with shortestPath + w.
// Time Complexity: O(E * (V + E) log V) as we run Dijkstra's algorithm once for each of the E unique undirected edges.
// Space Complexity: O(V + E) auxiliary space for the distance array and priority queue without duplicating the graph.

class Solution {
  public:
    // Finds shortest path from src to dest while ignoring edge (src, dest, skipW)
    int dijkstra(int V, int src, int dest, int skipW, vector<vector<vector<int>>>& adj) {
        vector<int> dist(V, 1e9);
        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;

        dist[src] = 0;
        pq.push({0, src});

        while (!pq.empty()) {
            int d = pq.top().first;
            int u = pq.top().second;
            pq.pop();

            if (d > dist[u]) continue; // Skip stale distance entry
            if (u == dest) return d;   // Reached target vertex

            for (auto& edge : adj[u]) {
                int v = edge[0];
                int w = edge[1];

                // Ignore the currently removed undirected edge
                if ((u == src && v == dest && w == skipW) ||
                    (u == dest && v == src && w == skipW)) {
                    continue;
                }

                // Relax edge if a shorter path is found
                if (dist[u] + w < dist[v]) {
                    dist[v] = dist[u] + w;
                    pq.push({dist[v], v});
                }
            }
        }
        return 1e9;
    }

    int findMinCycle(vector<vector<vector<int>>>& adj) {
        int V = adj.size();
        int minCycle = 1e9;

        // Test every unique undirected edge (u, v)
        for (int u = 0; u < V; u++) {
            for (auto& edge : adj[u]) {
                int v = edge[0];
                int w = edge[1];

                if (u < v) { // Avoid checking the same undirected edge twice
                    int shortestPath = dijkstra(V, u, v, w, adj);
                    if (shortestPath != 1e9) {
                        minCycle = min(minCycle, shortestPath + w);
                    }
                }
            }
        }
        return minCycle;
    }
};

/*
 *
 * Dry Run
 *
 * Input: V = 5, adj = [[[1, 2], [4, 3]], [[0, 2], [2, 2], [3, 1], [4, 1]], [[1, 2], [3, 4]], [[1, 1], [2, 4]], [[1, 1], [0, 3]]]
 * Initial state: minCycle = 1e9
 *
 * Edge (0, 1) with w = 2:
 *   Ignore (0, 1, 2) and run Dijkstra from 0 to 1.
 *   Path found: 0 -> 4 (cost 3) -> 1 (cost 3 + 1 = 4).
 *   Cycle weight = 4 + 2 = 6 -> minCycle = 6.
 *
 * Edge (0, 4) with w = 3:
 *   Ignore (0, 4, 3) and run Dijkstra from 0 to 4.
 *   Path found: 0 -> 1 (cost 2) -> 4 (cost 2 + 1 = 3).
 *   Cycle weight = 3 + 3 = 6 -> minCycle = 6.
 *
 * Edge (1, 2) with w = 2:
 *   Ignore (1, 2, 2) and run Dijkstra from 1 to 2.
 *   Path found: 1 -> 3 (cost 1) -> 2 (cost 1 + 4 = 5).
 *   Cycle weight = 5 + 2 = 7 -> minCycle = 6.
 *
 * Edge (1, 3) with w = 1:
 *   Ignore (1, 3, 1) and run Dijkstra from 1 to 3.
 *   Path found: 1 -> 2 (cost 2) -> 3 (cost 2 + 4 = 6).
 *   Cycle weight = 6 + 1 = 7 -> minCycle = 6.
 *
 * Edge (1, 4) with w = 1:
 *   Ignore (1, 4, 1) and run Dijkstra from 1 to 4.
 *   Path found: 1 -> 0 (cost 2) -> 4 (cost 2 + 3 = 5).
 *   Cycle weight = 5 + 1 = 6 -> minCycle = 6.
 *
 * Edge (2, 3) with w = 4:
 *   Ignore (2, 3, 4) and run Dijkstra from 2 to 3.
 *   Path found: 2 -> 1 (cost 2) -> 3 (cost 2 + 1 = 3).
 *   Cycle weight = 3 + 4 = 7 -> minCycle = 6.
 *
 * Final Output: 6
 *
 */
```

---

## 🔑 Key Insights

- **Cycle Decomposition:** Removing a single edge `(u, v)` breaks every cycle that uses `(u, v)` into a simple path between `u` and `v`. Minimizing that path length minimizes the cycle weight containing `(u, v)`.
- **Avoiding Redundant Work:** Because the graph is undirected, checking `u < v` ensures each edge is evaluated once instead of twice, cutting runtime in half.
- **In-Place Edge Skipping:** Filtering out `(u, v, w)` directly inside Dijkstra's neighbor loop avoids mutating `adj` or allocating a copy of the graph, keeping auxiliary space strictly $\mathcal{O}(V + E)$.
- **Early Termination:** Stopping Dijkstra as soon as `dest` is popped from the min-heap saves unnecessary relaxations once the shortest distance to `dest` is finalized.

---

## 🚀 Further Exploration

- [Shortest Cycle in an Undirected Graph (Unweighted)](https://www.geeksforgeeks.org/shortest-cycle-in-an-undirected-unweighted-graph/) — Solve using BFS from each vertex in $\mathcal{O}(V \cdot (V + E))$.
- [Detect Cycle in an Undirected Graph](https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1) — Foundational DFS/BFS cycle detection.
- [Floyd-Warshall Algorithm](https://www.geeksforgeeks.org/problems/implementing-floyd-warshall2042/1) — Can also find the minimum weight cycle in $\mathcal{O}(V^3)$ time by checking `dist[i][j] + adjMatrix[j][k] + adjMatrix[k][i]` during intermediate vertex updates.

---

## 📚 References

- **GeeksforGeeks Problem:** [Minimum Weight Cycle](https://www.geeksforgeeks.org/problems/minimum-weight-cycle/1)
- **Algorithm Reference:** [Dijkstra's Shortest Path Algorithm](https://www.geeksforgeeks.org/dijkstras-shortest-path-algorithm-greedy-algo-7/)

---

## 👤 Author

- **GitHub:** [imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

![Graph](https://img.shields.io/badge/Topic-Graph-blueviolet?style=flat-square)
![Shortest Path](https://img.shields.io/badge/Algorithm-Shortest_Path-success?style=flat-square)
![Dijkstra](https://img.shields.io/badge/Technique-Dijkstra-blue?style=flat-square)
![GeeksforGeeks](https://img.shields.io/badge/Platform-GeeksforGeeks-298D46?style=flat-square)
![C++](https://img.shields.io/badge/Language-C%2B%2B-00599C?style=flat-square)