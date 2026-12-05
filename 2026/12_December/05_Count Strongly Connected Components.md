# 🟧 Count Strongly Connected Components

<p align="center">
  <a href="https://www.geeksforgeeks.org/problems/strongly-connected-components-kosarajus-algo/1">
    <img src="https://img.shields.io/badge/GeeksforGeeks-298D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white" alt="GeeksforGeeks" />
  </a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-FFB800?style=for-the-badge" alt="Difficulty: Medium" />
  <img src="https://img.shields.io/badge/Accuracy-50.61%25-2EA44F?style=for-the-badge" alt="Accuracy: 50.61%" />
  <img src="https://img.shields.io/badge/Points-4-0366D6?style=for-the-badge" alt="Points: 4" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License: MIT" />
</p>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 📝 Problem Statement

Given a directed graph with `V` vertices labeled from `0` to `V - 1`, represented by an adjacency list `adj[][]`, find the number of **strongly connected components (SCCs)** in the graph.

A **strongly connected component** is a maximal set of vertices in which **every vertex is reachable from every other vertex** in the same set.

---

## 🧪 Examples

### Example 1

```text
Input: adj[][] = [[1], [2], [0, 3], [4], [3, 5], []]
Output: 3
Explanation: The strongly connected components are: {0, 1, 2}, {3, 4} and {5}. Therefore, the total number of SCCs is 3.
```

### Example 2

```text
Input: adj[][] = [[1], [2], [0]]
Output: 1
Explanation: All of the nodes are connected to each other. So, there's only one SCC.
```

<details>
<summary><b>📖 Example Breakdown (Example 1)</b></summary>

Given `V = 6` and directed edges:
- `0 -> 1`, `1 -> 2`, `2 -> 0` (forms a directed cycle among `{0, 1, 2}`)
- `2 -> 3` (one-way bridge from `{0, 1, 2}` into `{3, 4}`)
- `3 -> 4`, `4 -> 3` (forms a directed cycle between `{3, 4}`)
- `4 -> 5` (one-way bridge from `{3, 4}` into `{5}`)
- `5` has no outgoing edges.

Analyzing mutual reachability:
1. **`{0, 1, 2}`:** From any vertex in `{0, 1, 2}`, you can reach the other two by following `0 -> 1 -> 2 -> 0`. Although `3`, `4`, and `5` are reachable from `2`, none of them have a path back to `0`, `1`, or `2`. Thus, `{0, 1, 2}` is one maximal SCC.
2. **`{3, 4}`:** Vertices `3` and `4` can reach each other (`3 -> 4 -> 3`), and `5` is reachable from `4`, but `5` cannot reach `3` or `4`. Thus, `{3, 4}` is the second SCC.
3. **`{5}`:** Vertex `5` has no outgoing edges, so it forms a single-vertex SCC `{5}`.

Total number of SCCs = **`3`**.

</details>

---

## 🔒 Constraints & Expected Complexities

- $1 \le \text{adj.size()} \le 10^5$
- $0 \le \text{adj}[i][j] < \text{adj.size()}$

| Metric | Expected Complexity |
| :--- | :---: |
| **Time Complexity** | $\mathcal{O}(V + E)$ |
| **Auxiliary Space** | $\mathcal{O}(V + E)$ |

---

## 💡 Solution Approaches

### 1. Brute Force Approach (All-Pairs Reachability)

#### Summary & Intuition
By definition, two vertices $u$ and $v$ belong to the same Strongly Connected Component if and only if $u$ can reach $v$ **and** $v$ can reach $u$. We can run a Breadth-First Search (BFS) from every vertex $i \in [0, V - 1]$ to populate a $V \times V$ reachability matrix `reach[i][j]`. Afterward, we group all unvisited vertices $j$ that are mutually reachable with $i$ (`reach[i][j] && reach[j][i]`) into a single component.

> **Note:** While intuitive, storing a $V \times V$ matrix takes $\mathcal{O}(V^2)$ space and $\mathcal{O}(V(V + E))$ time, which exceeds limits when $V = 10^5$.

