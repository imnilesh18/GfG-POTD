# 🎨 M-Coloring Problem

<p align="center">
  <a href="https://www.geeksforgeeks.org/problems/m-coloring-problem-1587115620/1">
    <img src="https://img.shields.io/badge/GeeksforGeeks-M--Coloring%20Problem-2F8D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white" alt="GeeksforGeeks" />
  </a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-FFB800?style=for-the-badge" alt="Difficulty: Medium" />
  <img src="https://img.shields.io/badge/Accuracy-34.42%25-blue?style=for-the-badge" alt="Accuracy: 34.42%" />
  <img src="https://img.shields.io/badge/Points-4-orange?style=for-the-badge" alt="Points: 4" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License: MIT" />
</p>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 📋 Problem Statement

Given an undirected graph consisting of `V` vertices numbered from `0` to `V - 1`, represented by an adjacency list `adj[][]`, and an integer `m`, check whether the graph can be colored using **at most `m` different colors** such that **no two adjacent vertices have the same color**.

> **Note:** The graph may be connected or disconnected.

---

## 🧪 Examples

### Example 1

```text
Input: adj[][] = [[1, 3, 2], [0, 3], [3, 0], [1, 2, 0]], m = 3
Output: true
Explanation: It is possible to color the given graph using 3 colors. For example, one of the possible valid colorings is:
Vertex 0: Color 1
Vertex 1: Color 2
Vertex 2: Color 2
Vertex 3: Color 3
```

### Example 2

```text
Input: adj[][] = [[1, 2], [0, 2], [0, 1]], m = 2
Output: false
Explanation: It is not possible to color the given graph using only 2 colors because vertices 0, 1, and 2 form a triangle (complete graph K3), requiring at least 3 distinct colors.
```

<details>
<summary><b>📖 Example Breakdown (Example 1 Walkthrough)</b></summary>

<br>

- **Graph Structure (`V = 4`, `m = 3`):**
  - Vertex `0` is connected to `1, 2, 3`
  - Vertex `1` is connected to `0, 3`
  - Vertex `2` is connected to `0, 3`
  - Vertex `3` is connected to `0, 1, 2`
- **Step-by-Step Color Assignment:**
  1. **Vertex `0`:** No neighbors are colored yet $\rightarrow$ assign **Color `1`**.
  2. **Vertex `1`:** Adjacent to Vertex `0` (**Color `1`**) $\rightarrow$ cannot use Color `1`, so assign **Color `2`**.
  3. **Vertex `2`:** Adjacent to Vertex `0` (**Color `1`**) and Vertex `3` (uncolored). Since Vertex `1` and Vertex `2` do not share an edge, Vertex `2` can also safely receive **Color `2`**.
  4. **Vertex `3`:** Adjacent to Vertex `0` (**Color `1`**), Vertex `1` (**Color `2`**), and Vertex `2` (**Color `2`**) $\rightarrow$ Colors `1` and `2` are blocked, so assign **Color `3`**.
- **Result:** All `4` vertices (`0` through `3`) are colored using colors `{1, 2, 3}` with zero adjacent conflicts $\rightarrow$ returns **`true`**.

</details>

---

## 🔒 Constraints

> - `1 ≤ adj.size() ≤ 10`
> - `0 ≤ adj[i][j] < adj.size()`
> - `1 ≤ m ≤ adj.size()`
> - **Expected Time Complexity:** $\mathcal{O}(V \cdot m^V)$
> - **Expected Auxiliary Space:** $\mathcal{O}(V)$
> - **Company Tags:** `Amazon`

---

## 💡 Solution Approaches

### 1. Brute Force Approach (Generate All Colorings & Validate)

**Summary & Intuition:**
Since each of the $V$ vertices can take any color from $1$ to $m$, there are $m^V$ total color assignments. In the brute-force approach, we recursively generate every complete color assignment for vertices `0` to `V - 1` first, and only once all vertices are colored do we scan the adjacency list to verify that no edge connects two vertices of the same color.

