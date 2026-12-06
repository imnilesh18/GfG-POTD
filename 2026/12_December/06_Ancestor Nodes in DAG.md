# 🟧 Ancestor Nodes in DAG

<p align="center">
  <a href="https://www.geeksforgeeks.org/problems/ancestor-nodes-in-dag/1">
    <img src="https://img.shields.io/badge/GeeksforGeeks-298D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white" alt="GeeksforGeeks" />
  </a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge" alt="Difficulty: Medium" />
  <img src="https://img.shields.io/badge/Accuracy-75.22%25-brightgreen?style=for-the-badge" alt="Accuracy: 75.22%" />
  <img src="https://img.shields.io/badge/Points-4-blue?style=for-the-badge" alt="Points: 4" />
  <img src="https://img.shields.io/badge/Submissions-6K%2B-purple?style=for-the-badge" alt="Submissions: 6K+" />
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="License: MIT" />
</p>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

<div align="center">

```text
        0
        │
        ▼
        4
       ╱ ╲
      ▼   ▼
     1     3
     │
     ▼
     2
```

*Directed Acyclic Graph (DAG) representation for Example 1*

</div>

---

## 📋 Problem Statement

Given a **Directed Acyclic Graph (DAG)** with `V` vertices numbered from `0` to `V - 1`, represented as an adjacency list `adj[][]`, where `adj[u]` contains all vertices directly reachable from vertex `u`.

Return a **2D array** containing all ancestors of each vertex, **sorted in ascending order**.

> **Definition:** A vertex `u` is considered an **ancestor** of vertex `v` if there exists a directed path from `u` to `v` in the graph (`u ≠ v`).

---

## 🧪 Examples

### Example 1

```text
Input:  adj[][] = [[4], [2], [], [], [1, 3]]
Output: [[], [0, 4], [0, 1, 4], [0, 4], [0]]

Explanation:
- There is no ancestor of 0.
- Ancestors of 1 are 0, 4.
- Ancestors of 2 are 0, 1, 4.
- Ancestors of 3 are 0, 4.
- Ancestors of 4 is 0.
```

### Example 2

```text
Input:  adj[][] = [[1, 2], [2], [3], []]
Output: [[], [0], [0, 1], [0, 1, 2]]

Explanation:
- There is no ancestor of 0.
- Ancestors of 1 is 0.
- Ancestors of 2 are 0, 1.
- Ancestors of 3 are 0, 1, 2.
```

<details>
<summary><b>📖 Example Breakdown (Example 1)</b></summary>

Let's trace all directed paths in `adj = [[4], [2], [], [], [1, 3]]` (`V = 5`):

1. **Vertex `0`:** In-degree is `0` (no incoming edges) $\rightarrow$ **Ancestors:** `[]`
2. **Vertex `4`:** Reachable via `0 -> 4` $\rightarrow$ **Ancestors:** `[0]`
3. **Vertex `1`:** Reachable via `0 -> 4 -> 1` and `4 -> 1` $\rightarrow$ **Ancestors:** `[0, 4]`
4. **Vertex `3`:** Reachable via `0 -> 4 -> 3` and `4 -> 3` $\rightarrow$ **Ancestors:** `[0, 4]`
5. **Vertex `2`:** Reachable via `0 -> 4 -> 1 -> 2`, `4 -> 1 -> 2`, and `1 -> 2` $\rightarrow$ **Ancestors:** `[0, 1, 4]`

Combining all lists in ascending order gives: `[[], [0, 4], [0, 1, 4], [0, 4], [0]]`.

</details>

---

## 🔒 Constraints & Expected Complexities

- $1 \le \text{adj.size()} \le 10^3$
- $0 \le \text{adj}[i][j] < \text{adj.size()}$
- The input graph is guaranteed to be a **Directed Acyclic Graph (DAG)**.

| Metric | Expected Complexity |
| :--- | :--- |
| **Time Complexity** | $\mathcal{O}(V \times (V + E))$ |
| **Auxiliary Space** | $\mathcal{O}(V^2)$ |

---

## 💡 Solution Approaches

### 1. DFS from Each Vertex in Ascending Order (Optimal & Clean)

#### 🧠 Intuition & Summary
Instead of tracing backward from every node to find its ancestors, we can reverse our perspective: if vertex `v` is reachable from vertex `u`, then `u` is an ancestor of `v`. By launching a Depth-First Search (DFS) from each vertex `u = 0, 1, ..., V - 1` in strictly increasing order and appending `u` to every reachable node `v`'s ancestor list, all ancestor lists are constructed **already sorted** without requiring any extra sorting step or `std::set` overhead.

#### 💻 C++ Implementation

