# 🟧 Euler Circuit and Path

<p align="left">
  <a href="https://www.geeksforgeeks.org/problems/euler-circuit-and-path/1">
    <img src="https://img.shields.io/badge/GeeksforGeeks-Euler_Circuit_and_Path-2F8D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white" alt="GeeksforGeeks" />
  </a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-FFB800?style=for-the-badge" alt="Difficulty: Medium" />
  <img src="https://img.shields.io/badge/Accuracy-50.89%25-2EA44F?style=for-the-badge" alt="Accuracy: 50.89%" />
  <img src="https://img.shields.io/badge/Points-4-0969DA?style=for-the-badge" alt="Points: 4" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="MIT License" />
</p>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 📝 Problem Statement

An **Eulerian Path** is a path in a graph that visits **every edge exactly once**. An **Eulerian Circuit** is an Eulerian Path that **starts and ends at the same vertex**.

Given an undirected graph represented by an adjacency list `adj[][]`, where `adj[i]` contains all vertices connected to vertex `i` by an edge, determine whether the graph contains an Eulerian Path or an Eulerian Circuit:

- Return **`2`** if the graph contains an **Eulerian Circuit**.
- Return **`1`** if the graph contains an **Eulerian Path** (but not an Eulerian Circuit).
- Return **`0`** if the graph contains **neither**.

---

## 📊 Examples

### Example 1
```text
Input: adj[][] = [[1, 2], [0, 2], [0, 1]]
Output: 2
Explanation: Following is an Eulerian circuit in the mentioned graph: 1 -> 2 -> 0 -> 1
```

### Example 2
```text
Input: adj[][] = [[1, 2], [0], [0]]
Output: 1
Explanation: Following is an Eulerian path in the mentioned graph: 1 -> 0 -> 2
```

<details>
<summary><b>📖 Example Breakdown</b></summary>
<br>

**Walkthrough for Example 1 (`adj = [[1, 2], [0, 2], [0, 1]]`):**
- **Graph Structure:** A triangle formed by vertices `0`, `1`, and `2` with edges `(0, 1)`, `(1, 2)`, and `(0, 2)`.
- **Vertex Degrees:**
  - `degree(0) = 2` (even)
  - `degree(1) = 2` (even)
  - `degree(2) = 2` (even)
- **Connectivity:** All vertices with non-zero degree belong to a single connected component.
- **Conclusion:** Since there are `0` vertices with an odd degree and all edges are connected, we can traverse every edge once and return to the starting vertex (`1 -> 2 -> 0 -> 1`). Hence, the output is **`2`**.

**Walkthrough for Example 2 (`adj = [[1, 2], [0], [0]]`):**
- **Graph Structure:** A path graph `1 — 0 — 2`.
- **Vertex Degrees:**
  - `degree(0) = 2` (even)
  - `degree(1) = 1` (odd)
  - `degree(2) = 1` (odd)
- **Connectivity:** All vertices `{0, 1, 2}` belong to one connected component.
- **Conclusion:** There are exactly `2` vertices with odd degree (`1` and `2`). Any valid traversal of all edges must start at one odd-degree vertex and end at the other (`1 -> 0 -> 2`). Thus, an Eulerian Path exists (not a circuit), and the output is **`1`**.

</details>

---

## ⚙️ Constraints & Expected Complexities

> - $1 \le \text{adj.size()} \le 10^5$
> - $0 \le \text{adj}[i][j] < \text{adj.size()}$
> - **Expected Time Complexity:** $O(V + E)$
> - **Expected Auxiliary Space:** $O(V)$

---

## 💡 Solution Approaches

### 1. Brute Force Approach (Backtracking Over All Edges)

#### Summary & Intuition
A naive way to check for an Eulerian Path or Circuit is to assign every undirected edge a unique ID and use **backtracking (DFS)** from every possible starting vertex `start` (`0` to `V - 1`). At each step, we try traversing every unused incident edge until all $E$ edges are used:
- If all $E$ edges are traversed and the traversal finishes back at `start`, an **Eulerian Circuit (`2`)** exists.
- If all $E$ edges are traversed from some `start` (without returning to `start`), an **Eulerian Path (`1`)** exists.
- Otherwise, neither exists (`0`).

While conceptually direct, exploring all edge permutations takes factorial time and results in **Time Limit Exceeded (TLE)** for large graphs.

