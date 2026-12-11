# 🟧 Graph Diameter

<p align="center">
  <a href="https://www.geeksforgeeks.org/problems/diameter-of-a-graph/1">
    <img src="https://img.shields.io/badge/GeeksforGeeks-298D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white" alt="GeeksforGeeks" />
  </a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-FFC01E?style=for-the-badge" alt="Difficulty: Medium" />
  <img src="https://img.shields.io/badge/Accuracy-60.58%25-2EA44F?style=for-the-badge" alt="Accuracy: 60.58%" />
  <img src="https://img.shields.io/badge/Points-4-0969DA?style=for-the-badge" alt="Points: 4" />
  <img src="https://img.shields.io/badge/Company-NPCI-6F42C1?style=for-the-badge" alt="Company: NPCI" />
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License: MIT" />
  </a>
</p>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 📋 Problem Statement

Given an undirected connected graph with `V` vertices numbered from `0` to `V - 1`, represented as an adjacency list `adj[][]`, where `adj[u]` contains all vertices directly connected to vertex `u`.

Find the **diameter** of the graph. The diameter of a graph is the **number of edges** in the longest path between any two vertices in the graph.

> **Note:** The graph does not contain any cycles (i.e., it is an unrooted tree with $V$ vertices and $V - 1$ edges).

---

## 💡 Examples

### Example 1
```text
Input: adj[][] = [[1, 4], [0, 3, 2], [1, 5], [1], [0], [2]]
Output: 4
Explanation: The longest path in the graph is from vertex 4 to vertex 5 (4 -> 0 -> 1 -> 2 -> 5), which consists of 4 edges.
```

### Example 2
```text
Input: adj[][] = [[2, 4, 3], [3, 6], [0], [0, 1, 5], [0], [3], [1]]
Output: 4
Explanation: The longest path in the graph is from vertex 2 to vertex 6 (2 -> 0 -> 3 -> 1 -> 6), which consists of 4 edges.
```

<details>
<summary><b>📖 Example Breakdown (Example 1)</b></summary>
<br>

Consider the graph structure from **Example 1**:

```text
    4
    |
    0
    |
    1 --- 3
    |
    2
    |
    5
```

1. **Adjacency Connections:**
   - `0` connects to `1` and `4`
   - `1` connects to `0`, `3`, and `2`
   - `2` connects to `1` and `5`
   - `3`, `4`, and `5` are leaf vertices (degree `1`).
2. **Candidate Longest Paths (counted by edges):**
   - `4 -> 0 -> 1 -> 3`: **3 edges**
   - `3 -> 1 -> 2 -> 5`: **3 edges**
   - `4 -> 0 -> 1 -> 2 -> 5`: **4 edges**
3. **Result:** The maximum edge length among all pairs of vertices is **`4`**.

</details>

---

## 🔒 Constraints

- $2 \le \text{adj.size()} \le 10^5$
- $0 \le \text{adj}[i][j] < \text{adj.size()}$
- **Expected Time Complexity:** $\mathcal{O}(V + E)$
- **Expected Auxiliary Space:** $\mathcal{O}(V)$

---

## 🧠 Solution Approaches

### 1. Brute Force Approach (BFS from Every Vertex)

- **Intuition:** Since the graph is connected and acyclic, there is a unique simple path between every pair of vertices. Running a Breadth-First Search (BFS) from a vertex `start` gives the exact edge distance from `start` to every other vertex. Repeating this from all $V$ vertices guarantees finding the maximum path length.
- **Why it Fails on Large Inputs:** With $V \le 10^5$, executing $V$ traversals takes $\mathcal{O}(V \times (V + E)) = \mathcal{O}(V^2) \approx 10^{10}$ operations, resulting in **Time Limit Exceeded (TLE)**.

```cpp
// Intuition: The diameter is the maximum edge distance between any two vertices, which can be found by measuring shortest paths from every vertex.
// Approach: Run a BFS traversal starting from each vertex 0 to V - 1, compute edge distances to all reachable nodes, and track the global maximum distance.
// Time Complexity: O(V * (V + E)), because a full O(V + E) BFS is executed for each of the V vertices (causes TLE for V up to 10^5).
// Space Complexity: O(V), used by the distance array and queue during each BFS traversal.

class Solution {
  public:
    int diameter(vector<vector<int>>& adj) {
        // Code here
        int V = adj.size();
        int maxDiameter = 0;

        // Try every vertex as the starting endpoint of a path
        for (int start = 0; start < V; start++) {
            vector<int> dist(V, -1);
            queue<int> q;

            dist[start] = 0;
            q.push(start);

            while (!q.empty()) {
                int curr = q.front();
                q.pop();

                // Update overall longest path found so far
                maxDiameter = max(maxDiameter, dist[curr]);

                for (int neighbor : adj[curr]) {
                    if (dist[neighbor] == -1) {
                        dist[neighbor] = dist[curr] + 1;
                        q.push(neighbor);
                    }
                }
            }
        }

        return maxDiameter;
    }
};

/*
 *
 * Dry Run
 *
 * Input: adj = [[1, 4], [0, 3, 2], [1, 5], [1], [0], [2]] (V = 6)
 *
 * start = 0: dist = [0, 1, 2, 2, 1, 3] -> max distance = 3, maxDiameter = 3
 * start = 1: dist = [1, 0, 1, 1, 2, 2] -> max distance = 2, maxDiameter = 3
 * start = 2: dist = [2, 1, 0, 2, 3, 1] -> max distance = 3, maxDiameter = 3
 * start = 3: dist = [2, 1, 2, 0, 3, 3] -> max distance = 3, maxDiameter = 3
 * start = 4: dist = [1, 2, 3, 3, 0, 4] -> max distance = 4, maxDiameter = 4
 * start = 5: dist = [3, 2, 1, 3, 4, 0] -> max distance = 4, maxDiameter = 4
 *
 * Output: 4
 *
 */
```

