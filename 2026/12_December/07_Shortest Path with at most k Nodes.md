# 🟧 Shortest Path with at most k Nodes

<div align="center">

[![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-298D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white)](https://www.geeksforgeeks.org/problems/shortest-path-with-at-most-k-nodes/1)
[![Difficulty](https://img.shields.io/badge/Difficulty-Medium-FFB800?style=for-the-badge)](https://www.geeksforgeeks.org/problems/shortest-path-with-at-most-k-nodes/1)
[![Accuracy](https://img.shields.io/badge/Accuracy-49.99%25-2ECC71?style=for-the-badge)](https://www.geeksforgeeks.org/problems/shortest-path-with-at-most-k-nodes/1)
[![Points](https://img.shields.io/badge/Points-4-blue?style=for-the-badge)](https://www.geeksforgeeks.org/problems/shortest-path-with-at-most-k-nodes/1)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](./LICENSE)

</div>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 📋 Problem Statement

Given a weighted directed graph of `V` vertices numbered from `0` to `V - 1`, represented by a 2D array `edges[][]`, where each element `edges[i] = {u, v, w}` denotes a directed edge from vertex `u` to vertex `v` with cost `w`, along with three integers `src`, `dst`, and `k`.

Find the **minimum cost** to travel from `src` to `dst` using **at most `k` intermediate nodes**. If no such path exists, return `-1`.

> **Note:** Since the graph is directed, the cost from vertex `u` to vertex `v` may differ from the cost from vertex `v` to vertex `u`.

---

## 🧪 Examples

### Example 1
```text
Input:  V = 6, edges[][] = [[0, 1, 10], [1, 2, 20], [1, 3, 10], [2, 5, 30], [3, 4, 10], [4, 5, 10]]
        src = 0, dst = 5, k = 2
Output: 60
Explanation:
- Path 0 -> 1 -> 3 -> 4 -> 5 costs 10 + 10 + 10 + 10 = 40, but uses 3 intermediate nodes (1, 3, 4) > k.
- Path 0 -> 1 -> 2 -> 5 costs 10 + 20 + 30 = 60, and uses 2 intermediate nodes (1, 2) <= k.
- Therefore, the minimum valid cost is 60.
```

### Example 2
```text
Input:  V = 3, edges[][] = [[0, 1, 10], [0, 2, 50], [1, 2, 10]]
        src = 0, dst = 2, k = 1
Output: 20
Explanation:
- Direct path 0 -> 2 costs 50 (0 intermediate nodes).
- Path 0 -> 1 -> 2 costs 10 + 10 = 20 (1 intermediate node <= k).
- Therefore, the minimum valid cost is 20.
```

<details>
<summary><strong>📖 Example Breakdown (Example 1 Walkthrough)</strong></summary>

For `V = 6`, `src = 0`, `dst = 5`, `k = 2`:
- **0 Intermediate Nodes (1 Edge):** From `0`, we can only reach `1` with cost `10`.
- **1 Intermediate Node (2 Edges):** From `1`, we can reach `2` with cost `10 + 20 = 30`, and `3` with cost `10 + 10 = 20`.
- **2 Intermediate Nodes (3 Edges):**
  - From `2`, we reach `5` (`dst`) with cost `30 + 30 = 60`.
  - From `3`, we reach `4` with cost `20 + 10 = 30`.
- **Stop Limit Reached (`stops == k`):** Even though `4 -> 5` would give a cheaper total cost of `40`, reaching `5` through `4` requires `3` intermediate nodes (`1`, `3`, `4`), violating `k = 2`.
- **Final Result:** `60`.

</details>

---

## 🔒 Constraints

- `1 ≤ V ≤ 100`
- `0 ≤ edges.size() ≤ 10^4`
- `0 ≤ src, dst, k < V`
- `0 ≤ u, v < V`
- `1 ≤ w ≤ 10^4`

**Expected Complexities:**
- **Time Complexity:** `O(k * E)`
- **Auxiliary Space:** `O(V)`

---

## 💡 Solution Approaches

A path between `src` and `dst` containing **at most `k` intermediate nodes** consists of **at most `k + 1` edges**. Standard Dijkstra's algorithm fails if used greedily on distance alone because a cheaper subpath might consume too many intermediate nodes and fail to reach `dst` within `k` stops.

---

### Approach 1: Level-Order BFS Traversal (Queue + Adjacency List)

#### Summary & Intuition
Since every level in Breadth-First Search (BFS) expands paths by **one additional edge**, running BFS level-by-level for `k + 1` rounds naturally restricts paths to at most `k` intermediate nodes. We store `{node, cost_so_far}` inside the queue so each path uses its exact accumulated cost for that stop level rather than a prematurely overwritten distance.

```cpp
// Intuition: Each BFS level explores paths with one additional edge, allowing us to stop after k + 1 edges (k intermediate nodes) while tracking the cheapest cost to each vertex.
// Approach: Build an adjacency list, initialize a distance array with INT_MAX (0 for src), and run level-order BFS for at most k + 1 levels, relaxing neighbor costs and pushing improved {node, cost} pairs into the queue.
// Time Complexity: O(k * E), as across k + 1 levels each directed edge is relaxed at most once per level.
// Space Complexity: O(V + E), for storing the adjacency list, distance array, and BFS queue.
class Solution {
  public:
    int findCheapestCost(int V, vector<vector<int>>& edges, int src, int dst, int k) {
        vector<vector<pair<int, int>>> adj(V); // Adjacency list: u -> {v, w}
        for (auto& edge : edges) {
            adj[edge[0]].push_back({edge[1], edge[2]});
        }

        vector<int> dist(V, INT_MAX); // Minimum cost to reach each vertex
        dist[src] = 0;

        queue<pair<int, int>> q; // Stores {current_node, cost_so_far}
        q.push({src, 0});

        int stops = 0; // Tracks intermediate nodes used so far

        while (!q.empty() && stops <= k) {
            int sz = q.size(); // Process all nodes at current stop level

            while (sz--) {
                auto [u, cost] = q.front();
                q.pop();

                for (auto& [v, w] : adj[u]) {
                    if (cost + w < dist[v]) { // Relax edge if cheaper path found
                        dist[v] = cost + w;
                        q.push({v, dist[v]});
                    }
                }
            }
            stops++; // Increment intermediate node count after each level
        }

        return dist[dst] == INT_MAX ? -1 : dist[dst]; // Return -1 if dst unreachable
    }
};

/*
*
* Dry Run
*
* Input: V = 6, edges = [[0, 1, 10], [1, 2, 20], [1, 3, 10], [2, 5, 30], [3, 4, 10], [4, 5, 10]], src = 0, dst = 5, k = 2
* Initial: dist = [0, INF, INF, INF, INF, INF], q = [{0, 0}], stops = 0
*
* Level stops = 0 (0 <= 2): sz = 1
* Pop {0, 0} -> relax neighbor 1 (cost 0 + 10 = 10 < INF): dist[1] = 10, push {1, 10}
* End of level -> stops becomes 1
*
* Level stops = 1 (1 <= 2): sz = 1
* Pop {1, 10} -> relax neighbor 2 (cost 10 + 20 = 30 < INF): dist[2] = 30, push {2, 30}
*             -> relax neighbor 3 (cost 10 + 10 = 20 < INF): dist[3] = 20, push {3, 20}
* End of level -> stops becomes 2
*
* Level stops = 2 (2 <= 2): sz = 2
* Pop {2, 30} -> relax neighbor 5 (cost 30 + 30 = 60 < INF): dist[5] = 60, push {5, 60}
* Pop {3, 20} -> relax neighbor 4 (cost 20 + 10 = 30 < INF): dist[4] = 30, push {4, 30}
* End of level -> stops becomes 3
*
* Loop terminates as stops (3) > k (2)
* Output: dist[5] = 60
*
*/
```

---

### Approach 2: Modified Bellman-Ford Relaxation (Space-Optimized `O(V)`)

#### Summary & Intuition
Standard Bellman-Ford relaxes all edges `V - 1` times to find shortest paths using up to `V - 1` edges. By limiting edge relaxation to **`k + 1` iterations** and isolating each round with a temporary copy `temp = dist`, we directly compute the shortest path using at most `k + 1` edges (`k` intermediate nodes) in optimal **`O(V)`** auxiliary space without building an adjacency list or queue.

```cpp
// Intuition: A path with at most k intermediate nodes contains at most k + 1 edges, so relaxing all edges k + 1 times finds the minimum cost without needing an adjacency list or queue.
// Approach: Initialize dist[] with 1e9 (0 for src) and run k + 1 relaxation rounds; in each round, copy dist into temp so edge updates depend only on the previous round's edge count.
// Time Complexity: O(k * E), where E is the number of edges, since all E edges are scanned in each of the k + 1 iterations.
// Space Complexity: O(V), as only two 1D distance vectors of size V are maintained.
class Solution {
  public:
    int findCheapestCost(int V, vector<vector<int>>& edges, int src, int dst, int k) {
        const int INF = 1e9;
        vector<int> dist(V, INF); // Stores min cost using at most i edges
        dist[src] = 0;

        for (int i = 0; i <= k; i++) { // k intermediate nodes = at most k + 1 edges
            vector<int> temp = dist; // Snapshot prevents cascading updates in same round

            for (auto& edge : edges) {
                int u = edge[0];
                int v = edge[1];
                int w = edge[2];

                if (dist[u] != INF && dist[u] + w < temp[v]) { // Relax edge u -> v
                    temp[v] = dist[u] + w;
                }
            }

            dist = temp; // Commit updated distances for current edge limit
        }

        return dist[dst] == INF ? -1 : dist[dst]; // Return -1 if dst is unreachable
    }
};

/*
*
* Dry Run
*
* Input: V = 3, edges = [[0, 1, 10], [0, 2, 50], [1, 2, 10]], src = 0, dst = 2, k = 1
* Initial: dist = [0, INF, INF]
*
* Iteration i = 0 (at most 1 edge, 0 intermediate nodes):
* temp = [0, INF, INF]
* Edge [0, 1, 10]: dist[0] + 10 = 10 < temp[1] -> temp[1] = 10
* Edge [0, 2, 50]: dist[0] + 50 = 50 < temp[2] -> temp[2] = 50
* Edge [1, 2, 10]: dist[1] is INF -> skipped
* Commit dist = [0, 10, 50]
*
* Iteration i = 1 (at most 2 edges, 1 intermediate node):
* temp = [0, 10, 50]
* Edge [0, 1, 10]: 0 + 10 < 10 is false
* Edge [0, 2, 50]: 0 + 50 < 50 is false
* Edge [1, 2, 10]: dist[1] + 10 = 20 < temp[2] (50) -> temp[2] = 20
* Commit dist = [0, 10, 20]
*
* Loop ends (i <= 1 completed)
* Output: dist[2] = 20
*
*/
```

---

## 🔑 Key Insights

- **Intermediate Nodes vs. Edges:** Having at most `k` intermediate nodes between `src` and `dst` means the path can use **at most `k + 1` edges**. Both `stops <= k` in BFS and `i <= k` (`0` through `k`) in Bellman-Ford execute `k + 1` expansion phases.
- **Preventing Same-Round Cascading:** In Bellman-Ford, updating `dist` in-place would allow a single iteration to relax a chain of multiple edges (`0 -> 1 -> 2 -> 5`), violating the `k`-node cap. Copying `temp = dist` at the start of each round guarantees that iteration `i` only considers paths of length `<= i + 1`.
- **Why Queue Pairs `{u, cost}` Matter in BFS:** Within the same BFS level, a node `u` might have its `dist[u]` updated by another node in that same level. Storing `cost` directly inside the queue entry ensures we expand `u` using the cost valid for the *previous* level.
- **Space Trade-Off:** Level-order BFS uses `O(V + E)` auxiliary space for the adjacency list and queue, whereas Modified Bellman-Ford operates directly on the `edges` input array in **`O(V)`** auxiliary space—matching the problem's exact expected space constraint.

---

## 🚀 Further Exploration

- [Cheapest Flights Within K Stops (LeetCode 787)](https://leetcode.com/problems/cheapest-flights-within-k-stops/) — Identical problem formulation in an airline routing context.
- [Shortest Path in Directed Acyclic Graph (GeeksforGeeks)](https://www.geeksforgeeks.org/problems/shortest-path-in-undirected-graph/1) — Topological sort + edge relaxation in `O(V + E)`.
- [Bellman-Ford Algorithm (GeeksforGeeks)](https://www.geeksforgeeks.org/problems/distance-from-the-source-bellman-ford-algorithm/1) — Shortest paths with negative edge weights and negative cycle detection.
- [Dijkstra's Algorithm (GeeksforGeeks)](https://www.geeksforgeeks.org/problems/implementing-dijkstra-set-1-adjacency-matrix/1) — Greedy shortest path when there is no constraint on intermediate nodes.

---

## 📚 References

- [GeeksforGeeks Problem: Shortest Path with at most k Nodes](https://www.geeksforgeeks.org/problems/shortest-path-with-at-most-k-nodes/1)
- [Bellman-Ford Shortest Path Algorithm — GeeksforGeeks](https://www.geeksforgeeks.org/bellman-ford-algorithm-dp-23/)

---

## 👨‍💻 Author

- [imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

`Graph` `Shortest Path` `BFS` `Queue` `Bellman-Ford` `GeeksforGeeks` `C++`