```cpp
// Intuition: Try starting at every vertex and recursively explore all unvisited edges via backtracking to see if all edges can be traversed once.
// Approach:
// 1. Assign a unique ID to every undirected edge and count total edges E.
// 2. If E == 0, return 2 immediately as zero edges vacuously form an Eulerian Circuit.
// 3. Run backtracking DFS from each vertex; if all E edges are used and we end at start, record an Eulerian Circuit (2).
// 4. If all E edges are used without returning to start, record an Eulerian Path (1).
// Time Complexity: O(V * E!) - In the worst case, backtracking explores all permutations of E edges from each of the V starting vertices.
// Space Complexity: O(V + E) - Stores the edge-indexed adjacency list, visited edge array, and recursion call stack up to depth E.

class Solution {
  private:
    bool dfs(int curr, int start, int usedEdges, int totalEdges,
             vector<vector<pair<int, int>>>& graph, vector<bool>& visitedEdge,
             bool& hasCircuit, bool& hasPath) {
        if (usedEdges == totalEdges) {
            if (curr == start) {
                hasCircuit = true; // All edges used and returned to start
            } else {
                hasPath = true; // All edges used ending at a different vertex
            }
            return hasCircuit;
        }

        for (auto& edge : graph[curr]) {
            int nextNode = edge.first;
            int edgeId = edge.second;

            if (!visitedEdge[edgeId]) {
                visitedEdge[edgeId] = true; // Choose edge
                if (dfs(nextNode, start, usedEdges + 1, totalEdges, graph, visitedEdge, hasCircuit, hasPath)) {
                    return true; // Early exit once an Eulerian Circuit is confirmed
                }
                visitedEdge[edgeId] = false; // Backtrack
            }
        }
        return false;
    }

  public:
    int isEulerCircuit(vector<vector<int>>& adj) {
        // code here
        int V = adj.size();
        vector<vector<pair<int, int>>> graph(V);
        int edgeId = 0;

        // Build undirected graph with unique edge IDs
        for (int u = 0; u < V; u++) {
            for (int v : adj[u]) {
                if (u < v) {
                    graph[u].push_back({v, edgeId});
                    graph[v].push_back({u, edgeId});
                    edgeId++;
                } else if (u == v) {
                    graph[u].push_back({v, edgeId++}); // Handle self-loop if present
                }
            }
        }

        if (edgeId == 0) {
            return 2; // Graph with no edges has an Eulerian Circuit
        }

        bool hasCircuit = false;
        bool hasPath = false;
        vector<bool> visitedEdge(edgeId, false);

        for (int start = 0; start < V; start++) {
            if (!graph[start].empty()) {
                dfs(start, start, 0, edgeId, graph, visitedEdge, hasCircuit, hasPath);
                if (hasCircuit) {
                    return 2;
                }
            }
        }

        return hasPath ? 1 : 0;
    }
};

/*
*
* Dry Run
*
* Input: adj = [[1, 2], [0], [0]], V = 3
* Unique edges assigned: edge 0 is (0, 1) and edge 1 is (0, 2), totalEdges = 2
*
* start = 0:
*   Take edge 0 to node 1 -> stuck (no unused edges from 1), backtrack
*   Take edge 1 to node 2 -> stuck (no unused edges from 2), backtrack
*
* start = 1:
*   Take edge 0 to node 0 -> take edge 1 to node 2 -> usedEdges == 2 == totalEdges
*   curr (2) != start (1) -> hasPath becomes true
*
* Final Output: 1
*
*/
```

---

### 2. Optimized Approach (Euler's Degree Theorem + BFS Connectivity)

#### Summary & Intuition
By **Euler's Theorem for Undirected Graphs**, we do not need to construct the actual traversal path to check its existence. Two simple mathematical properties completely determine the answer in linear time:
1. **Connectivity of Non-Zero Degree Vertices:** Every vertex that has at least one incident edge (`adj[i].size() > 0`) must belong to the **same connected component**. (Isolated vertices with degree `0` have no edges to traverse, so they do not affect Eulerian properties.)
2. **Parity of Vertex Degrees:** Every time a path passes through an intermediate vertex, it enters via one edge and exits via another, consuming `2` incident edges:
   - **`0` odd-degree vertices:** Every vertex has an even degree, allowing a closed tour that starts and ends at the same vertex (**Eulerian Circuit $\rightarrow 2$**).
   - **`2` odd-degree vertices:** One odd-degree vertex serves as the start point and the other as the end point (**Eulerian Path $\rightarrow 1$**).
   - **More than `2` odd-degree vertices:** Impossible to traverse all edges in a single continuous trail (**Neither $\rightarrow 0$**).