---

### 2. Optimized Approach 1 (Two-Pass BFS — Farthest Endpoint Trick)

- **Intuition:** Because the graph is connected and acyclic (a tree), a classic graph theory property holds: **if you start at any arbitrary vertex `0` and find the vertex `u` farthest from it, `u` is guaranteed to be one of the endpoints of a diameter path.** Running a second traversal from `u` to find its farthest vertex `v` gives the exact diameter.
- **Approach:**
  1. Run **Pass 1 (BFS)** from vertex `0` to identify the farthest vertex `end1`.
  2. Run **Pass 2 (BFS)** from `end1` to find the maximum edge distance to any vertex `end2`.
  3. Return that maximum distance.
- **Advantage:** Iterative BFS completely avoids recursion stack overflow on deep linear graphs ($V = 10^5$).

```cpp
// Intuition: In any connected acyclic graph (tree), the farthest vertex from an arbitrary starting vertex is guaranteed to be one endpoint of the diameter.
// Approach: Perform a first BFS from vertex 0 to find the farthest node (end1), then perform a second BFS from end1 to compute the maximum edge distance to any other node.
// Time Complexity: O(V + E), as we perform exactly two linear BFS traversals across the graph.
// Space Complexity: O(V), required for the visited/distance array and the BFS queue.

class Solution {
  public:
    // Helper BFS returning {farthestNode, maxDistanceInEdges} from src
    pair<int, int> bfsFarthest(int src, vector<vector<int>>& adj) {
        int V = adj.size();
        vector<int> dist(V, -1);
        queue<int> q;

        dist[src] = 0;
        q.push(src);

        int farthestNode = src;
        int maxDist = 0;

        while (!q.empty()) {
            int curr = q.front();
            q.pop();

            // Track the node with the greatest edge distance from src
            if (dist[curr] > maxDist) {
                maxDist = dist[curr];
                farthestNode = curr;
            }

            for (int neighbor : adj[curr]) {
                if (dist[neighbor] == -1) {
                    dist[neighbor] = dist[curr] + 1;
                    q.push(neighbor);
                }
            }
        }

        return {farthestNode, maxDist};
    }

    int diameter(vector<vector<int>>& adj) {
        // Code here
        // Pass 1: Find one endpoint of the diameter starting from node 0
        int end1 = bfsFarthest(0, adj).first;

        // Pass 2: Find the farthest distance from end1 to get the diameter
        int maxDiameter = bfsFarthest(end1, adj).second;

        return maxDiameter;
    }
};

/*
 *
 * Dry Run
 *
 * Input: adj = [[1, 4], [0, 3, 2], [1, 5], [1], [0], [2]] (V = 6)
 *
 * Pass 1 from src = 0:
 * Queue visits 0 (dist 0) -> 1 (dist 1), 4 (dist 1) -> 3 (dist 2), 2 (dist 2) -> 5 (dist 3)
 * Farthest node from 0 is end1 = 5 with distance 3
 *
 * Pass 2 from src = 5:
 * Queue visits 5 (dist 0) -> 2 (dist 1) -> 1 (dist 2) -> 0 (dist 3), 3 (dist 3) -> 4 (dist 4)
 * Farthest node from 5 is 4 with maxDist = 4
 *
 * Output: 4
 *
 */
```

---

### 3. Optimized Approach 2 (Single-Pass DFS — Top Two Subtree Depths)

- **Intuition:** Every simple path in a rooted tree has a unique highest vertex (Lowest Common Ancestor) where the path bends. For any vertex `curr`, the longest path passing through `curr` is the sum of the **two longest downward branch depths** (`maxDepth1 + maxDepth2`) extending into its distinct subtrees.
- **Approach:**
  1. Root the acyclic graph arbitrarily at vertex `0` and run a single post-order DFS with `(curr, parent)`.
  2. For every child `neighbor != parent`, compute `childDepth = 1 + dfs(neighbor, curr)`.
  3. Maintain the top two child depths `maxDepth1` and `maxDepth2` at `curr`, updating `maxDiameter = max(maxDiameter, maxDepth1 + maxDepth2)`.
  4. Return `maxDepth1` to the parent call.

