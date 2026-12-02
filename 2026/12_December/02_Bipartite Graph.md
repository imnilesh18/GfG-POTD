# 🟧 Bipartite Graph

<div align="center">

[![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-298D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white)](https://www.geeksforgeeks.org/problems/bipartite-graph/1)
[![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)](https://www.geeksforgeeks.org/problems/bipartite-graph/1)
[![Accuracy](https://img.shields.io/badge/Accuracy-31.25%25-blue?style=for-the-badge)](https://www.geeksforgeeks.org/problems/bipartite-graph/1)
[![Points](https://img.shields.io/badge/Points-4-purple?style=for-the-badge)](https://www.geeksforgeeks.org/problems/bipartite-graph/1)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](https://opensource.org/licenses/MIT)

</div>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 📝 Problem Statement

Given an undirected graph represented by an adjacency list `adj[][]`, check whether the graph is **bipartite** or not.

A **bipartite graph** is a graph whose vertices can be colored using **two colors** such that no two adjacent vertices have the same color. Equivalently, the vertices can be divided into **two disjoint sets** $U$ and $V$ such that:
- Every edge connects a vertex from one set to a vertex in the other set.
- No edge connects two vertices within the same set.

---

## 🧪 Examples

### Example 1
```text
Input: adj[][] = [[1], [0, 2], [1]]
Output: true
Explanation: The vertices can be colored using two colors such that every pair of adjacent vertices has different colors.
```

### Example 2
```text
Input: adj[][] = [[3, 2], [2], [0, 1, 3], [0, 2]]
Output: false
Explanation: The vertices form a triangle (0 - 2 - 3 - 0), so it is not possible to color them using two colors without two adjacent vertices having the same color.
```

<details>
<summary><b>📖 Example Breakdown</b></summary>

#### Walkthrough for Example 1: `adj[][] = [[1], [0, 2], [1]]`
1. **Graph Structure:** `0 — 1 — 2` (a simple path of 3 vertices).
2. **Start at Vertex `0`:** Assign **Color `0`** (`Set A`).
3. **Visit Neighbor `1`:** Since `0` has Color `0`, assign **Color `1`** (`Set B`) to vertex `1`.
4. **Visit Neighbor `2`:** Since `1` has Color `1`, assign **Color `0`** (`Set A`) to vertex `2`.
5. **Result:** All edges (`0-1` and `1-2`) connect vertices of opposite colors (`Set A = {0, 2}`, `Set B = {1}`). Hence, the output is **`true`**.

#### Walkthrough for Example 2: `adj[][] = [[3, 2], [2], [0, 1, 3], [0, 2]]`
1. **Start at Vertex `0`:** Assign **Color `0`**.
2. **Visit Neighbors of `0` (`3` and `2`):** Both `3` and `2` are uncolored, so both receive **Color `1`**.
3. **Check Edges from `3`:** Vertex `3` is directly connected to vertex `2`.
4. **Conflict Detected:** Both vertex `3` and vertex `2` have **Color `1`**, violating the bipartite condition. Hence, the output is **`false`**.

</details>

---

## 🔒 Constraints

> - $2 \le \text{adj.size()} \le 5 \times 10^4$
> - $0 \le \text{adj}[i][j] < \text{adj.size()}$
> - **Expected Time Complexity:** $\mathcal{O}(V + E)$
> - **Expected Auxiliary Space:** $\mathcal{O}(V)$

---

## 💡 Solution Approaches

### Approach 1: Breadth-First Search (BFS) — Graph Coloring

**Intuition:**  
Try coloring the graph level-by-level using two colors (`0` and `1`). Whenever we move from a vertex to its neighbors, the neighbors must receive the opposite color. If an already colored neighbor has the exact same color as the current vertex, an odd-length cycle exists and the graph cannot be bipartite.

```cpp
// Intuition: A graph is bipartite if we can color its nodes using 2 colors (0 and 1) such that no two adjacent nodes share the same color.
// Approach: Initialize a color array with -1. Iterate over all vertices to handle disconnected components, running BFS from each uncolored node to assign alternating colors to neighbors; return false if a same-color conflict occurs.
// Time Complexity: O(V + E), where V is the number of vertices and E is the number of edges, since every vertex and edge is visited once.
// Space Complexity: O(V), for the color array and the BFS queue storing at most V vertices.
class Solution {
  public:
    bool isBipartite(vector<vector<int>> &adj) {
        int n = adj.size();
        vector<int> color(n, -1); // -1 indicates uncolored vertex

        for (int start = 0; start < n; start++) {
            if (color[start] != -1) continue; // Skip already visited component

            queue<int> q;
            q.push(start);
            color[start] = 0; // Assign initial color 0

            while (!q.empty()) {
                int node = q.front();
                q.pop();

                for (int neighbor : adj[node]) {
                    if (color[neighbor] == -1) {
                        color[neighbor] = 1 - color[node]; // Assign opposite color
                        q.push(neighbor);
                    } else if (color[neighbor] == color[node]) {
                        return false; // Adjacent nodes have the same color
                    }
                }
            }
        }

        return true;
    }
};

/*
 *
 * Dry Run
 *
 * Input: adj = [[3, 2], [2], [0, 1, 3], [0, 2]]
 * n = 4, color = [-1, -1, -1, -1]
 *
 * start = 0: color[0] is -1 -> set color[0] = 0, push 0 to queue
 * Pop 0 (color 0):
 *   neighbor 3: uncolored -> color[3] = 1, push 3
 *   neighbor 2: uncolored -> color[2] = 1, push 2
 * Pop 3 (color 1):
 *   neighbor 0: color[0] is 0 != 1 (ok)
 *   neighbor 2: color[2] is 1 == color[3] (conflict!) -> return false
 *
 * Output: false
 */
```

---

### Approach 2: Depth-First Search (DFS) — Graph Coloring

**Intuition:**  
Instead of traversing level-by-level, we can recursively propagate alternating colors (`0` and `1`) deep along every path. Back-edges to visited vertices are verified to ensure their assigned color differs from the current vertex.

```cpp
// Intuition: Recursively alternate colors (0 and 1) along every path in the graph; any odd-length cycle will force two adjacent vertices to receive the same color.
// Approach: Maintain a color vector initialized to -1. For each uncolored vertex, start a DFS that assigns the opposite color to unvisited neighbors and checks for color conflicts on visited neighbors.
// Time Complexity: O(V + E), as each vertex is colored once and every adjacency list edge is traversed once.
// Space Complexity: O(V), for the color array and recursion call stack in the worst case of a linear graph.
class Solution {
  private:
    bool dfs(int node, int currColor, vector<int> &color, vector<vector<int>> &adj) {
        color[node] = currColor; // Color current vertex

        for (int neighbor : adj[node]) {
            if (color[neighbor] == -1) {
                // Recursively color neighbor with opposite color
                if (!dfs(neighbor, 1 - currColor, color, adj)) {
                    return false;
                }
            } else if (color[neighbor] == currColor) {
                return false; // Conflict found on adjacent vertex
            }
        }

        return true;
    }

  public:
    bool isBipartite(vector<vector<int>> &adj) {
        int n = adj.size();
        vector<int> color(n, -1); // Track vertex colors (-1 = unvisited)

        for (int i = 0; i < n; i++) {
            if (color[i] == -1) { // Check every connected component
                if (!dfs(i, 0, color, adj)) {
                    return false;
                }
            }
        }

        return true;
    }
};

/*
 *
 * Dry Run
 *
 * Input: adj = [[1], [0, 2], [1]]
 * n = 3, color = [-1, -1, -1]
 *
 * i = 0: call dfs(0, 0) -> color[0] = 0
 *   neighbor 1: uncolored -> call dfs(1, 1) -> color[1] = 1
 *     neighbor 0: color[0] is 0 != 1 (ok)
 *     neighbor 2: uncolored -> call dfs(2, 0) -> color[2] = 0
 *       neighbor 1: color[1] is 1 != 0 (ok)
 *     dfs(2, 0) returns true
 *   dfs(1, 1) returns true
 * dfs(0, 0) returns true
 *
 * Output: true
 */
```

---

## 🔑 Key Insights

- **Odd-Length Cycle Theorem:** A graph is bipartite **if and only if** it contains **no cycles of odd length**. Trees, acyclic graphs, and graphs with only even-length cycles are always bipartite.
- **Handling Disconnected Graphs:** A graph can consist of multiple disconnected components. Looping through all vertices `0` to `V - 1` ensures every component is verified independently.
- **Clean Color Toggling:** Representing colors as `0` and `1` allows toggling between colors in $\mathcal{O}(1)$ using `1 - color[node]` (or `color[node] ^ 1`).
- **Self-Loops:** If a vertex has a self-loop (`u -> u`), `color[neighbor] == color[node]` triggers immediately and returns `false`, which is mathematically accurate since a self-loop is a cycle of length 1 (odd).

---

## 🚀 Further Exploration

- [M-Coloring Problem (GeeksforGeeks)](https://www.geeksforgeeks.org/problems/m-coloring-problem-1587115620/1) — Generalize 2-coloring to $M$ colors using backtracking.
- [Undirected Graph Cycle (GeeksforGeeks)](https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1) — Practice fundamental BFS/DFS cycle detection techniques.
- **Follow-up Question:** How would you modify the algorithm to also return the two disjoint vertex sets $U$ and $V$ when the graph is bipartite? *(Hint: Collect all nodes with `color[i] == 0` into set $U$ and `color[i] == 1` into set $V$.)*

---

## 📚 References

- **Original Problem:** [Bipartite Graph — GeeksforGeeks](https://www.geeksforgeeks.org/problems/bipartite-graph/1)
- **Graph Theory Concept:** [Bipartite Graph — GeeksforGeeks Article](https://www.geeksforgeeks.org/bipartite-graph/)

---

## 👨‍💻 Author

- **GitHub:** [imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

![BFS](https://img.shields.io/badge/BFS-007ACC?style=flat-square&logoColor=white)
![DFS](https://img.shields.io/badge/DFS-2EA44F?style=flat-square&logoColor=white)
![Graph](https://img.shields.io/badge/Graph-FF6F00?style=flat-square&logoColor=white)
![Graph Coloring](https://img.shields.io/badge/Graph_Coloring-8A2BE2?style=flat-square&logoColor=white)
![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-298D46?style=flat-square&logo=geeksforgeeks&logoColor=white)