```cpp
// Intuition: If vertex v is reachable from vertex u, then u is an ancestor of v. Running DFS from u = 0 to V - 1 in ascending order automatically appends u to ans[v] in sorted order.
// Approach:
// 1. Initialize a 2D vector ans of size V to store ancestors for each vertex.
// 2. Define a helper DFS function that visits all reachable nodes from a fixed ancestor node.
// 3. Loop ancestor from 0 to V - 1, reset a visited array of size V, and trigger DFS.
// 4. Whenever a neighbor nxt is unvisited, mark it visited, append ancestor to ans[nxt], and recurse.
// 5. Return the populated 2D ans vector.
// Time Complexity: O(V * (V + E)), as a complete DFS traversal taking O(V + E) is performed from each of the V vertices.
// Space Complexity: O(V^2), to store all ancestor pairs in the output list (plus O(V) auxiliary space for visited array and recursion stack).

class Solution {
  private:
    // Helper DFS to record 'anc' as an ancestor for all reachable nodes
    void dfs(int anc, int curr, vector<vector<int>> &adj, vector<bool> &vis, vector<vector<int>> &ans) {
        for (int nxt : adj[curr]) {
            if (!vis[nxt]) {
                vis[nxt] = true;          // Mark node visited for current ancestor
                ans[nxt].push_back(anc);  // Add ancestor in ascending order
                dfs(anc, nxt, adj, vis, ans);
            }
        }
    }

  public:
    vector<vector<int>> findAncestors(vector<vector<int>> &adj) {
        int V = adj.size();
        vector<vector<int>> ans(V);

        // Run DFS from each vertex in increasing order (0 to V - 1)
        for (int i = 0; i < V; i++) {
            vector<bool> vis(V, false);
            vis[i] = true;                // Mark source vertex as visited
            dfs(i, i, adj, vis, ans);
        }

        return ans;
    }
};

/*
 * Dry Run
 * Input: V = 5, adj = [[4], [2], [], [], [1, 3]]
 *
 * i = 0 (anc = 0):
 *   dfs(0, 0) visits 4 -> ans[4].push_back(0)
 *   dfs(0, 4) visits 1 -> ans[1].push_back(0), visits 3 -> ans[3].push_back(0)
 *   dfs(0, 1) visits 2 -> ans[2].push_back(0)
 *   State of ans: [[], [0], [0], [0], [0]]
 *
 * i = 1 (anc = 1):
 *   dfs(1, 1) visits 2 -> ans[2].push_back(1)
 *   State of ans: [[], [0], [0, 1], [0], [0]]
 *
 * i = 2 (anc = 2):
 *   adj[2] is empty -> no updates
 *
 * i = 3 (anc = 3):
 *   adj[3] is empty -> no updates
 *
 * i = 4 (anc = 4):
 *   dfs(4, 4) visits 1 -> ans[1].push_back(4), visits 3 -> ans[3].push_back(4)
 *   dfs(4, 1) visits 2 -> ans[2].push_back(4)
 *   State of ans: [[], [0, 4], [0, 1, 4], [0, 4], [0]]
 *
 * Final Output: [[], [0, 4], [0, 1, 4], [0, 4], [0]]
 */
```

---

### 2. Topological Sort (Kahn's BFS) with Ancestor Propagation

#### 🧠 Intuition & Summary
Because the graph is a DAG, we can process vertices in **topological order** using Kahn's Algorithm (BFS). When traversing an edge `u -> v`, all ancestors of `u` are guaranteed to be completely finalized. Thus, `v` simply inherits `u` itself along with every ancestor of `u` using a $V \times V$ boolean lookup table.

#### 💻 C++ Implementation