```cpp
// Intuition: Generate every possible combination of assigning m colors to V vertices and check if any combination avoids same-color adjacent vertices.
// Approach: Recursively assign colors 1 to m to each vertex from 0 to V - 1, and at the base case validate all edges in the adjacency list.
// Time Complexity: O(m^V * (V + E)), where m^V colorings are generated and each takes O(V + E) time to validate across all edges.
// Space Complexity: O(V) for the color tracking array and recursion call stack of depth V.
class Solution {
  public:
    // Verify that no two adjacent vertices share the same color
    bool isValidColoring(vector<vector<int>> &adj, vector<int> &color) {
        int V = adj.size();
        for (int u = 0; u < V; u++) {
            for (int v : adj[u]) {
                if (color[u] == color[v]) {
                    return false; // Adjacent vertices have identical colors
                }
            }
        }
        return true;
    }

    // Recursively try all m^V color assignments
    bool generateAll(int node, int V, int m, vector<vector<int>> &adj, vector<int> &color) {
        if (node == V) {
            return isValidColoring(adj, color); // Validate complete assignment
        }

        for (int c = 1; c <= m; c++) {
            color[node] = c; // Assign color c to current vertex
            if (generateAll(node + 1, V, m, adj, color)) {
                return true;
            }
            color[node] = 0; // Reset color during backtracking
        }
        return false;
    }

    bool graphColoring(vector<vector<int>> &adj, int m) {
        int V = adj.size();
        vector<int> color(V, 0);
        return generateAll(0, V, m, adj, color);
    }
};

/*
*
* Dry Run
*
* Input: adj = [[1, 2], [0, 2], [0, 1]], m = 2
* V = 3, color = [0, 0, 0]
* Generates [1, 1, 1] -> isValidColoring checks edge (0, 1) where color[0] == color[1] == 1 -> returns false
* Generates [1, 1, 2] -> fails on edge (0, 1)
* Generates [1, 2, 1] -> fails on edge (0, 2) where color[0] == color[2] == 1
* Generates [1, 2, 2] -> fails on edge (1, 2) where color[1] == color[2] == 2
* All 2^3 = 8 combinations fail validation and function returns false
*
*/
```

---

### 2. Optimized Approach (Backtracking with Early Pruning)

**Summary & Intuition:**
Instead of waiting until all $V$ vertices are colored to detect conflicts, we validate a color choice **immediately before assigning it** to the current vertex (`isSafe`). If any already-colored neighbor has color `c`, we prune that entire recursion branch right away and try the next color.

**Step-by-Step Breakdown:**
1. Initialize a `color` array of size $V$ with `0` (representing uncolored vertices).
2. Start backtracking from `node = 0`.
3. **Base Case:** If `node == V`, every vertex from `0` to `V - 1` has been validly colored $\rightarrow$ return `true`.
4. **Recursive Choice:** Iterate over colors `c` from `1` to `m`:
   - Check `isSafe(node, c, adj, color)` by scanning all neighbors of `node`. If no neighbor has color `c`, set `color[node] = c`.
   - Recurse for `node + 1`. If the recursive call returns `true`, propagate `true` upward.
   - Otherwise, **backtrack** by resetting `color[node] = 0` and try the next color.
5. If no color from `1` to `m` leads to a valid coloring for `node`, return `false`.