```cpp
// Intuition: Two vertices belong to the same SCC if and only if each vertex can reach the other in the directed graph.
// Approach: Run BFS from every vertex to build a V x V reachability matrix, then iterate through unvisited vertices and group all mutually reachable vertices into one SCC.
// Time Complexity: O(V * (V + E)), where V is the number of vertices and E is the number of edges, due to running BFS from all V vertices.
// Space Complexity: O(V^2) to store the all-pairs reachability matrix.
class Solution {
  public:
    int countSCC(vector<vector<int>>& adj) {
        // code here
        int V = adj.size(); // Total number of vertices
        vector<vector<bool>> reach(V, vector<bool>(V, false)); // reach[i][j] is true if j is reachable from i

        // Compute reachability from every vertex using BFS
        for (int i = 0; i < V; ++i) {
            queue<int> q;
            q.push(i);
            reach[i][i] = true;

            while (!q.empty()) {
                int curr = q.front();
                q.pop();

                for (int next : adj[curr]) {
                    if (!reach[i][next]) {
                        reach[i][next] = true; // Mark next vertex as reachable from i
                        q.push(next);
                    }
                }
            }
        }

        vector<bool> vis(V, false); // Tracks vertices already assigned to an SCC
        int sccCount = 0;

        // Group mutually reachable vertices into strongly connected components
        for (int i = 0; i < V; ++i) {
            if (!vis[i]) {
                ++sccCount; // Found a new SCC
                vis[i] = true;

                for (int j = i + 1; j < V; ++j) {
                    if (!vis[j] && reach[i][j] && reach[j][i]) {
                        vis[j] = true; // j is mutually reachable with i, so same SCC
                    }
                }
            }
        }

        return sccCount;
    }
};

/*
 *
 * Dry Run
 *
 * Input: adj = [[1], [2], [0, 3], [4], [3, 5], []], V = 6
 *
 * Step 1: Build reachability matrix via BFS from each node
 * From 0, 1, 2: can reach {0, 1, 2, 3, 4, 5}
 * From 3, 4: can reach {3, 4, 5}
 * From 5: can reach {5}
 *
 * Step 2: Group mutually reachable vertices
 * i = 0 (unvisited): sccCount = 1, vis[0] = true; nodes 1 and 2 have mutual reachability with 0 -> vis[1] = vis[2] = true
 * i = 1, 2: already visited, skip
 * i = 3 (unvisited): sccCount = 2, vis[3] = true; node 4 has mutual reachability with 3 -> vis[4] = true
 * i = 4: already visited, skip
 * i = 5 (unvisited): sccCount = 3, vis[5] = true
 *
 * Output: 3
 *
 */
```

---

### 2. Optimized Approach (Kosaraju's Two-Pass DFS Algorithm)

#### Summary & Intuition
If we reverse all directed edges in the graph (creating the **transpose graph**), every SCC remains intact because mutual paths inside a cycle stay mutual when reversed. However, the one-way edges connecting *different* SCCs flip direction.

By first ordering vertices by their **DFS finishing times** using a stack, the top of the stack is guaranteed to belong to a **source SCC** in the original graph—which becomes a **sink SCC** (having no outgoing edges to other SCCs) in the transposed graph. Running DFS on the transposed graph in stack order isolates one complete SCC per traversal without leaking into adjacent components.

#### Step-by-Step Algorithm
1. **First Pass (Order by Finish Time):** Run DFS on the original graph `adj` for every unvisited vertex. Once all descendants of a vertex `u` are explored, push `u` onto `stack<int> st`.
2. **Transpose the Graph:** Create `revAdj` of size `V` and reverse every directed edge `u -> v` into `v -> u`.
3. **Second Pass (Count SCCs on Reversed Graph):** Reset the `vis` array. Pop vertices from `st` one by one; whenever an unvisited vertex `u` is popped, increment `sccCount` and run DFS on `revAdj` from `u` to mark its entire SCC as visited.

