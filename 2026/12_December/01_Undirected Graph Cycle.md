# 🔄 Undirected Graph Cycle

<p align="left">
  <a href="https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1">
    <img src="https://img.shields.io/badge/GeeksforGeeks-298D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white" alt="GeeksforGeeks" />
  </a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-FFB800?style=for-the-badge" alt="Difficulty: Medium" />
  <img src="https://img.shields.io/badge/Accuracy-30.13%25-blue?style=for-the-badge" alt="Accuracy: 30.13%" />
  <img src="https://img.shields.io/badge/Points-4-success?style=for-the-badge" alt="Points: 4" />
  <img src="https://img.shields.io/badge/License-MIT-lightgrey?style=for-the-badge" alt="License: MIT" />
</p>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 📋 Problem Statement

Given an undirected graph with `V` vertices numbered from `0` to `V - 1`, represented by an adjacency list `adj[][]`, where `adj[u]` contains all vertices adjacent to vertex `u`, find if the graph contains a **cycle**.

Return `true` if the graph contains a cycle; otherwise, return `false`.

> **Note:** The graph may consist of multiple disconnected components.

---

## 🧪 Examples

### Example 1
```text
Input: adj[][] = [[1, 2], [0, 2], [0, 1, 3], [2]]
Output: true
Explanation:
    0 --- 1
     \   /
       2 --- 3
1 -> 2 -> 0 -> 1 forms a cycle.
```

### Example 2
```text
Input: adj[][] = [[1], [0, 2], [1, 3], [2]]
Output: false
Explanation:
    0 --- 1 --- 2 --- 3
No cycle exists in the graph.
```

<details>
<summary>📖 <strong>Example Breakdown (Example 1)</strong></summary>

1. **Graph Setup:** There are `4` vertices (`0, 1, 2, 3`) with undirected edges `(0, 1)`, `(0, 2)`, `(1, 2)`, and `(2, 3)`.
2. **Start Traversal at Vertex `0`:** Mark `0` as visited (`parent = -1`).
3. **Visit Neighbor `1`:** `1` is unvisited, so mark `1` as visited with `parent = 0`.
4. **Visit Neighbor `2` from `1`:** `2` is unvisited, so mark `2` as visited with `parent = 1`.
5. **Inspect Neighbors of `2`:**
   - Vertex `0` is already visited, and `0 != parent` (`0 != 1`).
   - Reaching an already-visited vertex that is not our immediate parent confirms an alternate path back to `0`, meaning a cycle (`0 - 1 - 2 - 0`) exists.
6. **Result:** Return `true`.

</details>

---

## 🔒 Constraints

> - `2 ≤ adj.size() ≤ 5 * 10^4`
> - **Expected Time Complexity:** `O(V + E)`
> - **Expected Auxiliary Space:** `O(V)`

---

## 💡 Solution Approaches

### Approach 1: Breadth-First Search (BFS)

In an undirected graph, BFS explores vertices level by level. By storing `{node, parent}` in the queue, we ensure we do not mistake the undirected edge leading back to the immediate parent for a cycle. If we encounter any other visited neighbor, a cycle exists.

```cpp
// Intuition: In an undirected graph, traversing a component level by level visits each node via one parent; encountering an already-visited neighbor that is not the current node's parent indicates a cycle.
// Approach:
// 1. Initialize a visited array of size V with false to track explored vertices across all components.
// 2. Iterate through every vertex i from 0 to V - 1; if unvisited, start a BFS queue storing {node, parent} pairs.
// 3. Pop the front node and inspect all its neighbors: if unvisited, mark visited and push {neighbor, node}; if visited and neighbor != parent, return true.
// 4. If all components finish without finding a back-edge to a non-parent visited node, return false.
// Time Complexity: O(V + E), where V is the number of vertices and E is the number of edges, since every vertex and adjacency edge is processed once.
// Space Complexity: O(V), used by the visited array and the BFS queue in the worst case.
class Solution {
  public:
    bool isCycle(vector<vector<int>>& adj) {
        int V = adj.size(); // Total number of vertices
        vector<bool> vis(V, false); // Track visited vertices
        
        // Check every component in case the graph is disconnected
        for (int i = 0; i < V; i++) {
            if (!vis[i]) {
                queue<pair<int, int>> q; // Stores {current_node, parent_node}
                vis[i] = true;
                q.push({i, -1}); // Root of component has no parent
                
                while (!q.empty()) {
                    int node = q.front().first;
                    int parent = q.front().second;
                    q.pop();
                    
                    // Explore all adjacent vertices
                    for (int neighbor : adj[node]) {
                        if (!vis[neighbor]) {
                            vis[neighbor] = true; // Mark neighbor visited
                            q.push({neighbor, node}); // Push with current node as parent
                        } else if (neighbor != parent) {
                            return true; // Visited non-parent neighbor means cycle exists
                        }
                    }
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
* Input: adj = [[1, 2], [0, 2], [0, 1, 3], [2]], V = 4
* Initial: vis = [false, false, false, false]
*
* i = 0 (not visited):
* vis[0] = true, q = [{0, -1}]
*
* Pop {0, -1}:
* neighbor = 1 -> not visited -> vis[1] = true, q.push({1, 0})
* neighbor = 2 -> not visited -> vis[2] = true, q.push({2, 0})
* Queue state: [{1, 0}, {2, 0}]
*
* Pop {1, 0}:
* neighbor = 0 -> visited, neighbor == parent (0 == 0) -> ignore
* neighbor = 2 -> visited, neighbor != parent (2 != 0) -> cycle detected!
*
* Output: true
*
*/
```