```cpp
// Intuition: Color vertices one by one from 0 to V - 1, pruning invalid color choices immediately whenever an adjacent vertex already uses that color.
// Approach: Use backtracking with an isSafe helper to check neighbors before assigning a color c (1 to m), undoing the assignment if subsequent vertices cannot be colored.
// Time Complexity: O(V * m^V) in the worst case, as each of the V vertices explores up to m colors and checks up to O(V) neighbors per step.
// Space Complexity: O(V) auxiliary space for the color array of size V and the recursion stack of depth V.
class Solution {
  public:
    // Check if assigning color c to node conflicts with any neighbor
    bool isSafe(int node, int c, vector<vector<int>> &adj, vector<int> &color) {
        for (int neighbor : adj[node]) {
            if (color[neighbor] == c) {
                return false; // Conflict found with an adjacent vertex
            }
        }
        return true;
    }

    // Backtracking helper to color vertices sequentially from 0 to V - 1
    bool solve(int node, int V, int m, vector<vector<int>> &adj, vector<int> &color) {
        if (node == V) {
            return true; // All vertices successfully colored
        }

        for (int c = 1; c <= m; c++) {
            if (isSafe(node, c, adj, color)) {
                color[node] = c; // Tentatively assign color c
                if (solve(node + 1, V, m, adj, color)) {
                    return true; // Valid complete coloring found
                }
                color[node] = 0; // Backtrack if color c fails downstream
            }
        }
        return false; // No valid color possible for current vertex
    }

    bool graphColoring(vector<vector<int>> &adj, int m) {
        // code here
        int V = adj.size();
        vector<int> color(V, 0); // 0 indicates vertex is uncolored
        return solve(0, V, m, adj, color);
    }
};

/*
*
* Dry Run
*
* Input: adj = [[1, 3, 2], [0, 3], [3, 0], [1, 2, 0]], m = 3
* V = 4, color = [0, 0, 0, 0]
* solve(0) tests c = 1 -> isSafe(0, 1) is true -> color = [1, 0, 0, 0]
* solve(1) tests c = 1 -> neighbor 0 has 1 (false) -> tests c = 2 -> isSafe(1, 2) is true -> color = [1, 2, 0, 0]
* solve(2) tests c = 1 -> neighbor 0 has 1 (false) -> tests c = 2 -> isSafe(2, 2) is true -> color = [1, 2, 2, 0]
* solve(3) tests c = 1 (neighbor 0 has 1), c = 2 (neighbor 1 has 2), c = 3 -> isSafe(3, 3) is true -> color = [1, 2, 2, 3]
* solve(4) reaches base case node == V (4 == 4) and returns true
* Output: true
*
*/
```

---

## 🔑 Key Insights

- **Early Pruning Makes Backtracking Practical:** While graph $m$-coloring is a classic **NP-Complete** decision problem for $m \ge 3$, checking `isSafe` before recursing eliminates invalid subtrees immediately rather than exploring all $m^V$ leaf states.
- **Seamless Handling of Disconnected Graphs:** Because `solve` advances strictly by vertex index (`node` $\rightarrow$ `node + 1` from `0` to `V - 1`) rather than performing a graph traversal from vertex `0`, isolated vertices and multiple disconnected components are automatically processed without needing an outer loop over components.
- **Constraint Cue (`V ≤ 10`):** A small upper bound on the number of vertices (`adj.size() ≤ 10`) is a classic signal that an exponential backtracking search ($\mathcal{O}(V \cdot m^V)$) is the intended optimal approach.

---

## 🚀 Further Exploration

- [Is Graph Bipartite? (2-Coloring)](https://www.geeksforgeeks.org/problems/bipartite-graph/1) — Special case of $m$-coloring where $m = 2$, solvable in linear $\mathcal{O}(V + E)$ time via BFS/DFS.
- [Solve the Sudoku](https://www.geeksforgeeks.org/problems/solve-the-sudoku-1587115621/1) — A 9-coloring problem on a $9 \times 9$ grid graph where rows, columns, and $3 \times 3$ subgrids form cliques.
- [N-Queen Problem](https://www.geeksforgeeks.org/problems/n-queen-problem0315/1) — Classic constraint-satisfaction backtracking with row, column, and diagonal pruning.
- [Hamiltonian Path](https://www.geeksforgeeks.org/problems/hamiltonian-path2522/1) — Backtracking over vertex permutations in an undirected graph.

---

## 📚 References

- **Original Problem:** [GeeksforGeeks — M-Coloring Problem](https://www.geeksforgeeks.org/problems/m-coloring-problem-1587115620/1)
- **Concept:** Graph Coloring, Chromatic Number, and Constraint Satisfaction via Backtracking

---

## 👨‍💻 Author

- [imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

`#Backtracking` `#Graph` `#Graph-Coloring` `#DFS` `#Recursion` `#Amazon` `#GeeksforGeeks` `#CPP`