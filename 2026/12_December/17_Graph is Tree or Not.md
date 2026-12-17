# 🌳 Graph is Tree or Not

<div align="center">

[![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-298D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white)](https://www.geeksforgeeks.org/problems/is-it-a-tree/1)
[![Difficulty](https://img.shields.io/badge/Difficulty-Medium-FFB800?style=for-the-badge)](#)
[![Accuracy](https://img.shields.io/badge/Accuracy-54.18%25-2EA44F?style=for-the-badge)](#)
[![Submissions](https://img.shields.io/badge/Submissions-53K+-0A66C2?style=for-the-badge)](#)
[![Points](https://img.shields.io/badge/Points-4-6F42C1?style=for-the-badge)](#)
[![Average Time](https://img.shields.io/badge/Avg%20Time-20m-555555?style=for-the-badge)](#)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](./LICENSE)

</div>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 📑 Table of Contents

- [Problem Statement](#-problem-statement)
- [Examples](#-examples)
- [Constraints & Expected Complexities](#-constraints--expected-complexities)
- [Solution Approaches](#-solution-approaches)
  - [Approach 1: Direct Definition Check (Edge Set + Recursive DFS)](#approach-1-direct-definition-check-edge-set--recursive-dfs)
  - [Approach 2: Optimized Iterative DFS (Edge Count Theorem)](#approach-2-optimized-iterative-dfs-edge-count-theorem)
  - [Approach 3: Optimized Disjoint Set Union (Union-Find)](#approach-3-optimized-disjoint-set-union-union-find)
  - [Complexity Comparison](#complexity-comparison)
- [Key Insights](#-key-insights)
- [Further Exploration](#-further-exploration)
- [References](#-references)
- [Author](#-author)
- [Tags](#-tags)
- [License](#-license)

---

## 📝 Problem Statement

Given an undirected graph with **`V`** vertices numbered from `0` to `V - 1` and an edge list `edges[][]`, where each edge is represented as `[u, v]` indicating an edge between vertices `u` and `v`, check whether the graph is a **tree**.

Return `true` if the graph is a tree; otherwise, return `false`.

> **Important Note:** The input graph can contain **self-loops** (`u == v`) and **multiple (parallel) edges** between the same pair of vertices.

---

## 🧪 Examples

### Example 1

```text
Input:  V = 4, edges = [[0, 1], [0, 2], [1, 2], [2, 3]]
Output: false
Explanation: The graph contains a cycle, therefore it is not a tree.
```

### Example 2

```text
Input:  V = 4, edges = [[0, 1], [1, 2], [2, 3]]
Output: true
Explanation: Every node is connected and the graph has no cycles, so it is a tree.
```

<details>
<summary><b>📖 Example Breakdown</b></summary>

<br>

**Example 1:** `V = 4`, `edges = [[0, 1], [0, 2], [1, 2], [2, 3]]`

```text
    0 --- 1
     \   /
      \ /
       2 --- 3
```

- Total vertices `V = 4`, so a tree must have exactly `V - 1 = 3` edges.
- Here `edges.size() = 4 != 3`, which already proves there is a cycle (`0 - 1 - 2 - 0`).
- Result: **`false`**.

**Example 2:** `V = 4`, `edges = [[0, 1], [1, 2], [2, 3]]`

```text
    0 --- 1 --- 2 --- 3
```

- Total vertices `V = 4`, total edges `E = 3 == V - 1`.
- Starting traversal from vertex `0` visits `0 -> 1 -> 2 -> 3` (`4` unique vertices).
- Zero spare edges exist for self-loops, parallel edges, or cycles, and every vertex is reachable.
- Result: **`true`**.

**Tricky Multigraph Edge Cases (Why `E == V - 1` Alone Is NOT Enough):**

```text
Self-loop case:      V = 2, edges = [[0, 0]]            -> E = 1 == V - 1, but vertex 1 is isolated  -> false
Parallel-edge case:  V = 3, edges = [[0, 1], [0, 1]]    -> E = 2 == V - 1, but vertex 2 is isolated  -> false
Triangle + isolated: V = 4, edges = [[0,1],[1,2],[0,2]] -> E = 3 == V - 1, but vertex 3 is isolated  -> false
Single vertex:       V = 1, edges = []                  -> E = 0 == V - 1, vertex 0 is reachable     -> true
```

</details>

---

## 🔒 Constraints & Expected Complexities

> - **`1 ≤ V ≤ 10^5`**
> - **`0 ≤ edges.size() ≤ 10^5`**
> - **`0 ≤ edges[i][j] < V`**
> - **`edges[i].size() = 2`**

| Metric | Target |
| :--- | :--- |
| **Time Complexity** | `O(V + E)` |
| **Auxiliary Space** | `O(V)` |

---

## 💡 Solution Approaches

A valid undirected **tree** on `V` vertices satisfies three properties: it is **simple** (no self-loops or parallel edges), **acyclic** (no cycles), and **connected** (all `V` vertices belong to a single component).

Below are three solutions progressing from a direct definition check to two optimal `O(V + E)` / `O(V)` implementations.

---

### Approach 1: Direct Definition Check (Edge Set + Recursive DFS)

Directly verify every condition from the textbook definition of a tree: reject self-loops (`u == v`) and duplicate edges using a normalized `set<pair<int, int>>`, run DFS with a `parent` parameter to detect any cycle in vertex `0`'s component, and finally confirm all `V` vertices were visited.

```cpp
// Intuition: A graph is a tree if and only if it has no self-loops, no parallel edges, no cycles, and all vertices are reachable from a single starting node.
// Approach: Scan edges while normalizing each pair {min(u, v), max(u, v)} in a set to reject self-loops and duplicate edges, build an adjacency list, run DFS from vertex 0 tracking parent to detect cycles, and verify all V vertices are visited.
// Time Complexity: O(V + E log E) — Inserting/checking E edges in std::set takes O(E log E), followed by O(V + E) DFS traversal and connectivity check.
// Space Complexity: O(V + E) — The edge set holds E edges, adjacency list holds 2E entries, and visited array plus recursion stack take O(V).

class Solution {
  public:
    bool hasCycle(int node, int parent, vector<vector<int>> &adj, vector<bool> &visited) {
        visited[node] = true; // Mark current vertex visited

        for (int nbr : adj[node]) {
            if (!visited[nbr]) {
                if (hasCycle(nbr, node, adj, visited)) // Check unvisited neighbor recursively
                    return true;
            } else if (nbr != parent) { // Visited non-parent neighbor indicates a cycle
                return true;
            }
        }
        return false;
    }

    bool isTree(int V, vector<vector<int>> &edges) {
        // code here - Validate all tree conditions directly (simple, acyclic, connected)
        set<pair<int, int>> seenEdges; // Tracks normalized undirected edges to catch duplicates
        vector<vector<int>> adj(V); // Adjacency list

        for (const auto &e : edges) {
            int u = e[0], v = e[1];
            if (u == v) // Self-loop violates tree property
                return false;

            pair<int, int> key = {min(u, v), max(u, v)}; // Normalize undirected edge
            if (seenEdges.count(key)) // Parallel edge forms a 2-cycle
                return false;

            seenEdges.insert(key);
            adj[u].push_back(v);
            adj[v].push_back(u);
        }

        vector<bool> visited(V, false);
        if (hasCycle(0, -1, adj, visited)) // Detect cycle reachable from vertex 0
            return false;

        for (int i = 0; i < V; i++) { // Ensure every vertex belongs to the same component
            if (!visited[i])
                return false;
        }

        return true;
    }
};

/*
 *
 * Dry Run
 * Input: V = 4, edges = [[0, 1], [0, 2], [1, 2], [2, 3]]
 * Build edges: {0, 1}, {0, 2}, {1, 2}, {2, 3} inserted (no self-loops or duplicates)
 * adj: 0 -> [1, 2], 1 -> [0, 2], 2 -> [0, 1, 3], 3 -> [2]
 * hasCycle(0, -1): visits 0 -> 1 -> 2
 *   at node 2 (parent 1), neighbor 0 is already visited and 0 != 1 -> cycle detected
 * hasCycle returns true, so isTree returns false
 *
 * Input: V = 4, edges = [[0, 1], [1, 2], [2, 3]]
 * Build edges: {0, 1}, {1, 2}, {2, 3} inserted (no self-loops or duplicates)
 * hasCycle(0, -1): visits 0 -> 1 -> 2 -> 3 with no visited non-parent neighbor -> returns false
 * Connectivity loop: visited = [true, true, true, true]
 * Returns true
 *
 */
```

> **Stack Safety Note:** On a skewed path graph with `V = 10^5` vertices, recursive DFS can approach system call-stack limits. Approach 2 solves this cleanly using an **iterative** stack.

---

### Approach 2: Optimized Iterative DFS (Edge Count Theorem)

By graph theory, connecting `V` vertices requires **at least `V - 1` simple edges**. If `edges.size() == V - 1` **and** all `V` vertices are reachable from vertex `0`, zero spare edges remain to form a self-loop, parallel edge, or cycle. Even better: because the adjacency list is only built **after** verifying `E == V - 1`, its memory usage collapses strictly to **`O(V)`**!

```cpp
// Intuition: Connecting V vertices requires at least V - 1 distinct non-loop edges, so if a graph has exactly V - 1 edges total and is connected, it cannot contain any self-loops, parallel edges, or cycles.
// Approach: Return false immediately if edges.size() != V - 1; otherwise build an adjacency list (rejecting self-loops early), run iterative DFS from vertex 0 counting unique visited nodes, and return true iff visitedCount == V.
// Time Complexity: O(V + E) — Early check takes O(1); when E == V - 1, building the adjacency list and running iterative DFS take O(V + E) = O(V).
// Space Complexity: O(V) — Adjacency list is only allocated when E == V - 1 (2 * (V - 1) entries), plus visited array and explicit stack of size O(V).

class Solution {
  public:
    bool isTree(int V, vector<vector<int>> &edges) {
        // code here - Check exact edge count then verify full connectivity via iterative DFS
        if ((int)edges.size() != V - 1) // A tree with V vertices must have exactly V - 1 edges
            return false;

        vector<vector<int>> adj(V); // Only allocated when E == V - 1, so strictly O(V) space
        for (const auto &e : edges) {
            int u = e[0], v = e[1];
            if (u == v) // Early exit on self-loop
                return false;
            adj[u].push_back(v);
            adj[v].push_back(u);
        }

        vector<bool> visited(V, false); // Tracks visited vertices
        stack<int> st; // Iterative stack avoids recursion overflow when V = 10^5
        st.push(0);
        visited[0] = true;
        int visitedCount = 0;

        while (!st.empty()) {
            int node = st.top();
            st.pop();
            visitedCount++; // Count each unique vertex reachable from node 0

            for (int nbr : adj[node]) {
                if (!visited[nbr]) {
                    visited[nbr] = true; // Mark before pushing so parallel edges push at most once
                    st.push(nbr);
                }
            }
        }

        return visitedCount == V; // E == V - 1 + full connectivity guarantees a valid tree
    }
};

/*
 *
 * Dry Run
 * Input: V = 4, edges = [[0, 1], [0, 2], [1, 2], [2, 3]]
 * Check edges.size() = 4 != V - 1 = 3 -> immediately returns false
 *
 * Input: V = 4, edges = [[0, 1], [1, 2], [2, 3]]
 * Check edges.size() = 3 == V - 1 = 3 -> proceed
 * adj: 0 -> [1], 1 -> [0, 2], 2 -> [1, 3], 3 -> [2]
 * Init: st = [0], visited = [T, F, F, F], visitedCount = 0
 * Pop 0: visitedCount = 1, push neighbor 1 -> st = [1], visited = [T, T, F, F]
 * Pop 1: visitedCount = 2, push neighbor 2 -> st = [2], visited = [T, T, T, F]
 * Pop 2: visitedCount = 3, push neighbor 3 -> st = [3], visited = [T, T, T, T]
 * Pop 3: visitedCount = 4, no unvisited neighbors -> st = []
 * visitedCount == V (4 == 4) -> returns true
 *
 */
```

---

### Approach 3: Optimized Disjoint Set Union (Union-Find)

We can avoid constructing an adjacency list altogether! First verify `edges.size() == V - 1`. Start with `V` isolated components and process each edge `[u, v]`: if `u` and `v` already share the same root (`pu == pv`), we immediately caught a cycle, self-loop, or parallel edge and return `false`. Otherwise, merge them (reducing component count by `1`). After processing all `V - 1` edges with zero conflicts, only `1` connected component remains — guaranteeing a tree.

```cpp
// Intuition: Starting with V isolated components, each non-redundant edge merges two distinct components and reduces the component count by 1; therefore V - 1 edges form a tree iff no edge connects vertices already in the same component.
// Approach: Return false if edges.size() != V - 1. Initialize DSU parent and rank arrays of size V. For each edge [u, v], find roots pu and pv with path compression; if pu == pv (cycle, self-loop, or parallel edge), return false, else union by rank. Return true if all edges succeed.
// Time Complexity: O(V + E * α(V)) — Effectively O(V + E) (and O(V * α(V)) since E == V - 1), where α(V) is the inverse Ackermann function (<= 4 for V <= 10^5).
// Space Complexity: O(V) — Stores only parent and rank arrays of size V with no adjacency list; union-by-rank keeps path-compression recursion depth <= log2(V) <= 17.

class Solution {
  public:
    int findParent(int node, vector<int> &parent) {
        if (parent[node] == node) // Root of the component
            return node;
        return parent[node] = findParent(parent[node], parent); // Path compression
    }

    bool isTree(int V, vector<vector<int>> &edges) {
        // code here - Verify E == V - 1 and check acyclicity via Disjoint Set Union
        if ((int)edges.size() != V - 1) // Tree must have exactly V - 1 edges
            return false;

        vector<int> parent(V); // Parent pointer for each vertex (strictly O(V) space)
        vector<int> rank(V, 0); // Approximate tree height for union by rank
        for (int i = 0; i < V; i++)
            parent[i] = i;

        for (const auto &e : edges) {
            int pu = findParent(e[0], parent); // Root of first endpoint
            int pv = findParent(e[1], parent); // Root of second endpoint

            if (pu == pv) // Catches cycles, self-loops (u == v), and parallel edges
                return false;

            if (rank[pu] < rank[pv]) // Attach shallower tree under deeper tree
                parent[pu] = pv;
            else if (rank[pv] < rank[pu])
                parent[pv] = pu;
            else {
                parent[pv] = pu;
                rank[pu]++;
            }
        }

        return true; // V - 1 conflict-free edges reduce V components to 1 connected tree
    }
};

/*
 *
 * Dry Run
 * Input: V = 4, edges = [[0, 1], [1, 2], [2, 3]]
 * Check edges.size() = 3 == V - 1 = 3 -> proceed
 * Init: parent = [0, 1, 2, 3], rank = [0, 0, 0, 0]
 * Edge [0, 1]: pu = 0, pv = 1 (diff) -> parent[1] = 0, rank[0] = 1
 * Edge [1, 2]: pu = find(1) = 0, pv = 2 (diff) -> parent[2] = 0
 * Edge [2, 3]: pu = find(2) = 0, pv = 3 (diff) -> parent[3] = 0
 * Loop finishes with no conflict -> returns true
 *
 * Edge case: V = 3, edges = [[0, 1], [0, 1]]
 * Check edges.size() = 2 == V - 1 = 2 -> proceed
 * Edge [0, 1]: pu = 0, pv = 1 (diff) -> parent[1] = 0, rank[0] = 1
 * Edge [0, 1]: pu = 0, pv = find(1) = 0 (same) -> immediately returns false
 *
 */
```

---

### Complexity Comparison

| Approach | Time Complexity | Auxiliary Space | Builds Adj List? | Handles Self-Loops & Parallel Edges? |
| :--- | :---: | :---: | :---: | :---: |
| **1. Edge Set + Recursive DFS** | `O(V + E log E)` | `O(V + E)` | Yes | Yes (explicit `u == v` & `std::set`) |
| **2. Iterative DFS + `E == V - 1`** | **`O(V + E)`** (`O(V)`) | **`O(V)`** | Yes (only if `E == V - 1`) | Yes (implicit + early `u == v`) |
| **3. Disjoint Set Union (DSU)** | **`O(V + E * α(V))`** | **`O(V)`** (lowest constant) | **No** | Yes (`pu == pv`) |

---

## 🔑 Key Insights

1. **The Golden Tree Equivalence:** For any undirected graph (even with self-loops and parallel edges) on `V` vertices and `E` edges, the following three statements are mathematically equivalent:
   - The graph is a **tree** (simple, acyclic, and connected).
   - `E == V - 1` **and** the graph is **connected** (used in Approach 2).
   - `E == V - 1` **and** the graph has **no self-loops, parallel edges, or cycles** (used in Approach 3).
2. **Why `E == V - 1` Makes Adjacency List Space `O(V)`:** Normally an adjacency list requires `O(V + E)` space. Returning `false` whenever `edges.size() != V - 1` guarantees `E = V - 1` before any container is allocated, satisfying the strict `O(V)` auxiliary space target.
3. **Why Naive `nbr != parent` Fails on Multigraphs:** If `edges = [[0, 1], [0, 1]]`, visiting `0 -> 1` and seeing the second `0` gets skipped by `nbr != parent` unless you either deduplicate edges (Approach 1) or rely on the `E == V - 1` theorem (Approaches 2 & 3).
4. **Iterative DFS Over Recursion:** With `V` up to `10^5`, a linear chain graph creates recursion depth `10^5`. Using an explicit `stack<int>` prevents call-stack overflow while keeping the logic concise.

---

## 🚀 Further Exploration

- **Detect Cycle in an Undirected Graph** — Generalize cycle detection to graphs that may be disconnected and have arbitrary edge counts.
- **Number of Provinces / Connected Components** — Apply DFS, BFS, or DSU to count total connected components in an undirected graph.
- **Minimum Spanning Tree (Kruskal's Algorithm)** — Directly builds on the Disjoint Set Union (`find` + `union by rank`) pattern from Approach 3.
- **Directed Graph Variant (Check if Graph Is a Valid Rooted Tree):** How do the conditions change when edges are directed? (Hint: unique root with in-degree `0`, every other vertex has in-degree `1`, and all `V` vertices are reachable from the root.)

---

## 📚 References

- [GeeksforGeeks — Graph is Tree or Not](https://www.geeksforgeeks.org/problems/is-it-a-tree/1)
- [Tree (Graph Theory) — Fundamental Properties](https://en.wikipedia.org/wiki/Tree_(graph_theory))

---

## 👨‍💻 Author

- [imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

![DFS](https://img.shields.io/badge/DFS-blue?style=flat-square)
![Graph](https://img.shields.io/badge/Graph-green?style=flat-square)
![Tree](https://img.shields.io/badge/Tree-orange?style=flat-square)
![Union-Find](https://img.shields.io/badge/Union--Find%20%2F%20DSU-purple?style=flat-square)
![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-298D46?style=flat-square)

- `DFS`
- `Graph`
- `Tree`
- `Disjoint Set Union`
- `Union-Find`
- `GeeksforGeeks`