```cpp
// Intuition: Reversing all edges preserves internal SCC cycles while reversing inter-SCC edges; traversing the reversed graph in decreasing DFS finish-time order prevents DFS from leaking across SCC boundaries.
// Approach: Perform Kosaraju's algorithm in three steps: push vertices onto a stack by DFS finish time on the original graph, build the reversed (transpose) graph, and run DFS on the reversed graph in stack order to count SCCs.
// Time Complexity: O(V + E), as we perform two linear DFS traversals and one linear pass to reverse the edges.
// Space Complexity: O(V + E) to store the reversed adjacency list, visited array, recursion stack, and finishing-time stack.
class Solution {
  private:
    // First DFS pass: records vertices in order of completion (finish time)
    void dfsOrder(int u, vector<vector<int>>& adj, vector<bool>& vis, stack<int>& st) {
        vis[u] = true;
        for (int v : adj[u]) {
            if (!vis[v]) {
                dfsOrder(v, adj, vis, st);
            }
        }
        st.push(u); // Push vertex after exploring all reachable neighbors
    }

    // Second DFS pass: explores all vertices belonging to the same SCC in the reversed graph
    void dfsReverse(int u, vector<vector<int>>& revAdj, vector<bool>& vis) {
        vis[u] = true;
        for (int v : revAdj[u]) {
            if (!vis[v]) {
                dfsReverse(v, revAdj, vis);
            }
        }
    }

  public:
    int countSCC(vector<vector<int>>& adj) {
        // code here
        int V = adj.size(); // Total number of vertices
        vector<bool> vis(V, false);
        stack<int> st;

        // Step 1: Fill stack with vertices sorted by their DFS finishing times
        for (int i = 0; i < V; ++i) {
            if (!vis[i]) {
                dfsOrder(i, adj, vis, st);
            }
        }

        // Step 2: Build the transpose (reversed) graph
        vector<vector<int>> revAdj(V);
        for (int u = 0; u < V; ++u) {
            for (int v : adj[u]) {
                revAdj[v].push_back(u); // Reverse edge u -> v to v -> u
            }
        }

        // Step 3: Process vertices in decreasing finish-time order on the reversed graph
        fill(vis.begin(), vis.end(), false);
        int sccCount = 0;

        while (!st.empty()) {
            int u = st.top();
            st.pop();

            if (!vis[u]) {
                ++sccCount; // Each unvisited node from stack starts a distinct SCC
                dfsReverse(u, revAdj, vis);
            }
        }

        return sccCount;
    }
};

/*
 *
 * Dry Run
 *
 * Input: adj = [[1], [2], [0, 3], [4], [3, 5], []], V = 6
 *
 * Step 1: First DFS pass (dfsOrder)
 * Start at 0 -> visits 1 -> visits 2 -> visits 3 -> visits 4 -> visits 5
 * 5 finishes first, then 4, 3, 2, 1, 0
 * Stack from bottom to top: [5, 4, 3, 2, 1, 0] (top = 0)
 *
 * Step 2: Build reversed graph (revAdj)
 * revAdj = [[2], [0], [1], [2, 4], [3], [4]]
 *
 * Step 3: Second DFS pass (dfsReverse) popping from stack
 * Reset vis = [false, false, false, false, false, false], sccCount = 0
 * Pop 0 (unvisited): sccCount = 1, dfsReverse(0) visits 0 -> 2 -> 1
 * Pop 1 (visited): skip
 * Pop 2 (visited): skip
 * Pop 3 (unvisited): sccCount = 2, dfsReverse(3) visits 3 -> 4 (2 is already visited)
 * Pop 4 (visited): skip
 * Pop 5 (unvisited): sccCount = 3, dfsReverse(5) visits 5 (4 is already visited)
 *
 * Output: 3
 *
 */
```

---

## 🔑 Key Insights

- **Why Reversing Edges Works:** Reversing every edge turns any directed cycle $u \to v \to \dots \to u$ into $u \leftarrow v \leftarrow \dots \leftarrow u$, so internal reachability inside an SCC never changes. Meanwhile, condensation DAG edges between distinct SCCs flip direction.
- **Why Finish-Time Ordering Matters:** In any directed graph, the vertex with the highest DFS finish time is guaranteed to lie inside an SCC with no incoming inter-SCC edges (a source SCC). Once all edges are reversed, that component becomes a **sink SCC** with zero outgoing inter-SCC edges, guaranteeing that `dfsReverse` stops cleanly at the exact boundary of that SCC.
- **Two-Pass Linearity:** Even though two separate DFS runs and a graph transposition are performed, each vertex and edge is visited a constant number of times, achieving optimal $\mathcal{O}(V + E)$ runtime.

---

## 🔍 Further Exploration

- [Strongly Connected Components (Tarjan's Algorithm)](https://www.geeksforgeeks.org/tarjan-algorithm-find-strongly-connected-components/) — Find SCCs in a **single DFS pass** using discovery times and low-link values without explicitly building a transpose graph.
- [Mother Vertex](https://www.geeksforgeeks.org/problems/mother-vertex/1) — Practice DFS finish-time properties to find a vertex from which all other vertices are reachable.
- [Bridge edge in a graph](https://www.geeksforgeeks.org/problems/bridge-edge-in-graph/1) — Explore connectivity and component decomposition in undirected graphs.
- [Detect cycle in a directed graph](https://www.geeksforgeeks.org/problems/detect-cycle-in-a-directed-graph/1) — Understand back-edges and recursion stack tracking in directed graphs.

---

## 📚 References

- **GeeksforGeeks Problem:** [Count Strongly Connected Components (Kosaraju's Algo)](https://www.geeksforgeeks.org/problems/strongly-connected-components-kosarajus-algo/1)
- **Algorithm Editorial:** [Kosaraju's Algorithm for Strongly Connected Components — GeeksforGeeks](https://www.geeksforgeeks.org/strongly-connected-components/)

---

## 👨‍💻 Author

- [imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

![Graph](https://img.shields.io/badge/Topic-Graph-informational?style=flat-square)
![DFS](https://img.shields.io/badge/Algorithm-DFS-informational?style=flat-square)
![Kosaraju's Algorithm](https://img.shields.io/badge/Algorithm-Kosaraju's%20Algorithm-informational?style=flat-square)
![Stack](https://img.shields.io/badge/Data%20Structure-Stack-informational?style=flat-square)
![GeeksforGeeks](https://img.shields.io/badge/Platform-GeeksforGeeks-298D46?style=flat-square)