---

### Approach 2: Depth-First Search (DFS)

Using recursion, DFS dives deep along each branch while carrying the `parent` vertex forward. Whenever an adjacent vertex is already visited and is not the `parent`, the recursion immediately reports a cycle.

```cpp
// Intuition: During a depth-first traversal of an undirected graph, reaching an already-visited vertex other than the immediate parent proves an alternate path exists, forming a cycle.
// Approach:
// 1. Maintain a visited array of size V initialized to false to handle disconnected graph components.
// 2. Define a recursive DFS helper that takes the current node, its parent, adjacency list, and visited array.
// 3. Mark the current node visited and iterate over its neighbors: recurse on unvisited neighbors, or return true if a visited neighbor is not the parent.
// 4. Run DFS from every unvisited vertex from 0 to V - 1; return true if any component contains a cycle, otherwise return false.
// Time Complexity: O(V + E), as each vertex is visited once and each edge is examined at most twice across all adjacency lists.
// Space Complexity: O(V), for the visited array and the recursion call stack in the worst-case linear graph.
class Solution {
  private:
    bool dfs(int node, int parent, vector<vector<int>>& adj, vector<bool>& vis) {
        vis[node] = true; // Mark current vertex as visited
        
        // Traverse all neighbors of current vertex
        for (int neighbor : adj[node]) {
            if (!vis[neighbor]) {
                // Recurse with current node as parent
                if (dfs(neighbor, node, adj, vis)) {
                    return true;
                }
            } else if (neighbor != parent) {
                return true; // Back-edge to a visited non-parent vertex confirms a cycle
            }
        }
        
        return false; // No cycle found along this DFS path
    }

  public:
    bool isCycle(vector<vector<int>>& adj) {
        int V = adj.size(); // Total number of vertices
        vector<bool> vis(V, false); // Track visited vertices
        
        // Check all disconnected components
        for (int i = 0; i < V; i++) {
            if (!vis[i]) {
                if (dfs(i, -1, adj, vis)) {
                    return true; // Cycle detected in component starting at i
                }
            }
        }
        
        return false; // Graph is acyclic
    }
};

/*
*
* Dry Run
*
* Input: adj = [[1, 2], [0, 2], [0, 1, 3], [2]], V = 4
* Initial: vis = [false, false, false, false]
*
* Call dfs(0, -1):
* vis[0] = true
* neighbor = 1 -> not visited -> call dfs(1, 0)
*
* Inside dfs(1, 0):
* vis[1] = true
* neighbor = 0 -> visited, neighbor == parent (0 == 0) -> ignore
* neighbor = 2 -> not visited -> call dfs(2, 1)
*
* Inside dfs(2, 1):
* vis[2] = true
* neighbor = 0 -> visited, neighbor != parent (0 != 1) -> returns true
*
* Call stack unwinds returning true
* Output: true
*
*/
```

---

### Approach 3: Disjoint Set Union (Union-Find)

Disjoint Set Union (DSU) dynamically groups connected vertices into sets. Since `adj[][]` stores each undirected edge `(u, v)` twice, we filter with `u < v` so every edge is processed once. If `u` and `v` already share the same root representative before merging, adding edge `(u, v)` completes a cycle.

