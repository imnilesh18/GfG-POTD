# 🔴 Shortest Cycle

[![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-298D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white)](https://www.geeksforgeeks.org/problems/shortest-cycle/1)
[![Difficulty](https://img.shields.io/badge/Difficulty-Hard-red?style=for-the-badge)](https://www.geeksforgeeks.org/problems/shortest-cycle/1)
[![Accuracy](https://img.shields.io/badge/Accuracy-60.25%25-blue?style=for-the-badge)](https://www.geeksforgeeks.org/problems/shortest-cycle/1)
[![Points](https://img.shields.io/badge/Points-8-orange?style=for-the-badge)](https://www.geeksforgeeks.org/problems/shortest-cycle/1)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 📋 Problem Statement

Given an undirected graph with $V$ vertices numbered from $0$ to $V - 1$, represented by a 2D adjacency list `adj[][]`, where `adj[i]` contains all vertices adjacent to vertex $i$.

Find the **length of the shortest cycle** in the graph. If the graph does not contain any cycle, return **`-1`**.

> **Note:** A cycle is a path that starts and ends at the same vertex without repeating any edge or vertex (except the start/end vertex). The shortest cycle is the one with the **minimum number of edges**.

---

## 🧪 Examples

### Example 1

```text
Input:  adj[][] = [[5, 6], [5, 6, 4], [6, 3], [2, 4], [3, 1], [0, 1], [0, 1, 2]]
Output: 4
Explanation: Possible cycles are:
  0 -> 5 -> 1 -> 6 -> 0 (length = 4)
  1 -> 4 -> 3 -> 2 -> 6 -> 1 (length = 5)
The smallest one is 0 -> 5 -> 1 -> 6 -> 0, with length 4.
```

### Example 2

```text
Input:  adj[][] = [[5, 6], [2, 4, 5, 6], [1, 6, 3], [2, 4], [1, 3], [0, 1], [0, 1, 2]]
Output: 3
Explanation: Possible cycles include:
  1 -> 2 -> 6 -> 1 (length = 3)
  1 -> 2 -> 3 -> 4 -> 1 (length = 4)
  0 -> 5 -> 1 -> 6 -> 0 (length = 4)
The smallest one is 1 -> 2 -> 6 -> 1, with length 3.
```

<details>
<summary><b>📖 Example Breakdown (Example 1)</b></summary>

<br>

Consider the undirected graph in **Example 1** with $V = 7$ vertices (`0` through `6`):

<div align="center">

```text
        0
       / \
      5   6 --- 2
       \ /      |
        1       3
         \     /
          4 --+
```

</div>

1. **Cycle 1 (`0 - 5 - 1 - 6 - 0`):**
   - Traverses edges `(0, 5)`, `(5, 1)`, `(1, 6)`, and `(6, 0)`.
   - Total edges = **4**.
2. **Cycle 2 (`1 - 4 - 3 - 2 - 6 - 1`):**
   - Traverses edges `(1, 4)`, `(4, 3)`, `(3, 2)`, `(2, 6)`, and `(6, 1)`.
   - Total edges = **5**.
3. **Outer Cycle (`0 - 5 - 1 - 4 - 3 - 2 - 6 - 0`):**
   - Traverses 7 edges.
   - Total edges = **7**.

Comparing all simple cycles, the minimum cycle length is $\min(4, 5, 7) = \mathbf{4}$.

</details>

---

## 🔒 Constraints & Expected Complexities

> - $1 \le \text{adj.size()} \le 10^3$
> - $0 \le \text{adj}[i][j] < \text{adj.size()}$
> - The graph does **not** contain self-loops or parallel edges.

| Metric | Expected Complexity |
| :--- | :--- |
| **Time Complexity** | $\mathcal{O}(V \times (V + E))$ |
| **Auxiliary Space** | $\mathcal{O}(V)$ |

---

## 💡 Solution Approaches

### Approach 1: Brute Force (Edge Removal + BFS)

#### Intuition
Any simple cycle containing an undirected edge $(u, v)$ consists of that direct edge plus a simple path between $u$ and $v$ that avoids $(u, v)$. If we temporarily ignore edge $(u, v)$ and run BFS from $u$ to $v$, we obtain the shortest alternative path between them, forming a cycle of length $\text{dist}[v] + 1$.

```cpp
// Intuition: Removing an edge (u, v) from a cycle turns the remaining cycle into a simple path between u and v; the shortest such path plus 1 gives the shortest cycle containing (u, v).
// Approach: Iterate over every undirected edge (u, v) once (u < v), run BFS from u to find the shortest path to v while ignoring the direct edge (u, v), and update the minimum cycle length with dist[v] + 1.
// Time Complexity: O(E * (V + E)), since we run an O(V + E) BFS for each of the E undirected edges (up to O(V^3) in dense graphs).
// Space Complexity: O(V), used by the BFS distance array and traversal queue.
class Solution {
  public:
    int shortCycle(vector<vector<int>>& adj) {
        int V = adj.size();
        int ans = INT_MAX;

        // Iterate over every unique undirected edge (u, v)
        for (int u = 0; u < V; u++) {
            for (int v : adj[u]) {
                if (u >= v) continue; // Process each undirected edge once

                vector<int> dist(V, -1);
                queue<int> q;

                dist[u] = 0;
                q.push(u);

                // BFS from u to find shortest path to v without using direct edge (u, v)
                while (!q.empty()) {
                    int curr = q.front();
                    q.pop();

                    for (int nxt : adj[curr]) {
                        // Skip the removed edge (u, v)
                        if ((curr == u && nxt == v) || (curr == v && nxt == u)) continue;

                        if (dist[nxt] == -1) {
                            dist[nxt] = dist[curr] + 1;
                            q.push(nxt);
                        }
                    }
                }

                // If v is reachable, a cycle of length dist[v] + 1 exists
                if (dist[v] != -1) {
                    ans = min(ans, dist[v] + 1);
                }
            }
        }

        return (ans == INT_MAX) ? -1 : ans;
    }
};

/*
 *
 * Dry Run
 *
 * Input: adj = [[1, 2], [0, 2], [0, 1]] (Triangle graph, V = 3)
 *
 * Edge (0, 1):
 * Ignore direct edge (0, 1) and run BFS from 0.
 * Visit 0 -> dist[0] = 0
 * Neighbor 2 -> dist[2] = 1
 * From 2, neighbor 1 -> dist[1] = 2
 * Cycle length = dist[1] + 1 = 2 + 1 = 3 -> ans = 3
 *
 * Edge (0, 2):
 * Ignore direct edge (0, 2) and run BFS from 0.
 * Path 0 -> 1 -> 2 gives dist[2] = 2 -> cycle length = 3 -> ans = 3
 *
 * Edge (1, 2):
 * Ignore direct edge (1, 2) and run BFS from 1.
 * Path 1 -> 0 -> 2 gives dist[2] = 2 -> cycle length = 3 -> ans = 3
 *
 * Output: 3
 *
 */
```

---

### Approach 2: Optimized (BFS Shortest-Path Tree from Every Vertex)

#### Intuition
Instead of iterating over every edge, we can start a BFS from each vertex `src`. BFS explores vertices in non-decreasing order of shortest distance from `src`. Whenever a vertex `u` encounters an already visited neighbor `v` that is **not** its direct BFS parent (`v != parent[u]`), the two shortest paths from `src` to `u` and `src` to `v` meet across edge `(u, v)`, forming a cycle of length `dist[u] + dist[v] + 1`.

```cpp
// Intuition: In an unweighted graph, BFS from a vertex builds a shortest-path tree; encountering an already visited non-parent vertex closes a cycle of length dist[u] + dist[v] + 1.
// Approach: Run BFS starting from each vertex src (0 to V - 1), tracking shortest distances and immediate parents; whenever an explored edge (u, v) reaches a visited node v != parent[u], update the minimum cycle length.
// Time Complexity: O(V * (V + E)), because we perform a standard O(V + E) BFS starting from each of the V vertices.
// Space Complexity: O(V), for storing the dist and parent arrays along with the BFS queue.
class Solution {
  public:
    int shortCycle(vector<vector<int>>& adj) {
        int V = adj.size();
        int ans = INT_MAX;

        // Run BFS from every vertex as the source
        for (int src = 0; src < V; src++) {
            vector<int> dist(V, -1);
            vector<int> parent(V, -1);
            queue<int> q;

            dist[src] = 0;
            q.push(src);

            while (!q.empty()) {
                int u = q.front();
                q.pop();

                for (int v : adj[u]) {
                    if (dist[v] == -1) {
                        // Unvisited neighbor: extend shortest-path tree
                        dist[v] = dist[u] + 1;
                        parent[v] = u;
                        q.push(v);
                    } else if (v != parent[u]) {
                        // Visited non-parent neighbor: cycle detected
                        ans = min(ans, dist[u] + dist[v] + 1);
                    }
                }
            }
        }

        return (ans == INT_MAX) ? -1 : ans;
    }
};

/*
 *
 * Dry Run
 *
 * Input: adj = [[5, 6], [5, 6, 4], [6, 3], [2, 4], [3, 1], [0, 1], [0, 1, 2]] (V = 7)
 *
 * Source src = 0:
 * Initialize dist[0] = 0, queue = [0]
 * Pop 0: visit 5 (dist[5] = 1, parent[5] = 0) and 6 (dist[6] = 1, parent[6] = 0)
 * Pop 5: neighbor 0 is parent[5]; visit 1 (dist[1] = 2, parent[1] = 5)
 * Pop 6: neighbor 0 is parent[6]; neighbor 1 is already visited and 1 != parent[6] (0)
 * Cycle found: dist[6] + dist[1] + 1 = 1 + 2 + 1 = 4 -> ans = 4
 * Visit 2 (dist[2] = 2, parent[2] = 6)
 * Pop 1: neighbors 5 (parent), 6 (visited, != parent[1], gives 2 + 1 + 1 = 4), visit 4 (dist[4] = 3, parent[4] = 1)
 * Pop 2: neighbor 6 (parent), visit 3 (dist[3] = 3, parent[3] = 2)
 * Pop 4: neighbor 1 (parent), neighbor 3 (visited, != parent[4], gives 3 + 3 + 1 = 7)
 * Pop 3: neighbors 2 (parent) and 4 (visited, gives 3 + 3 + 1 = 7)
 *
 * Continuing BFS from src = 1..6 finds minimum cycle length 4 (0 -> 5 -> 1 -> 6 -> 0).
 *
 * Output: 4
 *
 */
```

---

## 🔑 Key Insights

- **Why DFS Alone Fails for Shortest Cycle:** Standard DFS finds *a* cycle, not necessarily the *shortest* one, because DFS explores depth-first rather than level-by-level in order of edge distance. BFS guarantees shortest paths in unweighted graphs.
- **Handling Both Odd and Even Cycles:**
  - For an **odd-length** cycle $2k + 1$ containing `src`, the two antipodal vertices $u$ and $v$ farthest from `src` both lie at distance $k$ and share an edge $(u, v)$, giving $k + k + 1 = 2k + 1$.
  - For an **even-length** cycle $2k$ containing `src`, the unique antipodal vertex $w$ at distance $k$ has two neighbors on the cycle at distance $k - 1$; one becomes `parent[w]` while the other ($u$) triggers $(k - 1) + k + 1 = 2k$.
- **Why `v != parent[u]` is Essential:** Since the graph is undirected, every tree edge $(u, v)$ appears in both `adj[u]` and `adj[v]`. Checking `v != parent[u]` prevents falsely treating an immediate backtrack step as a 2-edge cycle.
- **Complexity Advantage:** Running BFS per vertex takes $\mathcal{O}(V(V + E))$ instead of $\mathcal{O}(E(V + E))$, avoiding $\mathcal{O}(V^3)$ blowup when $E \approx V^2$.

---

## 🚀 Further Exploration

- **Related GeeksforGeeks Problems:**
  - [Detect Cycle in an Undirected Graph](https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1)
  - [Detect Cycle in a Directed Graph](https://www.geeksforgeeks.org/problems/detect-cycle-in-a-directed-graph/1)
  - [Shortest Path in Undirected Graph](https://www.geeksforgeeks.org/problems/shortest-path-in-undirected-graph-having-unit-distance/1)
  - [Minimum Weight Cycle in an Undirected Graph](https://www.geeksforgeeks.org/problems/minimum-weight-cycle/1)
- **Follow-up Challenges:**
  1. How would you modify the algorithm if the graph has **positive edge weights**? *(Hint: Use Dijkstra's algorithm by removing each edge $(u, v)$.)*
  2. How would you reconstruct and print the **actual vertices** belonging to the shortest cycle?

---

## 📚 References

- **Original Problem:** [GeeksforGeeks — Shortest Cycle](https://www.geeksforgeeks.org/problems/shortest-cycle/1)
- **Graph Theory Concept:** [Girth (Graph Theory) — Wikipedia](https://en.wikipedia.org/wiki/Girth_(graph_theory))

---

## 👨‍💻 Author

- **GitHub:** [imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

![Graph](https://img.shields.io/badge/Topic-Graph-blueviolet?style=flat-square)
![BFS](https://img.shields.io/badge/Algorithm-BFS-success?style=flat-square)
![DFS](https://img.shields.io/badge/Topic-DFS-informational?style=flat-square)
![Shortest Path](https://img.shields.io/badge/Concept-Shortest_Path-orange?style=flat-square)
![GeeksforGeeks](https://img.shields.io/badge/Platform-GeeksforGeeks-298D46?style=flat-square)