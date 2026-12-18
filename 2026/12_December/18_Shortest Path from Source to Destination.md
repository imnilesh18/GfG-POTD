# 🟧 Shortest Path from Source to Destination

<p align="left">
  <a href="https://www.geeksforgeeks.org/problems/shortest-path-in-weighted-undirected-graph/1">
    <img src="https://img.shields.io/badge/GeeksforGeeks-POTD-2F8D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white" alt="GeeksforGeeks" />
  </a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge" alt="Difficulty: Medium" />
  <img src="https://img.shields.io/badge/Accuracy-50.0%25-brightgreen?style=for-the-badge" alt="Accuracy: 50.0%" />
  <img src="https://img.shields.io/badge/Points-4-blue?style=for-the-badge" alt="Points: 4" />
  <img src="https://img.shields.io/badge/Submissions-131K%2B-informational?style=for-the-badge" alt="Submissions: 131K+" />
  <img src="https://img.shields.io/badge/Avg%20Time-20m-purple?style=for-the-badge" alt="Average Time: 20m" />
  <img src="https://img.shields.io/badge/Language-C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="Language: C++" />
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="MIT License" />
  </a>
</p>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the [GeeksforGeeks problem](https://www.geeksforgeeks.org/problems/shortest-path-in-weighted-undirected-graph/1).

---

## 📌 Problem Statement

Given an **undirected weighted graph** with `V` vertices numbered from `1` to `V`, represented by an adjacency list `adj[][][]`, where `adj[u]` contains pairs `[v, w]` representing an undirected edge between vertices `u` and `v` with weight `w`.

You are also given two vertices `src` and `dest`. Find the **shortest path** from `src` to `dest`.

- If **multiple shortest paths** exist with the same total weight, return the one whose sequence of vertices is **lexicographically smallest**.
- If **no path exists** between `src` and `dest`, return `{-1}`.

> **Note:** The graph contains only **positive-weighted edges**, and the adjacency list follows **1-based indexing** (so edges for vertex `u` are stored at `adj[u - 1]`).

---

## 🧪 Examples

### Example 1
```text
Input:  adj[][][] = [[[2, 2], [4, 1]], [[1, 2], [5, 5], [3, 4]], [[2, 4], [4, 3], [5, 1]], [[1, 1], [3, 3]], [[2, 5], [3, 1]]]
        src = 1, dest = 5
Output: [1, 4, 3, 5]
Explanation: The shortest path from vertex 1 to vertex 5 is 1 -> 4 -> 3 -> 5 with a total weight of 5.
```

### Example 2
```text
Input:  adj[][][] = [[[2, 1], [3, 1]], [[1, 1], [4, 1], [5, 2]], [[1, 1], [4, 1]], [[2, 1], [3, 1], [6, 1]], [[2, 2], [6, 1]], [[4, 1], [5, 1]]]
        src = 1, dest = 6
Output: [1, 2, 4, 6]
Explanation: There are two shortest paths from 1 to 6 with total weight 3:
             1 -> 2 -> 4 -> 6 and 1 -> 3 -> 4 -> 6.
             Since [1, 2, 4, 6] is lexicographically smaller, it is returned.
```

### Example 3
```text
Input:  adj[][][] = [[[2, 4]], [[1, 4], [3, 2]], [[2, 2]], [[5, 1]], [[4, 1]]]
        src = 1, dest = 5
Output: [-1]
Explanation: Since there is no path between vertices 1 and 5, return [-1].
```

<details>
<summary><b>📖 Example Breakdown (Examples 1 & 2)</b></summary>
<br>

#### Example 1 — `src = 1`, `dest = 5`

1. **Mapping 1-based vertices to 0-based `adj`**:
   - Vertex `1` → `adj[0]`: `(2, w=2)`, `(4, w=1)`
   - Vertex `2` → `adj[1]`: `(1, w=2)`, `(5, w=5)`, `(3, w=4)`
   - Vertex `3` → `adj[2]`: `(2, w=4)`, `(4, w=3)`, `(5, w=1)`
   - Vertex `4` → `adj[3]`: `(1, w=1)`, `(3, w=3)`
   - Vertex `5` → `adj[4]`: `(2, w=5)`, `(3, w=1)`

2. **Step 1 — Run Dijkstra backward from `dest = 5`**:
   - `dist[5] = 0`
   - `dist[3] = 1` (via `5 -> 3`, weight `1`)
   - `dist[4] = 4` (via `3 -> 4`, weight `1 + 3`)
   - `dist[2] = 5` (via `5 -> 2`, weight `5`)
   - `dist[1] = 5` (via `4 -> 1`, weight `4 + 1`)

3. **Step 2 — Rebuild the lexicographically smallest shortest path from `src = 1`**:
   - At `1` (`dist[1] = 5`): neighbor `2` has `dist[2] + 2 = 7 != 5`; neighbor `4` has `dist[4] + 1 = 5 == 5` → move to **`4`**.
   - At `4` (`dist[4] = 4`): neighbor `1` has `dist[1] + 1 = 6 != 4`; neighbor `3` has `dist[3] + 3 = 4 == 4` → move to **`3`**.
   - At `3` (`dist[3] = 1`): only neighbor `5` has `dist[5] + 1 = 1 == 1` → move to **`5`**.
   - **Result**: `[1, 4, 3, 5]` (total weight `1 + 3 + 1 = 5`).

---

#### Example 2 — Why Running Dijkstra from `dest` Breaks Ties Perfectly (`src = 1`, `dest = 6`)

1. **Distances from `dest = 6`**:
   - `dist[6] = 0`
   - `dist[4] = 1`, `dist[5] = 1`
   - `dist[2] = 2`, `dist[3] = 2`
   - `dist[1] = 3`

2. **Greedy forward walk from `src = 1`**:
   - At `1` (`dist[1] = 3`): both neighbor `2` (`2 + 1 = 3`) and neighbor `3` (`2 + 1 = 3`) lie on a shortest path to `6`. Pick the **smaller vertex `2`**.
   - At `2` (`dist[2] = 2`): neighbor `4` gives `1 + 1 = 2` (valid), while `5` gives `1 + 2 = 3` (not shortest). Move to **`4`**.
   - At `4` (`dist[4] = 1`): only neighbor `6` gives `0 + 1 = 1` → reach **`6`**.
   - **Result**: `[1, 2, 4, 6]`.

</details>

---

## 🔒 Constraints

> - `2 <= adj.size() <= 5 * 10⁴`
> - `1 <= adj[i][j][0], src, dest <= adj.size()`
> - `1 <= adj[i][j][1] <= 10⁴`
> - `src != dest`
> - All edge weights are strictly positive (`w >= 1`).

**Expected Complexities**
- **Time Complexity:** `O((V + E) log V)`
- **Auxiliary Space:** `O(V + E)`

---

## 💡 Solution Approaches

### Approach 1: Brute Force — DFS to Explore All Simple Paths

Explore every simple path from `src` to `dest` using DFS and backtracking. Whenever a path reaches `dest`, compare its total weight against `minWeight`; if it is strictly smaller—or tied with a lexicographically smaller vertex sequence—update `bestPath`.

Although conceptually straightforward, the number of simple paths in a graph can grow factorially with `V`, causing Time Limit Exceeded (TLE) on large inputs.

```cpp
// Intuition: Enumerate every simple path from src to dest and track the minimum-weight path, breaking ties lexicographically.
// Approach: Run backtracking DFS from src keeping a visited array, current path, and running weight; update bestPath whenever dest is reached with a smaller weight or equal weight and smaller sequence.
// Time Complexity: O(V! * V) — worst-case factorial number of simple paths, each copied or compared in O(V) time.
// Space Complexity: O(V) — recursion stack, visited array, and path vectors (excluding the input adjacency list).
class Solution {
  public:
    void dfs(int node, int dest, int currDist, vector<vector<vector<int>>> &adj,
             vector<int> &visited, vector<int> &currPath, int &minDist, vector<int> &bestPath) {
        if (currDist > minDist) return; // Prune branches already worse than best found

        if (node == dest) {
            if (currDist < minDist || (currDist == minDist && currPath < bestPath)) { // Keep better or lexicographically smaller path
                minDist = currDist;
                bestPath = currPath;
            }
            return;
        }

        for (auto &edge : adj[node - 1]) { // Convert 1-based vertex to 0-based index
            int adjNode = edge[0];
            int wt = edge[1];

            if (!visited[adjNode]) {
                visited[adjNode] = 1; // Mark neighbor visited for simple path
                currPath.push_back(adjNode);
                dfs(adjNode, dest, currDist + wt, adj, visited, currPath, minDist, bestPath);
                currPath.pop_back(); // Backtrack path
                visited[adjNode] = 0; // Backtrack visited state
            }
        }
    }

    vector<int> shortestPath(vector<vector<vector<int>>> &adj, int src, int dest) {
        // Code here: explore all simple paths via DFS and return the optimal one
        int V = adj.size();
        vector<int> visited(V + 1, 0);
        vector<int> currPath = {src};
        vector<int> bestPath;
        int minDist = INT_MAX;

        visited[src] = 1; // Start traversal at src
        dfs(src, dest, 0, adj, visited, currPath, minDist, bestPath);

        return bestPath.empty() ? vector<int>{-1} : bestPath; // Return {-1} if unreachable
    }
};

/*
*
* Dry Run
* Input: adj = [[[2, 1], [3, 1]], [[1, 1], [4, 1], [5, 2]], [[1, 1], [4, 1]], [[2, 1], [3, 1], [6, 1]], [[2, 2], [6, 1]], [[4, 1], [5, 1]]]
* src = 1, dest = 6, minDist = INF, bestPath = []
*
* Start dfs(1, dist=0, path=[1])
*   visit 2 -> dfs(2, 1, [1, 2])
*     visit 4 -> dfs(4, 2, [1, 2, 4])
*       visit 3 -> dfs(3, 3, [1, 2, 4, 3]) -> dead end (1 visited)
*       visit 6 -> dfs(6, 3, [1, 2, 4, 6]) -> reached dest! minDist = 3, bestPath = [1, 2, 4, 6]
*     visit 5 -> dfs(5, 3, [1, 2, 5])
*       visit 6 -> dfs(6, 4, [1, 2, 5, 6]) -> pruned since 4 > minDist (3)
*   visit 3 -> dfs(3, 1, [1, 3])
*     visit 4 -> dfs(4, 2, [1, 3, 4])
*       visit 2 -> dfs(2, 3, [1, 3, 4, 2]) -> neighbors 5 gives 5 > 3 (pruned)
*       visit 6 -> dfs(6, 3, [1, 3, 4, 6]) -> tie (3 == 3), [1, 3, 4, 6] < [1, 2, 4, 6] is false
*
* Final Output: [1, 2, 4, 6]
*
*/
```

---

### Approach 2: Optimal — Reverse Dijkstra from `dest` + Greedy Path Reconstruction (Accepted)

If you run Dijkstra forward from `src`, breaking ties locally at `dest` (using a `parent[]` array) **does not guarantee** the lexicographically smallest path from the front—you need to decide the smallest vertex starting from `src`, not backward from `dest`.

**The Key Trick:** Run **Dijkstra's algorithm starting from `dest`**! Because the graph is undirected, `dist[u]` gives the exact shortest distance from every vertex `u` **to `dest`**.

Then walk forward starting at `node = src`. At each step while `node != dest`, examine every neighbor `adjNode` with edge weight `wt` that lies on a shortest path to `dest`:
```text
dist[adjNode] != INT_MAX && dist[node] == dist[adjNode] + wt
```
Among all valid neighbors, greedily pick the **smallest vertex number `adjNode`**. Because choosing the earliest smallest vertex at every position strictly wins lexicographical comparison—and every valid neighbor still guarantees an optimal remaining distance to `dest`—the resulting path is mathematically guaranteed to be both shortest and lexicographically smallest.

```cpp
// Intuition: Running Dijkstra backward from dest gives exact shortest distances to dest for every node, allowing a greedy forward walk from src that picks the smallest valid neighbor at each step.
// Approach: Initialize dist[] to INT_MAX with dist[dest] = 0, run Dijkstra using a min-heap (using adj[node - 1] for 1-based indexing), return {-1} if dist[src] is unreachable, then walk from src to dest repeatedly choosing the smallest neighbor satisfying dist[node] == dist[adjNode] + wt.
// Time Complexity: O((V + E) log V) — standard min-heap Dijkstra plus O(V + E) greedy path reconstruction.
// Space Complexity: O(V + E) — distance array, path vector, and priority queue holding up to O(E) entries.
class Solution {
  public:
    vector<int> shortestPath(vector<vector<vector<int>>> &adj, int src, int dest) {
        // Code here: run Dijkstra from dest and greedily rebuild lexicographically smallest path from src
        int V = adj.size(); // Number of vertices numbered 1 to V
        vector<int> dist(V + 1, INT_MAX); // dist[u] stores shortest distance from u to dest

        // Min-heap storing {distance, vertex}
        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;
        dist[dest] = 0; // Distance from dest to itself is 0
        pq.push({0, dest});

        while (!pq.empty()) {
            int d = pq.top().first;
            int node = pq.top().second;
            pq.pop();

            if (d > dist[node]) continue; // Skip outdated heap entry

            for (auto &edge : adj[node - 1]) { // Map 1-based vertex to 0-based adjacency list
                int adjNode = edge[0];
                int wt = edge[1];

                if (d + wt < dist[adjNode]) { // Relax edge if shorter distance to dest is found
                    dist[adjNode] = d + wt;
                    pq.push({dist[adjNode], adjNode});
                }
            }
        }

        if (dist[src] == INT_MAX) return {-1}; // No path exists from src to dest

        vector<int> path;
        int node = src;
        path.push_back(node); // Begin reconstructed path at src

        while (node != dest) {
            int nextNode = -1;

            for (auto &edge : adj[node - 1]) { // Check all incident edges of current vertex
                int adjNode = edge[0];
                int wt = edge[1];

                // Edge lies on a shortest path to dest
                if (dist[adjNode] != INT_MAX && dist[node] == dist[adjNode] + wt) {
                    if (nextNode == -1 || adjNode < nextNode) { // Pick smallest vertex number
                        nextNode = adjNode;
                    }
                }
            }

            node = nextNode; // Advance to chosen neighbor
            path.push_back(node);
        }

        return path;
    }
};

/*
*
* Dry Run
* Input: adj = [[[2, 2], [4, 1]], [[1, 2], [5, 5], [3, 4]], [[2, 4], [4, 3], [5, 1]], [[1, 1], [3, 3]], [[2, 5], [3, 1]]]
* src = 1, dest = 5, V = 5
*
* Reverse Dijkstra from dest = 5:
* Init: dist = [INF, INF, INF, INF, INF, 0], pq = {(0, 5)}
* Pop (0, 5): update dist[2] = 5, dist[3] = 1 -> pq = {(1, 3), (5, 2)}
* Pop (1, 3): update dist[4] = 4 (2 stays 5, 5 stays 0) -> pq = {(4, 4), (5, 2)}
* Pop (4, 4): update dist[1] = 5 (3 stays 1) -> pq = {(5, 1), (5, 2)}
* Pop (5, 1): no improvements
* Pop (5, 2): no improvements
* Final dist[1..5] = [5, 5, 1, 4, 0]
*
* Greedy Path Reconstruction from src = 1 to dest = 5:
* Start: node = 1, path = [1]
* At node 1 (dist=5): edge to 2 has dist[2]+2 = 7 != 5; edge to 4 has dist[4]+1 = 5 == 5 -> nextNode = 4
* Move: node = 4, path = [1, 4]
* At node 4 (dist=4): edge to 1 has dist[1]+1 = 6 != 4; edge to 3 has dist[3]+3 = 4 == 4 -> nextNode = 3
* Move: node = 3, path = [1, 4, 3]
* At node 3 (dist=1): edge to 2 has 9 != 1; edge to 4 has 7 != 1; edge to 5 has dist[5]+1 = 1 == 1 -> nextNode = 5
* Move: node = 5, path = [1, 4, 3, 5]
* Loop terminates since node == dest
*
* Final Output: [1, 4, 3, 5]
*
*/
```

---

### Complexity Comparison

| Approach | Technique | Time Complexity | Auxiliary Space | Status |
| :--- | :--- | :---: | :---: | :---: |
| **Approach 1: Brute Force** | DFS + Backtracking | `O(V! * V)` | `O(V)` | TLE |
| **Approach 2: Optimal** | Reverse Dijkstra + Greedy Walk | `O((V + E) log V)` | `O(V + E)` | Accepted |

---

## 🔑 Key Insights

- **Why Reverse Dijkstra beats Forward Dijkstra:** Lexicographical ordering compares sequences from **left to right (`src` → `dest`)**. Knowing the shortest distance *to `dest`* (`dist[u]`) lets you stand at `src` and immediately choose the smallest neighbor that preserves optimality—something a single forward `parent[]` array cannot decide accurately because ties near `dest` don't correspond to smaller vertex IDs near `src`.
- **Why No Cycle Can Ever Occur During Reconstruction:** Every edge weight satisfies `w >= 1`. Whenever `dist[node] == dist[adjNode] + wt`, it strictly follows that `dist[adjNode] < dist[node]`. Thus the walk moves strictly downhill in distance until `dist == 0` at `dest`.
- **1-Based Vertex vs. 0-Based Adjacency List:** Vertices are numbered `1..V`, so always allocate `dist` of size `V + 1` and access edges of `node` via `adj[node - 1]`.
- **Safe Integer Bounds:** With `V <= 5 × 10⁴` and `w <= 10⁴`, the maximum possible simple path distance is at most `~5 × 10⁸`, well within signed 32-bit `int` (`INT_MAX ≈ 2.14 × 10⁹`). Checking `dist[adjNode] != INT_MAX` during reconstruction also prevents `INT_MAX + wt` overflow on disconnected components.
- **Lazy Deletion in Min-Heap:** `if (d > dist[node]) continue;` skips stale `(distance, node)` pairs cleanly without needing a decrease-key operation.

---

## 🚀 Further Exploration

- **Shortest Path in Weighted Undirected Graph (any optimal path)** — classic forward Dijkstra using a `parent[]` array.
- **Number of Ways to Arrive at Destination** — extend Dijkstra with a `ways[]` DP array counting shortest paths modulo `10⁹ + 7`.
- **Print Shortest Path in Unweighted Graph** — BFS + greedy smallest-neighbor reconstruction from destination.
- **Shortest Path with At Most K Stops / Edges** — modified Bellman-Ford or state-expanded Dijkstra.
- **Follow-Up Question:** What changes if edge weights could be `0`? With zero-weight edges, `dist[node] == dist[adjNode] + 0` could form a zero-weight cycle during reconstruction—you would need to track shortest hop/DAG constraints or run BFS/DFS over the shortest-path subgraph carefully while preventing revisits.

---

## 📚 References

- [GeeksforGeeks — Shortest Path from Source to Destination](https://www.geeksforgeeks.org/problems/shortest-path-in-weighted-undirected-graph/1)
- Dijkstra's Shortest Path Algorithm (Min-Heap / Priority Queue implementation)

---

## 👨‍💻 Author

- [imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

`#GeeksforGeeks` `#Graph` `#Dijkstra` `#ShortestPath` `#LexicographicallySmallest` `#PriorityQueue` `#Greedy` `#Medium` `#CPP` `#GFGPOTD`