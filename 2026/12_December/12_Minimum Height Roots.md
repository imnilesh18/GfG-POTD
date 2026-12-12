# 🟧 Minimum Height Roots

<p align="center">
  <a href="https://www.geeksforgeeks.org/problems/minimum-height-roots/1">
    <img src="https://img.shields.io/badge/GeeksforGeeks-298D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white" alt="GeeksforGeeks" />
  </a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-FFC01E?style=for-the-badge" alt="Difficulty: Medium" />
  <img src="https://img.shields.io/badge/Accuracy-64.16%25-00B8A3?style=for-the-badge" alt="Accuracy: 64.16%" />
  <img src="https://img.shields.io/badge/Points-4-3B82F6?style=for-the-badge" alt="Points: 4" />
  <img src="https://img.shields.io/badge/License-MIT-8B5CF6?style=for-the-badge" alt="License: MIT" />
</p>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 📝 Problem Statement

Given an undirected graph with tree characteristics, consisting of `V` vertices numbered from `0` to `V - 1`, represented by an adjacency list `adj[][]`, where `adj[u]` contains all vertices connected to vertex `u`.

Any vertex can be chosen as the root of the tree. Find **all the vertices** that, when chosen as the root, result in the **minimum possible height** of the tree.

> **Note:** The height of a rooted tree is defined as the **maximum number of edges** on the path from the root to any leaf node. Return the resulting vertices in any order.

---

## 🧪 Examples

### Example 1
```text
Input:  adj[][] = [[2], [2], [0, 1, 3], [2, 4], [3]]
Output: [2, 3]
Explanation: If we choose vertices 2 or 3 as the root, the resulting tree has the minimum possible height, which is 2.
```

### Example 2
```text
Input:  adj[][] = [[1, 2, 3], [0], [0], [0]]
Output: [0]
Explanation: Only vertex 0 as root gives the minimum possible height, which is 1.
```

<details>
<summary><b>📖 Example Breakdown (Example 1)</b></summary>
<br>

Consider the tree structure for `adj[][] = [[2], [2], [0, 1, 3], [2, 4], [3]]`:

```text
  0
   \
    2 --- 3 --- 4
   /
  1
```

Let us compare the height when each vertex is chosen as the root:
- **Root = `0`**: Longest path `0 -> 2 -> 3 -> 4` $\rightarrow$ Height = `3`
- **Root = `1`**: Longest path `1 -> 2 -> 3 -> 4` $\rightarrow$ Height = `3`
- **Root = `2`**: Longest paths `2 -> 0`, `2 -> 1`, `2 -> 3 -> 4` $\rightarrow$ Height = `2` ✅
- **Root = `3`**: Longest paths `3 -> 4`, `3 -> 2 -> 0`, `3 -> 2 -> 1` $\rightarrow$ Height = `2` ✅
- **Root = `4`**: Longest path `4 -> 3 -> 2 -> 0` $\rightarrow$ Height = `3`

Both vertex `2` and vertex `3` sit at the center of the longest path (`0 - 2 - 3 - 4`) and yield the minimum height of `2`, so the answer is `[2, 3]`.

</details>

---

## 🔒 Constraints

- $1 \le \text{adj.size()} \le 10^5$
- $0 \le \text{adj}[i][j] < \text{adj.size()}$

**Expected Complexities:**
- **Time Complexity:** $\mathcal{O}(V)$
- **Auxiliary Space:** $\mathcal{O}(V)$

---

## 💡 Solution Approaches

### 1. Brute Force Approach (BFS From Every Vertex)

**Summary & Intuition:**  
If we root the tree at a vertex `u`, the height of that rooted tree is simply the maximum shortest-path distance from `u` to any other vertex. We can run a Breadth-First Search (BFS) starting from every vertex `0` through `V - 1`, record the tree height produced by each root, and return all vertices that achieve the minimum height.

