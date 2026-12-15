# 🟧 Level of Node

<p align="center">
  <a href="https://www.geeksforgeeks.org/problems/level-of-nodes-1587115620/1">
    <img src="https://img.shields.io/badge/GeeksforGeeks-Level%20of%20Node-2F8D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white" alt="GeeksforGeeks" />
  </a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-FFB800?style=for-the-badge" alt="Difficulty: Medium" />
  <img src="https://img.shields.io/badge/Accuracy-50.95%25-blue?style=for-the-badge" alt="Accuracy: 50.95%" />
  <img src="https://img.shields.io/badge/Points-4-orange?style=for-the-badge" alt="Points: 4" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
</p>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 📋 Problem Statement

Given an **undirected acyclic graph** with `V` vertices numbered from `0` to `V - 1`, represented by an adjacency list `adj[][]`, and an integer `x`, find the **level** of vertex `x`.

- The **level** of a vertex is defined as the **minimum number of edges** required to reach it from vertex `0` (where vertex `0` is at level `0`).
- Return `-1` if vertex `x` is **not reachable** from vertex `0`.

---

## 💡 Examples

### Example 1
```text
Input:  adj[][] = [[1, 2], [0, 3], [0, 4], [1], [2]], x = 4
Output: 2
Explanation: The path from vertex 0 to vertex 4 is 0 -> 2 -> 4, which contains 2 edges. Therefore, the level of vertex 4 is 2.
```

### Example 2
```text
Input:  adj[][] = [[1, 2], [0, 3], [0, 5], [1], [6], [2], [4]], x = 4
Output: -1
Explanation: Vertex 4 is not connected to vertex 0. Therefore, vertex 4 cannot be reached from vertex 0, so the answer is -1.
```

<details>
<summary><b>📖 Example Breakdown</b></summary>
<br>

Let's visualize **Example 1** (`V = 5`, `x = 4`):

```text
        0          <-- Level 0 (Starting Vertex)
       / \
      1   2        <-- Level 1 (1 edge away from 0)
     /     \
    3       4      <-- Level 2 (2 edges away from 0)
```

1. **Level 0:** We start at source vertex `0`. Distance from `0` to `0` is `0`.
2. **Level 1:** From vertex `0`, we visit its direct neighbors `1` and `2`. Both are `1` edge away from `0`.
3. **Level 2:** From vertex `1`, we reach `3`. From vertex `2`, we reach `4`. Both `3` and `4` are `2` edges away from `0`.
4. **Result:** Since target `x = 4` is discovered at **Level 2**, we immediately return `2`.

In **Example 2**, vertices `4` and `6` form a separate disconnected component (`4 -- 6`) with no path from `0`, so exploring from `0` finishes without reaching `4` and returns `-1`.

</details>

---

## 🔒 Constraints & Expected Complexities

- `1 ≤ adj.size() ≤ 10^5`
- `0 ≤ adj[i][j], x < adj.size()`
- The graph does not contain multiple edges.

| Metric | Expected Complexity |
| :--- | :--- |
| **Time Complexity** | `O(V + E)` |
| **Auxiliary Space** | `O(V)` |

---

## 🧠 Solution Approaches

### Approach 1: Depth-First Search (DFS) — Recursive Traversal

Since the graph is guaranteed to be an **undirected acyclic graph** (a tree or forest), there is **at most one unique simple path** between vertex `0` and any reachable vertex `x`. Starting DFS from vertex `0` with `level = 0` and incrementing `level + 1` at each recursive step will find the exact edge distance to `x` if it lies in the same connected component. *(Note: For `V` up to `10^5` in a skewed chain, deep recursion can risk call-stack overflow, making iterative BFS safer in practice.)*

```cpp
// Intuition: Because the graph is acyclic, there is at most one simple path from vertex 0 to vertex x, so the depth at which x is encountered during DFS equals its level.
// Approach: Maintain a visited array of size V and run recursive DFS starting from vertex 0 at level 0, incrementing level by 1 for each unvisited neighbor until x is found or all reachable vertices are explored.
// Time Complexity: O(V + E) - Every reachable vertex and its incident edges are visited at most once.
// Space Complexity: O(V) - Uses O(V) space for the visited array and up to O(V) recursion stack space in the worst case.

class Solution {
  public:
    int dfs(int curr, int target, int level, vector<vector<int>>& adj, vector<bool>& visited) {
        if (curr == target) return level; // Target vertex reached at current depth
        visited[curr] = true; // Mark current vertex as visited
        
        for (int neighbor : adj[curr]) {
            if (!visited[neighbor]) {
                int ans = dfs(neighbor, target, level + 1, adj, visited);
                if (ans != -1) return ans; // Return level immediately once target is found
            }
        }
        
        return -1; // Target vertex not found along this path
    }

    int nodeLevel(vector<vector<int>>& adj, int x) {
        // code here
        int V = adj.size(); // Total number of vertices
        vector<bool> visited(V, false); // Track visited vertices
        return dfs(0, x, 0, adj, visited); // Begin DFS from vertex 0 at level 0
    }
};

/*
*
* Dry Run
*
* Input: adj = [[1, 2], [0, 3], [0, 4], [1], [2]], x = 4
* V = 5, visited = [false, false, false, false, false]
* Call dfs(0, 4, 0) -> 0 != 4, visited[0] = true
*   Neighbor 1 unvisited -> call dfs(1, 4, 1) -> 1 != 4, visited[1] = true
*     Neighbor 0 already visited
*     Neighbor 3 unvisited -> call dfs(3, 4, 2) -> 3 != 4, visited[3] = true
*       Neighbor 1 already visited -> returns -1
*     dfs(1, 4, 1) finishes neighbors -> returns -1
*   Neighbor 2 unvisited -> call dfs(2, 4, 1) -> 2 != 4, visited[2] = true
*     Neighbor 0 already visited
*     Neighbor 4 unvisited -> call dfs(4, 4, 2) -> 4 == 4 -> returns 2
*   dfs(2, 4, 1) receives 2 -> returns 2
* dfs(0, 4, 0) receives 2 -> returns 2
* Output: 2
*
*/
```