```cpp
// Intuition: Processing each undirected edge once, if two endpoints already belong to the same connected component in a Disjoint Set Union structure, adding the edge creates a cycle.
// Approach:
// 1. Initialize DSU parent and rank arrays for V vertices so each vertex starts in its own disjoint set.
// 2. Implement find with path compression and unionSets by rank to merge connected components efficiently.
// 3. Iterate through all adjacency list entries (u, v) where u < v so each undirected edge is evaluated once.
// 4. If find(u) equals find(v), return true; otherwise union u and v, and return false after scanning all edges.
// Time Complexity: O(V + E * α(V)), where α(V) is the inverse Ackermann function (nearly constant O(1) per operation).
// Space Complexity: O(V), used by the parent and rank arrays of size V.
class Solution {
  private:
    int find(int x, vector<int>& parent) {
        if (parent[x] == x) return x; // Root of the set
        return parent[x] = find(parent[x], parent); // Path compression
    }
    
    void unionSets(int u, int v, vector<int>& parent, vector<int>& rank) {
        int rootU = find(u, parent);
        int rootV = find(v, parent);
        
        if (rootU != rootV) {
            // Attach smaller rank tree under higher rank tree
            if (rank[rootU] < rank[rootV]) {
                parent[rootU] = rootV;
            } else if (rank[rootU] > rank[rootV]) {
                parent[rootV] = rootU;
            } else {
                parent[rootV] = rootU;
                rank[rootU]++;
            }
        }
    }

  public:
    bool isCycle(vector<vector<int>>& adj) {
        int V = adj.size(); // Total number of vertices
        vector<int> parent(V);
        vector<int> rank(V, 0);
        
        // Initialize each vertex as its own parent
        for (int i = 0; i < V; i++) {
            parent[i] = i;
        }
        
        // Process each undirected edge once using u < v
        for (int u = 0; u < V; u++) {
            for (int v : adj[u]) {
                if (u < v) {
                    int rootU = find(u, parent);
                    int rootV = find(v, parent);
                    
                    if (rootU == rootV) {
                        return true; // Same component before adding edge implies a cycle
                    }
                    unionSets(rootU, rootV, parent, rank); // Merge components
                }
            }
        }
        
        return false; // No cycles detected
    }
};

/*
*
* Dry Run
*
* Input: adj = [[1, 2], [0, 2], [0, 1, 3], [2]], V = 4
* Initial: parent = [0, 1, 2, 3], rank = [0, 0, 0, 0]
*
* u = 0, v = 1 (0 < 1):
* find(0) = 0, find(1) = 1 -> different roots -> union(0, 1)
* parent = [0, 0, 2, 3], rank = [1, 0, 0, 0]
*
* u = 0, v = 2 (0 < 2):
* find(0) = 0, find(2) = 2 -> different roots -> union(0, 2)
* parent = [0, 0, 0, 3], rank = [1, 0, 0, 0]
*
* u = 1, v = 0 -> skipped (1 > 0)
* u = 1, v = 2 (1 < 2):
* find(1) = 0, find(2) = 0 -> rootU == rootV (0 == 0) -> cycle detected!
*
* Output: true
*
*/
```

### Complexity Comparison

| Approach | Time Complexity | Space Complexity | Best Use Case |
| :--- | :--- | :--- | :--- |
| **BFS** | `O(V + E)` | `O(V)` | Iterative traversal without recursion stack overflow risk |
| **DFS** | `O(V + E)` | `O(V)` | Clean recursive implementation for tree/graph exploration |
| **Union-Find (DSU)** | `O(V + E · α(V))` | `O(V)` | Dynamic connectivity / edge-list style processing |

---

## 🔑 Key Insights

- **Why Track `parent` in BFS/DFS?** Because the graph is undirected, every edge `u — v` appears in both `adj[u]` and `adj[v]`. When moving from `u` to `v`, `u` is already marked visited; checking `neighbor != parent` prevents falsely reporting the edge we just came from as a cycle.
- **Handling Disconnected Components:** A graph can consist of multiple isolated subgraphs where component `0` is a tree, while component `1` contains a cycle. Looping `i` from `0` to `V - 1` guarantees every component is inspected.
- **Avoiding Duplicate Edge Checks in DSU:** Filtering with `if (u < v)` ensures each undirected edge is evaluated once rather than twice, preventing false cycle detection on the reverse adjacency entry.

---

## 🚀 Further Exploration

- [Detect Cycle in a Directed Graph](https://www.geeksforgeeks.org/problems/detect-cycle-in-a-directed-graph/1) — Requires tracking the current recursion stack (`pathVis`) rather than just a `parent` pointer.
- [Bipartite Graph](https://www.geeksforgeeks.org/problems/bipartite-graph/1) — Checks whether a graph contains any odd-length cycles using 2-coloring via BFS/DFS.
- [Minimum Spanning Tree (Kruskal's Algorithm)](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1) — Directly applies Union-Find cycle detection to greedily select minimum-weight edges.

---

## 📚 References

- **Original Problem:** [GeeksforGeeks — Undirected Graph Cycle](https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1)
- **Concepts:** Breadth-First Search (BFS), Depth-First Search (DFS), Disjoint Set Union (Path Compression & Union by Rank)

---

## 👤 Author

- **GitHub:** [imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

![DFS](https://img.shields.io/badge/Topic-DFS-blue?style=flat-square)
![BFS](https://img.shields.io/badge/Topic-BFS-blue?style=flat-square)
![Graph](https://img.shields.io/badge/Topic-Graph-blue?style=flat-square)
![Union-Find](https://img.shields.io/badge/Topic-Union--Find-blue?style=flat-square)
![C++](https://img.shields.io/badge/Language-C%2B%2B-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)
![GeeksforGeeks](https://img.shields.io/badge/Platform-GeeksforGeeks-298D46?style=flat-square)

**Company Tags:** `Flipkart` · `Amazon` · `Microsoft` · `Samsung` · `MakeMyTrip` · `Oracle` · `Adobe`