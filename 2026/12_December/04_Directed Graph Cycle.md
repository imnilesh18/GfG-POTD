# 🔄 Directed Graph Cycle

<p align="left">
  <a href="https://www.geeksforgeeks.org/problems/detect-cycle-in-a-directed-graph/1">
    <img src="https://img.shields.io/badge/GeeksforGeeks-298D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white" alt="GeeksforGeeks" />
  </a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-FFB800?style=for-the-badge" alt="Difficulty: Medium" />
  <img src="https://img.shields.io/badge/Accuracy-27.88%25-3B82F6?style=for-the-badge" alt="Accuracy: 27.88%" />
  <img src="https://img.shields.io/badge/Points-4-8B5CF6?style=for-the-badge" alt="Points: 4" />
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge" alt="License: MIT" />
  </a>
</p>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

**Problem Link:** [Directed Graph Cycle — GeeksforGeeks](https://www.geeksforgeeks.org/problems/detect-cycle-in-a-directed-graph/1)  
**Company Tags:** `Flipkart` • `Amazon` • `Microsoft` • `Samsung` • `MakeMyTrip` • `Oracle` • `Goldman Sachs` • `Adobe` • `BankBazaar` • `Rockstand` • `NPCI`  
**Topic Tags:** `Graph` • `DFS` • `BFS` • `Topological Sort`

---

## 📝 Problem Statement

Given a directed graph with `V` vertices, numbered from `0` to `V - 1`, represented by an adjacency list `adj[][]`, where `adj[u]` contains all vertices reachable from vertex `u` through a directed edge, check whether the graph contains a cycle.

Return `true` if a cycle exists; otherwise, return `false`.

> **Note:** The graph may have **multiple connected components**. **Self-loops** (`u -> u`) are allowed, while **repeated edges** are not allowed.

---

## 🧪 Examples

### Example 1
```text
Input:  adj[][] = [[1], [2], [0, 3], []]
Output: true
Explanation: The directed edges form a cycle: 0 -> 1 -> 2 -> 0.
```

### Example 2
```text
Input:  adj[][] = [[1, 2], [2], [3], []]
Output: false
Explanation: All directed paths terminate at vertex 3 without looping back to any ancestor.
```

<details>
<summary><b>📖 Example Breakdown (Click to Expand)</b></summary>

<br>

#### Walkthrough 1: Cyclic Directed Graph (`adj = [[1], [2], [0, 3], []]`)
- **Edges:** `0 -> 1`, `1 -> 2`, `2 -> 0`, `2 -> 3`
- Start DFS at vertex `0`: mark `0` as visited and active in the current recursion path (`pathVis[0] = 1`).
- Move to `1`: mark `1` as visited and active (`pathVis[1] = 1`).
- Move to `2`: mark `2` as visited and active (`pathVis[2] = 1`).
- From `2`, inspect neighbor `0`: `0` is already visited **and** still active in the current path (`pathVis[0] == 1`).
- This confirms a **back-edge** (`2 -> 0`), meaning a cycle exists $\rightarrow$ return `true`.

#### Walkthrough 2: Directed Acyclic Graph (`adj = [[1, 2], [2], [3], []]`)
- **Edges:** `0 -> 1`, `0 -> 2`, `1 -> 2`, `2 -> 3`
- Start DFS at `0` (`pathVis[0] = 1`) $\rightarrow$ visit `1` (`pathVis[1] = 1`) $\rightarrow$ visit `2` (`pathVis[2] = 1`) $\rightarrow$ visit `3` (`pathVis[3] = 1`).
- Vertex `3` has no outgoing edges, so DFS backtracks and resets `pathVis[3] = 0`, `pathVis[2] = 0`, and `pathVis[1] = 0`.
- Back at `0`, DFS inspects the second outgoing edge `0 -> 2`. Although `vis[2]` is `1`, `pathVis[2]` is `0` (vertex `2` is not an active ancestor on the current path).
- Thus `0 -> 2` is a **forward/cross edge**, not a cycle $\rightarrow$ return `false`.

</details>

---

## 🔒 Constraints

- `1 <= adj.size() <= 10^5`
- `0 <= adj[i][j] < adj.size()`

### Expected Complexities
- **Time Complexity:** $\mathcal{O}(V + E)$
- **Auxiliary Space:** $\mathcal{O}(V)$

---

## 💡 Solution Approaches

### 1. Depth-First Search (DFS) with Path Visited Tracking

#### Intuition
In an undirected graph, encountering any already-visited node other than the immediate parent implies a cycle. In a **directed graph**, however, two different directed paths can converge at the same node without forming a cycle (for example, `0 -> 1 -> 2` and `0 -> 2`). A cycle exists **if and only if** DFS encounters an edge pointing to a vertex that is **currently active in the recursion call stack** (a back-edge).

#### C++ Implementation (DFS)
```cpp
// Intuition: In a directed graph, a cycle exists if and only if a DFS traversal encounters a back-edge leading to a vertex currently in the active recursion stack.
// Approach: Maintain two arrays vis and pathVis of size V. Run DFS from every unvisited vertex, marking nodes in both arrays on entry and unmarking pathVis on backtrack. If an adjacent node is already in pathVis, return true.
// Time Complexity: O(V + E) - Every vertex and directed edge is visited at most once across all connected components.
// Space Complexity: O(V) - Uses vis and pathVis arrays of size V along with O(V) recursion call stack space in the worst case.
class Solution {
  private:
    bool dfsCheck(int node, vector<vector<int>>& adj, vector<int>& vis, vector<int>& pathVis) {
        vis[node] = 1; // Mark current node as globally visited
        pathVis[node] = 1; // Mark current node as part of active DFS path

        for (int neighbor : adj[node]) { // Explore all outgoing directed edges
            if (!vis[neighbor]) { // Visit unvisited neighbor recursively
                if (dfsCheck(neighbor, adj, vis, pathVis)) {
                    return true; // Propagate cycle detection upward
                }
            } else if (pathVis[neighbor]) { // Back-edge found to an ancestor in current path
                return true;
            }
        }

        pathVis[node] = 0; // Remove node from active path while backtracking
        return false;
    }

  public:
    bool isCyclic(vector<vector<int>>& adj) {
        int V = adj.size(); // Total number of vertices
        vector<int> vis(V, 0); // Tracks all visited vertices
        vector<int> pathVis(V, 0); // Tracks vertices in current recursion stack

        for (int i = 0; i < V; i++) { // Handle disconnected components
            if (!vis[i]) {
                if (dfsCheck(i, adj, vis, pathVis)) {
                    return true;
                }
            }
        }

        return false; // No cycle found in any component
    }
};

/*
*
* Dry Run
*
* Input: adj = [[1], [2], [0, 3], []], V = 4
* Initially: vis = [0, 0, 0, 0], pathVis = [0, 0, 0, 0]
* i = 0: vis[0] is 0, call dfsCheck(0)
*   vis[0] = 1, pathVis[0] = 1
*   neighbor 1 of 0: vis[1] is 0, call dfsCheck(1)
*     vis[1] = 1, pathVis[1] = 1
*     neighbor 2 of 1: vis[2] is 0, call dfsCheck(2)
*       vis[2] = 1, pathVis[2] = 1
*       neighbor 0 of 2: vis[0] is 1 and pathVis[0] is 1 -> cycle detected, return true
*     dfsCheck(1) returns true
*   dfsCheck(0) returns true
* Final Output: true
*
*/
```

---

### 2. Breadth-First Search (BFS) — Kahn's Algorithm (Topological Sort)

#### Intuition
A **Topological Sort** exists **if and only if** a directed graph is a **Directed Acyclic Graph (DAG)**. When we iteratively peel off vertices with `in-degree == 0`, every vertex belonging to (or blocked by) a directed cycle maintains an `in-degree >= 1` forever and never enters the BFS queue. Consequently, if the total number of processed vertices is less than `V`, the graph contains a cycle.

#### C++ Implementation (BFS / Kahn's Algorithm)
```cpp
// Intuition: A directed graph is acyclic if and only if all its vertices can be arranged in a valid topological ordering. If a cycle exists, vertices in the cycle will never reach an in-degree of zero.
// Approach: Compute the in-degree of every vertex, enqueue all vertices with in-degree 0, and repeatedly pop from the queue while decrementing neighbors' in-degrees. If total processed vertices is less than V, a cycle exists.
// Time Complexity: O(V + E) - Computing in-degrees takes O(V + E) time and each vertex and edge is processed once in BFS.
// Space Complexity: O(V) - Uses an in-degree array of size V and a queue holding at most V vertices.
class Solution {
  public:
    bool isCyclic(vector<vector<int>>& adj) {
        int V = adj.size(); // Total number of vertices
        vector<int> indegree(V, 0); // Store incoming edge count for each vertex

        for (int u = 0; u < V; u++) { // Calculate in-degrees across all edges
            for (int v : adj[u]) {
                indegree[v]++;
            }
        }

        queue<int> q; // Queue for vertices with zero incoming edges
        for (int i = 0; i < V; i++) {
            if (indegree[i] == 0) {
                q.push(i);
            }
        }

        int processedCount = 0; // Count vertices placed in topological order
        while (!q.empty()) {
            int node = q.front();
            q.pop();
            processedCount++; // Vertex resolved without cyclic dependency

            for (int neighbor : adj[node]) { // Remove outgoing edges from current node
                indegree[neighbor]--;
                if (indegree[neighbor] == 0) { // Enqueue neighbor once all prerequisites finish
                    q.push(neighbor);
                }
            }
        }

        return processedCount != V; // Cycle exists if not all vertices were processed
    }
};

/*
*
* Dry Run
*
* Input: adj = [[1, 2], [2], [3], []], V = 4
* In-degrees: indegree[0] = 0, indegree[1] = 1, indegree[2] = 2, indegree[3] = 1
* Initial queue: [0], processedCount = 0
* Pop 0: processedCount = 1, decrement indegree[1] -> 0 (push 1), decrement indegree[2] -> 1
* Pop 1: processedCount = 2, decrement indegree[2] -> 0 (push 2)
* Pop 2: processedCount = 3, decrement indegree[3] -> 0 (push 3)
* Pop 3: processedCount = 4, queue becomes empty
* Check processedCount != V: 4 != 4 is false
* Final Output: false
*
*/
```

---

## 🔑 Key Insights

1. **Undirected vs. Directed Cycle Logic:** Checking `vis[neighbor] && neighbor != parent` works only for undirected graphs. In directed graphs, `vis[neighbor]` alone triggers false positives on diamond-shaped DAGs; distinguishing between **globally visited (`vis`)** and **currently on the recursion stack (`pathVis`)** is essential.
2. **Self-Loops Handled Automatically:** If an edge `u -> u` exists, `pathVis[u]` is already `1` in DFS (immediately returning `true`), and `indegree[u]` never drops to `0` in Kahn's algorithm (leaving `processedCount < V`).
3. **Disconnected Components:** Iterating `i` from `0` to `V - 1` in DFS—or initializing the BFS queue with all zero-in-degree vertices across the graph—ensures cycles in isolated subgraphs are never missed.
4. **Iterative Safety for Deep Graphs:** When `V` approaches `10^5` in a long chain (`0 -> 1 -> 2 -> ... -> 99999`), Kahn's BFS approach avoids deep recursion call stacks entirely while maintaining optimal $\mathcal{O}(V + E)$ time and $\mathcal{O}(V)$ space.

---

## 🚀 Further Exploration

Practice related graph cycle and topological ordering problems on GeeksforGeeks:

- **[Undirected Graph Cycle](https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1)** — Compare undirected parent-tracking DFS/BFS against directed `pathVis` logic.
- **[Topological Sort](https://www.geeksforgeeks.org/problems/topological-sort/1)** — Build the explicit linear ordering of vertices in a DAG using Kahn's algorithm or DFS post-order.
- **[Course Schedule](https://www.geeksforgeeks.org/problems/course-schedule/1)** — Direct real-world application of cycle detection and topological ordering for prerequisite dependencies.
- **[Eventual Safe States](https://www.geeksforgeeks.org/problems/eventual-safe-states/1)** — Identify all vertices in a directed graph that do not lead into any cycle.

---

## 📚 References

- [GeeksforGeeks Problem: Directed Graph Cycle](https://www.geeksforgeeks.org/problems/detect-cycle-in-a-directed-graph/1)
- [GeeksforGeeks Article: Detect Cycle in a Directed Graph](https://www.geeksforgeeks.org/detect-cycle-in-a-directed-graph/)
- [GeeksforGeeks Article: Kahn's Algorithm for Topological Sorting](https://www.geeksforgeeks.org/topological-sorting-indegree-based-solution/)

---

## 🏷️ Tags

`#GeeksforGeeks` `#Graph` `#DirectedGraph` `#CycleDetection` `#DFS` `#BFS` `#KahnsAlgorithm` `#TopologicalSort` `#CPP` `#Medium`

---

## 👨💻 Author

- [imnilesh18](https://github.com/imnilesh18)