---

### Approach 2: Breadth-First Search (BFS) — Level-Order Traversal (Expected Optimal)

**Breadth-First Search (BFS)** naturally explores a graph outward in concentric layers (levels) starting from source vertex `0`. All vertices at distance `0` are processed first, followed by all vertices at distance `1`, distance `2`, and so on. The moment vertex `x` is popped from the queue, the current `level` counter is guaranteed to be the minimum number of edges from `0` to `x`.

```cpp
// Intuition: BFS explores vertices layer by layer in increasing order of edge distance from vertex 0, guaranteeing the shortest path (exact level) when vertex x is first reached.
// Approach: Push vertex 0 into a queue, mark it visited, and process nodes level-by-level using the current queue size; return the current level if x is dequeued, or return -1 if the queue empties without finding x.
// Time Complexity: O(V + E) - Each vertex is enqueued and dequeued at most once, and each edge is examined at most twice.
// Space Complexity: O(V) - Uses O(V) auxiliary space for the visited array and the BFS queue.

class Solution {
  public:
    int nodeLevel(vector<vector<int>>& adj, int x) {
        // code here
        int V = adj.size(); // Total number of vertices
        if (x == 0) return 0; // Source vertex 0 is always at level 0
        
        vector<bool> visited(V, false); // Track visited vertices to avoid cycles/revisits
        queue<int> q; // Queue for level-order BFS traversal
        
        q.push(0); // Start BFS from vertex 0
        visited[0] = true;
        int level = 0; // Tracks current edge distance from vertex 0
        
        while (!q.empty()) {
            int size = q.size(); // Number of vertices at the current level
            
            while (size--) {
                int curr = q.front();
                q.pop();
                
                if (curr == x) return level; // Target vertex x found at current level
                
                for (int neighbor : adj[curr]) {
                    if (!visited[neighbor]) {
                        visited[neighbor] = true; // Mark neighbor visited upon enqueuing
                        q.push(neighbor); // Add neighbor to next level
                    }
                }
            }
            level++; // Increment level after finishing all nodes at current depth
        }
        
        return -1; // Vertex x is unreachable from vertex 0
    }
};

/*
*
* Dry Run
*
* Input: adj = [[1, 2], [0, 3], [0, 4], [1], [2]], x = 4
* V = 5, x != 0
* Initialize visited = [true, false, false, false, false], q = [0], level = 0
*
* Iteration 1 (level = 0, size = 1):
*   Pop curr = 0 (0 != 4)
*   Check neighbors of 0 -> 1 is unvisited (visited[1] = true, push 1), 2 is unvisited (visited[2] = true, push 2)
*   q becomes [1, 2], level increments to 1
*
* Iteration 2 (level = 1, size = 2):
*   Pop curr = 1 (1 != 4) -> neighbor 0 visited, neighbor 3 unvisited (visited[3] = true, push 3)
*   Pop curr = 2 (2 != 4) -> neighbor 0 visited, neighbor 4 unvisited (visited[4] = true, push 4)
*   q becomes [3, 4], level increments to 2
*
* Iteration 3 (level = 2, size = 2):
*   Pop curr = 3 (3 != 4) -> neighbor 1 already visited
*   Pop curr = 4 (4 == 4) -> target matched, immediately return level = 2
*
* Output: 2
*
*/
```

---

## 🔑 Key Insights

- **Why BFS is Preferred Over DFS:** Although the problem states the graph is acyclic (making DFS mathematically valid here), BFS is the canonical algorithm for unweighted shortest-path / level queries. It avoids `O(V)` recursion stack overhead for `V = 10^5` and works seamlessly even if the graph were to contain cycles.
- **Mark Visited Upon Enqueuing:** Setting `visited[neighbor] = true` right when pushing `neighbor` into the queue (rather than when popping) ensures each vertex is enqueued **at most once**, keeping queue size strictly bounded by `O(V)`.
- **Early Termination:** Returning `level` immediately when `curr == x` avoids unnecessary exploration of deeper levels once the target vertex has been found.

---

## 🚀 Further Exploration

- [BFS of Graph](https://www.geeksforgeeks.org/problems/bfs-traversal-of-graph/1) — Practice standard breadth-first graph traversal on GeeksforGeeks.
- [Shortest Path in Undirected Graph](https://www.geeksforgeeks.org/problems/shortest-path-in-undirected-graph-having-unit-distance/1) — Extend level-based BFS to find shortest distances from a source to **all** vertices in a general unweighted graph.
- [Detect Cycle in an Undirected Graph](https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1) — Learn how BFS/DFS detects whether an undirected graph is acyclic.
- [Rotten Oranges](https://www.geeksforgeeks.org/problems/rotten-oranges2536/1) — Apply multi-source level-by-level BFS on a 2D grid.

---

## 📚 References

- [GeeksforGeeks Problem: Level of Node](https://www.geeksforgeeks.org/problems/level-of-nodes-1587115620/1)
- [GeeksforGeeks Article: Level of Each Node in a Tree from Source Node](https://www.geeksforgeeks.org/level-node-tree-source-node-using-bfs/)

---

## 👨‍💻 Author

- [imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

`Graph` `BFS` `DFS` `Shortest Path` `Tree` `C++` `GeeksforGeeks`