```cpp
// Intuition: The height of a tree rooted at any vertex u is the longest shortest-path distance from u to any other vertex. By computing this height for every vertex and picking those that achieve the global minimum, we can identify all minimum-height roots.
// Approach: Run a Breadth-First Search (BFS) starting from each vertex i (0 to V - 1) to measure its tree height, track the minimum height found across all roots, and collect all vertices whose height equals that minimum.
// Time Complexity: O(V^2) — performing a full BFS traversal of V vertices and V - 1 edges for each of the V candidate roots takes V * O(V) time.
// Space Complexity: O(V) — storing the visited array, BFS queue, and heights array requires linear auxiliary space.
class Solution {
  public:
    vector<int> minHeightRoot(vector<vector<int>>& adj) {
        int V = adj.size();
        vector<int> heights(V, 0); // Stores tree height when rooted at each vertex
        int minH = INT_MAX;        // Tracks minimum height among all possible roots

        // Try each vertex i as the root of the tree
        for (int i = 0; i < V; i++) {
            vector<bool> vis(V, false);
            queue<int> q;
            q.push(i);
            vis[i] = true;
            int level = -1; // Counts edges from root to farthest leaf

            // Level-order BFS to compute height from root i
            while (!q.empty()) {
                int sz = q.size();
                level++;
                while (sz--) {
                    int u = q.front();
                    q.pop();
                    for (int v : adj[u]) {
                        if (!vis[v]) {
                            vis[v] = true;
                            q.push(v);
                        }
                    }
                }
            }

            heights[i] = level;
            minH = min(minH, level); // Update global minimum height
        }

        // Collect all vertices that yield the minimum tree height
        vector<int> ans;
        for (int i = 0; i < V; i++) {
            if (heights[i] == minH) {
                ans.push_back(i);
            }
        }

        return ans;
    }
};

/*
*
* Dry Run
*
* Input: adj = [[1, 2, 3], [0], [0], [0]], V = 4
*
* Root i = 0:
*   Level 0 visits {0}, Level 1 visits {1, 2, 3}
*   heights[0] = 1, minH = 1
*
* Root i = 1:
*   Level 0 visits {1}, Level 1 visits {0}, Level 2 visits {2, 3}
*   heights[1] = 2, minH = 1
*
* Root i = 2:
*   Level 0 visits {2}, Level 1 visits {0}, Level 2 visits {1, 3}
*   heights[2] = 2, minH = 1
*
* Root i = 3:
*   Level 0 visits {3}, Level 1 visits {0}, Level 2 visits {1, 2}
*   heights[3] = 2, minH = 1
*
* Collecting vertices with heights[i] == 1 gives [0]
*
*/
```

---

### 2. Optimized Approach (Topological Leaf Trimming / Kahn's Algorithm)

**Summary & Intuition:**  
In any tree, the vertices that minimize the maximum distance to all leaves are the **center nodes (centroids)** lying at the midpoint of the tree's diameter (longest path). Notice that a tree can have **at most 2 center nodes** (1 when the diameter has an odd number of nodes, and 2 when it has an even number of nodes).

By repeatedly peeling off the outermost leaf nodes (`degree == 1`) layer by layer—just like Kahn's topological sort—we shrink the tree equally from all ends until `1` or `2` nodes remain. Those final remaining nodes are guaranteed to be the minimum-height roots.