```cpp
// Intuition: In a DAG, a node's ancestors are its direct parents plus all ancestors of those parents. Processing nodes in topological order ensures all ancestors of u are finalized before propagating them to neighbor v.
// Approach:
// 1. Compute the in-degree of every vertex and push all zero in-degree vertices into a queue.
// 2. Maintain a V x V boolean matrix isAnc where isAnc[v][u] is true if u is an ancestor of v.
// 3. Pop node u from the queue and iterate over each neighbor v in adj[u].
// 4. Mark u as an ancestor of v, copy all ancestors of u to v, and decrement in-degree of v.
// 5. After BFS finishes, scan isAnc[i][j] from j = 0 to V - 1 for each vertex i to build sorted ancestor lists.
// Time Complexity: O(V * (V + E)), as each edge propagates up to V ancestor flags in O(V) time, plus O(V^2) to build the result.
// Space Complexity: O(V^2), for the boolean ancestor matrix and output 2D vector.

class Solution {
  public:
    vector<vector<int>> findAncestors(vector<vector<int>> &adj) {
        int V = adj.size();
        vector<int> indeg(V, 0);

        // Calculate in-degree for each vertex
        for (int u = 0; u < V; u++) {
            for (int v : adj[u]) {
                indeg[v]++;
            }
        }

        // Push all source vertices (in-degree 0) into queue
        queue<int> q;
        for (int i = 0; i < V; i++) {
            if (indeg[i] == 0) {
                q.push(i);
            }
        }

        // isAnc[v][u] = true means u is an ancestor of v
        vector<vector<bool>> isAnc(V, vector<bool>(V, false));

        // Process vertices in topological order
        while (!q.empty()) {
            int u = q.front();
            q.pop();

            for (int v : adj[u]) {
                isAnc[v][u] = true; // u is a direct ancestor of v
                for (int a = 0; a < V; a++) {
                    if (isAnc[u][a]) {
                        isAnc[v][a] = true; // Propagate u's ancestors to v
                    }
                }
                indeg[v]--;
                if (indeg[v] == 0) {
                    q.push(v);
                }
            }
        }

        // Collect ancestors in ascending order for each vertex
        vector<vector<int>> ans(V);
        for (int i = 0; i < V; i++) {
            for (int j = 0; j < V; j++) {
                if (isAnc[i][j]) {
                    ans[i].push_back(j);
                }
            }
        }

        return ans;
    }
};

/*
 * Dry Run
 * Input: V = 4, adj = [[1, 2], [2], [3], []]
 *
 * Initial indeg: [0, 1, 2, 1]
 * Queue initialized with: [0]
 *
 * Pop u = 0:
 *   Edge 0 -> 1: isAnc[1][0] = true, indeg[1] becomes 0 -> push 1
 *   Edge 0 -> 2: isAnc[2][0] = true, indeg[2] becomes 1
 *
 * Pop u = 1:
 *   Edge 1 -> 2: isAnc[2][1] = true, inherits isAnc[2][0] = true, indeg[2] becomes 0 -> push 2
 *
 * Pop u = 2:
 *   Edge 2 -> 3: isAnc[3][2] = true, inherits isAnc[3][0] = true and isAnc[3][1] = true, indeg[3] becomes 0 -> push 3
 *
 * Pop u = 3:
 *   No outgoing edges
 *
 * Collect sorted ancestors:
 *   ans[0] = []
 *   ans[1] = [0]
 *   ans[2] = [0, 1]
 *   ans[3] = [0, 1, 2]
 *
 * Final Output: [[], [0], [0, 1], [0, 1, 2]]
 */
```

---

### 📊 Comparison of Approaches

| Approach | Time Complexity | Auxiliary Space | Pros |
| :--- | :--- | :--- | :--- |
| **DFS from Each Vertex (`0` to `V - 1`)** | $\mathcal{O}(V \times (V + E))$ | $\mathcal{O}(V)$ (excluding output) | Minimal memory overhead; naturally sorted output without extra data structures |
| **Topological Sort (Kahn's BFS)** | $\mathcal{O}(V \times (V + E))$ | $\mathcal{O}(V^2)$ | Classic DAG DP / propagation pattern; avoids recursion stack limits |

---

## 🔑 Key Insights

1. **Free Sorting via Source Ordering:** In Approach 1, iterating source vertices from `0` to `V - 1` guarantees that every vertex's ancestors are discovered in strictly increasing numerical order, eliminating the $\mathcal{O}(\log V)$ factor of `std::set` or a post-processing `std::sort`.
2. **DAG Acyclicity:** Because the graph contains no cycles, every directed path is finite and Kahn's Topological Sort is guaranteed to visit all $V$ vertices without getting stuck.
3. **Bitset Optimization:** For even tighter constant-factor speed in Approach 2 when $V \le 1000$, `std::bitset<1001>` can replace `vector<bool>` to merge ancestor sets in $\mathcal{O}(V / 64)$ bitwise `OR` operations (`anc[v] |= anc[u]`).

---

## 🚀 Further Exploration

- [Topological Sort (GeeksforGeeks)](https://www.geeksforgeeks.org/problems/topological-sort/1)
- [Transitive Closure of a Graph (GeeksforGeeks)](https://www.geeksforgeeks.org/problems/transitive-closure-of-a-graph0930/1)
- [Prerequisite Tasks / Course Schedule (GeeksforGeeks)](https://www.geeksforgeeks.org/problems/prerequisite-tasks/1)
- [All Paths From Source to Target (LeetCode 797)](https://leetcode.com/problems/all-paths-from-source-to-target/)

---

## 📚 References

- **Original Problem:** [Ancestor Nodes in DAG — GeeksforGeeks](https://www.geeksforgeeks.org/problems/ancestor-nodes-in-dag/1)
- **Concepts:** Directed Acyclic Graphs (DAG), Depth-First Search (DFS), Kahn's Topological Sort Algorithm

---

## 👨‍💻 Author

- **GitHub:** [imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

![Graph](https://img.shields.io/badge/Topic-Graph-blue?style=flat-square)
![DFS](https://img.shields.io/badge/Algorithm-DFS-green?style=flat-square)
![Topological Sort](https://img.shields.io/badge/Algorithm-Topological%20Sort-orange?style=flat-square)
![BFS](https://img.shields.io/badge/Algorithm-BFS-teal?style=flat-square)
![DAG](https://img.shields.io/badge/Data%20Structure-DAG-purple?style=flat-square)
![C++](https://img.shields.io/badge/Language-C%2B%2B-00599C?style=flat-square&logo=cplusplus)
![GeeksforGeeks](https://img.shields.io/badge/Platform-GeeksforGeeks-298D46?style=flat-square&logo=geeksforgeeks)