```cpp
// Intuition: An undirected graph has an Eulerian Circuit if all non-zero degree vertices are connected and 0 vertices have odd degree, or an Eulerian Path if exactly 2 vertices have odd degree.
// Approach:
// 1. Scan all vertices to count how many have an odd degree (oddDegreeCount) and find the first vertex (start) with degree > 0.
// 2. If start == -1 (the graph has 0 edges), return 2 immediately as an empty edge set vacuously forms an Eulerian Circuit.
// 3. Run BFS starting from 'start' to mark all reachable vertices in a visited array.
// 4. Verify that every vertex with degree > 0 was visited; if any vertex with edges is unvisited, return 0 (disconnected components).
// 5. Return 2 if oddDegreeCount == 0, return 1 if oddDegreeCount == 2, otherwise return 0.
// Time Complexity: O(V + E) - Counting degrees takes O(V), and BFS visits every vertex and edge at most once in O(V + E).
// Space Complexity: O(V) - Uses a boolean visited array and BFS queue of size at most V.

class Solution {
  public:
    int isEulerCircuit(vector<vector<int>>& adj) {
        // code here - check connectivity of active vertices and parity of vertex degrees
        int V = adj.size();
        int start = -1;
        int oddDegreeCount = 0;

        // Locate a starting vertex with edges and count odd-degree vertices
        for (int i = 0; i < V; i++) {
            if (adj[i].size() > 0 && start == -1) {
                start = i;
            }
            if (adj[i].size() % 2 != 0) {
                oddDegreeCount++;
            }
        }

        // Graph with zero edges vacuously satisfies Eulerian Circuit conditions
        if (start == -1) {
            return 2;
        }

        // BFS to verify all vertices with non-zero degree lie in one connected component
        vector<bool> visited(V, false);
        queue<int> q;
        q.push(start);
        visited[start] = true;

        while (!q.empty()) {
            int curr = q.front();
            q.pop();

            for (int neighbor : adj[curr]) {
                if (!visited[neighbor]) {
                    visited[neighbor] = true;
                    q.push(neighbor);
                }
            }
        }

        // Any unvisited vertex with edges means edges are split across disconnected components
        for (int i = 0; i < V; i++) {
            if (adj[i].size() > 0 && !visited[i]) {
                return 0;
            }
        }

        // Determine result using Euler's degree parity rules
        if (oddDegreeCount == 0) {
            return 2; // Eulerian Circuit
        }
        if (oddDegreeCount == 2) {
            return 1; // Eulerian Path
        }

        return 0; // Neither Eulerian Path nor Circuit
    }
};

/*
*
* Dry Run
*
* Input: adj = [[1, 2], [0, 2], [0, 1]], V = 3
*
* Step 1 (Degree & Start Scan):
* i = 0 -> degree = 2 (even), start = 0, oddDegreeCount = 0
* i = 1 -> degree = 2 (even), start = 0, oddDegreeCount = 0
* i = 2 -> degree = 2 (even), start = 0, oddDegreeCount = 0
*
* Step 2 (BFS Connectivity from start = 0):
* Queue starts with [0], visited = [true, false, false]
* Pop 0 -> visit neighbors 1 and 2, visited = [true, true, true]
* Pop 1 and 2 -> all neighbors already visited, BFS finishes
*
* Step 3 (Component & Parity Verification):
* All vertices with degree > 0 are visited
* oddDegreeCount == 0 -> returns 2
*
* Final Output: 2
*
*/
```

---

## 🔑 Key Insights

- **Isolated Vertices Are Harmless:** An Eulerian Path or Circuit requires visiting every **edge** once—not every vertex. Therefore, vertices with `degree == 0` can safely remain unvisited without invalidating an Eulerian Circuit or Path.
- **Zero-Edge Edge Case (`start == -1`):** If `adj` contains only isolated vertices (no edges at all), `start` remains `-1`. Returning `2` handles this cleanly without indexing out of bounds in BFS.
- **Handshaking Lemma Guarantee:** In any undirected graph, the sum of all vertex degrees equals $2E$ (an even number), so `oddDegreeCount` is always even (`0, 2, 4, ...`). Checking `oddDegreeCount == 0` and `oddDegreeCount == 2` covers all valid cases.
- **Linear Scalability:** Avoiding path simulation reduces time complexity from exponential/factorial down to optimal $O(V + E)$, easily passing within constraints ($V \le 10^5$).

---

## 🚀 Further Exploration

- **[Eulerian Path in an Undirected Graph (GFG)](https://www.geeksforgeeks.org/problems/eulerian-path-in-an-undirected-graph5052/1):** Adjacency matrix variation of checking Eulerian Path existence.
- **[Hierholzer's Algorithm for Directed Graphs (GFG)](https://www.geeksforgeeks.org/hierholzers-algorithm-directed-graph/):** Learn how to actually **reconstruct** the Eulerian Circuit/Path in $O(V + E)$ time.
- **[Bridge Edge in a Graph (GFG)](https://www.geeksforgeeks.org/problems/bridge-edge-in-a-graph/1):** Understand bridges, which are critical to Fleury's Algorithm for constructing Eulerian trails.
- **[Undirected Graph Cycle (GFG)](https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1):** Practice foundational BFS/DFS traversal and degree/component reasoning.

---

## 📚 References

- **Problem Link:** [GeeksforGeeks — Euler Circuit and Path](https://www.geeksforgeeks.org/problems/euler-circuit-and-path/1)
- **Editorial Article:** [GeeksforGeeks — Eulerian Path and Circuit for Undirected Graph](https://www.geeksforgeeks.org/eulerian-path-and-circuit/)

---

## 👨‍💻 Author

- [imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

`#GeeksforGeeks` `#Graph` `#EulerianPath` `#EulerianCircuit` `#BFS` `#DFS` `#CPlusPlus` `#DSA`