```cpp
// Intuition: The roots that minimize tree height are always the center nodes (centroids) of the tree's longest path. Just like peeling layers of an onion, repeatedly removing leaf nodes (degree 1) from the outside inward leaves behind the 1 or 2 center vertices.
// Approach: Handle the single-node base case, compute the degree of every vertex, push all initial leaf nodes (degree 1) into a queue, and iteratively trim leaves level by level until 2 or fewer vertices remain in the graph.
// Time Complexity: O(V) — each vertex and each of the V - 1 edges is pushed into the queue and processed at most once.
// Space Complexity: O(V) — the degree array and BFS queue each store at most V elements.
class Solution {
  public:
    vector<int> minHeightRoot(vector<vector<int>>& adj) {
        int V = adj.size();
        if (V == 1) return {0}; // Base case: single vertex is its own minimum height root

        vector<int> deg(V, 0); // Stores current degree of each vertex
        queue<int> q;          // Queue to process leaf nodes layer by layer

        // Calculate degrees and enqueue all initial leaves (degree == 1)
        for (int i = 0; i < V; i++) {
            deg[i] = adj[i].size();
            if (deg[i] == 1) {
                q.push(i);
            }
        }

        int remNodes = V; // Tracks remaining unpruned vertices

        // Trim outer leaves until at most 2 center nodes remain
        while (remNodes > 2) {
            int sz = q.size();
            remNodes -= sz; // Remove current layer of leaves

            while (sz--) {
                int leaf = q.front();
                q.pop();

                // Decrement degree of adjacent nodes and enqueue newly formed leaves
                for (int neighbor : adj[leaf]) {
                    deg[neighbor]--;
                    if (deg[neighbor] == 1) {
                        q.push(neighbor);
                    }
                }
            }
        }

        // Remaining nodes in the queue are the minimum height roots
        vector<int> ans;
        while (!q.empty()) {
            ans.push_back(q.front());
            q.pop();
        }

        return ans;
    }
};

/*
*
* Dry Run
*
* Input: adj = [[2], [2], [0, 1, 3], [2, 4], [3]], V = 5
*
* Initial Degrees:
*   deg[0] = 1, deg[1] = 1, deg[2] = 3, deg[3] = 2, deg[4] = 1
*   Initial Queue q = [0, 1, 4], remNodes = 5
*
* Iteration 1 (remNodes = 5 > 2):
*   sz = 3, remNodes becomes 5 - 3 = 2
*   Pop 0 -> decrement deg[2] to 2
*   Pop 1 -> decrement deg[2] to 1 -> push 2 into q
*   Pop 4 -> decrement deg[3] to 1 -> push 3 into q
*   Queue q is now [2, 3]
*
* Loop Ends (remNodes = 2 is not > 2):
*   Pop remaining elements from q into ans -> [2, 3]
*
*/
```

---

## 🔑 Key Insights

- **At Most Two Minimum-Height Roots:** Every tree has a unique center consisting of either **1 vertex** (if the longest path length in edges is even) or **2 adjacent vertices** (if the longest path length in edges is odd). That is why the trimming loop stops cleanly at `while (remNodes > 2)`.
- **Why Leaves Can Never Be Optimal (for $V > 2$):** Choosing a leaf as the root forces the longest path to start at one extreme end of the tree, maximizing the height instead of halving it. Removing all current leaves simultaneously reduces the height from every outer branch by `1`.
- **Single-Vertex Edge Case (`V == 1`):** When `V == 1`, vertex `0` has degree `0` (not `1`). Handling `if (V == 1) return {0};` upfront avoids returning an empty vector.

---

## 🚀 Further Exploration

- [Diameter of a Binary Tree — GeeksforGeeks](https://www.geeksforgeeks.org/problems/diameter-of-binary-tree/1)
- [Topological Sort — GeeksforGeeks](https://www.geeksforgeeks.org/problems/topological-sort/1)
- [310. Minimum Height Trees — LeetCode](https://leetcode.com/problems/minimum-height-trees/)
- [Find Center of Star Graph — GeeksforGeeks](https://www.geeksforgeeks.org/dsa/find-center-of-star-graph/)

---

## 📚 References

- [GeeksforGeeks Problem: Minimum Height Roots](https://www.geeksforgeeks.org/problems/minimum-height-roots/1)
- [GeeksforGeeks Article: Roots of a Tree Which Give Minimum Height](https://www.geeksforgeeks.org/dsa/roots-tree-gives-minimum-height/)

---

## 👨‍💻 Author

- [imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

![Graph](https://img.shields.io/badge/Topic-Graph-blue?style=flat-square)
![Topological Sort](https://img.shields.io/badge/Topic-Topological_Sort-blue?style=flat-square)
![BFS](https://img.shields.io/badge/Topic-BFS-blue?style=flat-square)
![Tree Center](https://img.shields.io/badge/Topic-Tree_Center-blue?style=flat-square)
![GeeksforGeeks](https://img.shields.io/badge/Platform-GeeksforGeeks-298D46?style=flat-square)
![Bloomberg](https://img.shields.io/badge/Company-Bloomberg-gray?style=flat-square)
![Amazon](https://img.shields.io/badge/Company-Amazon-gray?style=flat-square)
![Microsoft](https://img.shields.io/badge/Company-Microsoft-gray?style=flat-square)
![Adobe](https://img.shields.io/badge/Company-Adobe-gray?style=flat-square)
![Google](https://img.shields.io/badge/Company-Google-gray?style=flat-square)