```cpp
// Intuition: Every path in a tree has a unique highest node where it turns; the longest path through any node equals the sum of its two deepest child branches.
// Approach: Root the graph at vertex 0 and run a single DFS passing (curr, parent) to track the top two downward branch depths at each node, updating the global diameter.
// Time Complexity: O(V + E), since every vertex and undirected edge is visited once during the single DFS traversal.
// Space Complexity: O(V), used by the recursion call stack in the worst-case skewed tree.

class Solution {
  public:
    // Returns the longest downward edge depth from curr
    int dfs(int curr, int parent, vector<vector<int>>& adj, int& maxDiameter) {
        int maxDepth1 = 0;
        int maxDepth2 = 0;

        for (int neighbor : adj[curr]) {
            // Avoid traversing back to the parent in an undirected graph
            if (neighbor == parent)
                continue;

            int childDepth = 1 + dfs(neighbor, curr, adj, maxDiameter);

            // Keep track of the two deepest child subtrees
            if (childDepth > maxDepth1) {
                maxDepth2 = maxDepth1;
                maxDepth1 = childDepth;
            } else if (childDepth > maxDepth2) {
                maxDepth2 = childDepth;
            }
        }

        // Longest path passing through curr combines its two longest branches
        maxDiameter = max(maxDiameter, maxDepth1 + maxDepth2);
        return maxDepth1;
    }

    int diameter(vector<vector<int>>& adj) {
        // Code here
        int maxDiameter = 0;
        dfs(0, -1, adj, maxDiameter);
        return maxDiameter;
    }
};

/*
 *
 * Dry Run
 *
 * Input: adj = [[1, 4], [0, 3, 2], [1, 5], [1], [0], [2]] (V = 6)
 *
 * dfs(3, 1) -> leaf returns 0
 * dfs(5, 2) -> leaf returns 0
 * dfs(2, 1) -> child 5 gives depth 1 -> maxDiameter = 1, returns 1
 * dfs(1, 0) -> child 3 gives depth 1, child 2 gives depth 2 -> maxDiameter = max(1, 2 + 1) = 3, returns 2
 * dfs(4, 0) -> leaf returns 0
 * dfs(0, -1) -> child 1 gives depth 3, child 4 gives depth 1 -> maxDiameter = max(3, 3 + 1) = 4, returns 3
 *
 * Output: 4
 *
 */
```

---

## 🔑 Key Insights

1. **Acyclic Graph = Unrooted Tree:** Because the problem states the graph is connected and contains no cycles, it has $E = V - 1$ edges and a unique simple path between any pair of vertices.
2. **Edges vs. Nodes Count:** The problem explicitly defines diameter as the **number of edges** in the longest path (so a single edge between 2 vertices has diameter `1`, not `2`).
3. **Why Two-Pass BFS/DFS Works:** Suppose $(a, b)$ is a true diameter path and `u` is the farthest node from an arbitrary start `s`. Because trees have no cycles, the path from `s` to `u` must intersect or share structure with $(a, b)$ in such a way that `u` is always one of the endpoints achieving maximum eccentricity.
4. **BFS vs. DFS Trade-off:** Both Two-Pass BFS and Single-Pass DFS run in $\mathcal{O}(V + E)$ time and $\mathcal{O}(V)$ space, but Two-Pass BFS uses heap memory (`std::queue`) rather than the call stack, making it completely immune to stack overflow on worst-case path graphs of length $10^5$.

---

## 🚀 Further Exploration

- [Diameter of a Binary Tree](https://www.geeksforgeeks.org/problems/diameter-of-binary-tree/1) — Classic binary tree version of this problem.
- [Diameter of a Graph Without Cycles (Article)](https://www.geeksforgeeks.org/dsa/diameter-tree-using-dfs/) — Detailed theoretical proofs of both two-pass and single-pass approaches.
- [Graph Measurements: Distance, Diameter, Eccentricity, Radius, Center](https://www.geeksforgeeks.org/engineering-mathematics/graph-measurements-length-distance-diameter-eccentricity-radius-center/) — Explore graph centers and minimum height trees (MHTs), which lie at the midpoint of the graph's diameter.

---

## 📚 References

- **GeeksforGeeks Problem:** [Graph Diameter](https://www.geeksforgeeks.org/problems/diameter-of-a-graph/1)
- **Concepts:** Breadth-First Search (BFS), Depth-First Search (DFS), Tree Diameter & Eccentricity

---

## 👨‍💻 Author

- [imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

`#GeeksforGeeks` `#Graph` `#DFS` `#BFS` `#Tree` `#Diameter` `#Medium` `#NPCI` `#CPlusPlus`