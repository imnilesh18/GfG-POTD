# 🟧 Count Paths Between Two Vertices

<div align="center">

[![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-298D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white)](https://www.geeksforgeeks.org/problems/possible-paths-between-2-vertices-1587115620/1)
[![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)](https://www.geeksforgeeks.org/problems/possible-paths-between-2-vertices-1587115620/1)
[![Accuracy](https://img.shields.io/badge/Accuracy-56.57%25-blue?style=for-the-badge)](https://www.geeksforgeeks.org/problems/possible-paths-between-2-vertices-1587115620/1)
[![Points](https://img.shields.io/badge/Points-4-brightgreen?style=for-the-badge)](https://www.geeksforgeeks.org/problems/possible-paths-between-2-vertices-1587115620/1)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

</div>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 📋 Problem Statement

Given a **Directed Acyclic Graph (DAG)** with `V` vertices numbered from `0` to `V - 1`, represented by an adjacency list `adj[][]`, where `adj[i]` contains all vertices reachable from vertex `i` through a directed edge.

You are also given two vertices `u` and `v`. Your task is to count the **total number of distinct paths** from vertex `u` to vertex `v`. If no path exists between vertex `u` and vertex `v`, return `0`.

> **Note:** Since the number of distinct paths can be very large, return the answer modulo $10^9 + 7$.

---

## 🧪 Examples

### Example 1

```text
Input: adj[][] = [[1, 2, 4], [3, 4], [4], [2], []], u = 0, v = 4
Output: 4
Explanation:
There are 4 distinct paths from 0 to 4:
1. 0 -> 4
2. 0 -> 1 -> 4
3. 0 -> 2 -> 4
4. 0 -> 1 -> 3 -> 2 -> 4
```

### Example 2

```text
Input: adj[][] = [[1, 3], [2, 3], [3], []], u = 0, v = 3
Output: 3
Explanation:
There are 3 distinct paths from 0 to 3:
1. 0 -> 3
2. 0 -> 1 -> 3
3. 0 -> 1 -> 2 -> 3
```

<details>
<summary><b>📖 Example Breakdown (Example 1 Walkthrough)</b></summary>

Given `adj = [[1, 2, 4], [3, 4], [4], [2], []]`, source `u = 0`, and destination `v = 4`:

1. **Directed Edges:**
   - `0 -> 1`, `0 -> 2`, `0 -> 4`
   - `1 -> 3`, `1 -> 4`
   - `2 -> 4`
   - `3 -> 2`
   - `4 -> (none)`

2. **Bottom-Up Path Counting towards `v = 4`:**
   - **From `4`:** Already at destination $\rightarrow$ `1` path.
   - **From `2`:** Only outgoing edge goes to `4` $\rightarrow$ `paths[2] = paths[4] = 1` (`2 -> 4`).
   - **From `3`:** Only outgoing edge goes to `2` $\rightarrow$ `paths[3] = paths[2] = 1` (`3 -> 2 -> 4`).
   - **From `1`:** Outgoing edges go to `3` and `4` $\rightarrow$ `paths[1] = paths[3] + paths[4] = 1 + 1 = 2` (`1 -> 3 -> 2 -> 4` and `1 -> 4`).
   - **From `0`:** Outgoing edges go to `1`, `2`, and `4` $\rightarrow$ `paths[0] = paths[1] + paths[2] + paths[4] = 2 + 1 + 1 = 4`.

3. **Result:** `4` distinct paths exist from `0` to `4`.

</details>

---

## 🔒 Constraints & Expected Complexities

> - $2 \le \text{adj.size()} \le 5 \times 10^4$
> - $0 \le \text{adj}[i][j], u, v < \text{adj.size()}$
> - $u \ne v$
> - **Expected Time Complexity:** $\mathcal{O}(V + E)$
> - **Expected Auxiliary Space:** $\mathcal{O}(V + E)$

---

## 💡 Solution Approaches

### 1️⃣ Approach 1: Plain Recursive DFS (Brute Force)

**Intuition:**  
Because the input is a Directed Acyclic Graph (DAG), any traversal starting from `u` cannot enter an infinite loop. We can recursively explore every outgoing edge from the current node until we either hit the target vertex `v` (contributing `1` path) or reach a dead end (contributing `0` paths). However, shared intermediate vertices get recomputed multiple times, causing Time Limit Exceeded (TLE) on large graphs.

```cpp
// Intuition: Recursively explore every directed path starting at u until reaching v, summing valid paths.
// Approach: Start DFS from u. If current node equals v, return 1. Otherwise, recursively sum paths from all neighbors modulo 1e9 + 7.
// Time Complexity: O(2^V) in the worst-case dense DAG due to overlapping subproblems being recomputed repeatedly.
// Space Complexity: O(V) for the recursion call stack in the longest possible path.

class Solution {
  private:
    const int MOD = 1e9 + 7;

    int dfs(int curr, int target, vector<vector<int>> &adj) {
        // Base case: reached destination vertex
        if (curr == target) return 1;

        long long paths = 0;
        // Explore all outgoing neighbors
        for (int next : adj[curr]) {
            paths = (paths + dfs(next, target, adj)) % MOD;
        }
        return (int)paths;
    }

  public:
    int countPaths(vector<vector<int>> &adj, int u, int v) {
        return dfs(u, v, adj);
    }
};

/*
 *
 * Dry Run
 *
 * Input: adj = [[1, 3], [2, 3], [3], []], u = 0, v = 3
 *
 * dfs(0, 3) calls dfs(1, 3) and dfs(3, 3)
 *   dfs(1, 3) calls dfs(2, 3) and dfs(3, 3)
 *     dfs(2, 3) calls dfs(3, 3) -> returns 1
 *     dfs(2, 3) returns 1
 *     dfs(3, 3) -> returns 1
 *   dfs(1, 3) returns 1 + 1 = 2
 *   dfs(3, 3) -> returns 1
 * dfs(0, 3) returns 2 + 1 = 3
 *
 * Output: 3
 *
 */
```

---

### 2️⃣ Approach 2: DFS with Memoization / Top-Down DP (Optimal)

**Intuition:**  
The number of distinct paths from any intermediate vertex `node` to the destination `v` depends solely on `node` itself—not on how we arrived at `node`. By caching the computed path count for each vertex in a `dp` array, every vertex and edge is processed at most once, reducing time complexity to linear $\mathcal{O}(V + E)$.

```cpp
// Intuition: The number of paths from any vertex x to v is fixed regardless of the prefix path taken to reach x.
// Approach: Use top-down DP (memoized DFS) with a dp array initialized to -1. Return cached results when revisiting any vertex.
// Time Complexity: O(V + E), since each vertex and outgoing edge is evaluated at most once.
// Space Complexity: O(V), for the memoization table and maximum recursion stack depth.

class Solution {
  private:
    const int MOD = 1e9 + 7;

    int dfs(int curr, int target, vector<vector<int>> &adj, vector<int> &dp) {
        // Base case: destination reached, counts as 1 valid path
        if (curr == target) return 1;

        // Return cached result if already computed
        if (dp[curr] != -1) return dp[curr];

        long long ways = 0;
        // Sum distinct paths through all reachable neighbors
        for (int next : adj[curr]) {
            ways = (ways + dfs(next, target, adj, dp)) % MOD;
        }

        // Memoize and return total paths from curr to target
        return dp[curr] = (int)ways;
    }

  public:
    int countPaths(vector<vector<int>> &adj, int u, int v) {
        int V = adj.size();
        // Initialize DP table with -1 representing unvisited states
        vector<int> dp(V, -1);
        return dfs(u, v, adj, dp);
    }
};

/*
 *
 * Dry Run
 *
 * Input: adj = [[1, 2, 4], [3, 4], [4], [2], []], u = 0, v = 4
 * Initial: dp = [-1, -1, -1, -1, -1]
 *
 * dfs(0, 4):
 *   visits 1 -> dfs(1, 4):
 *     visits 3 -> dfs(3, 4):
 *       visits 2 -> dfs(2, 4):
 *         visits 4 -> base case returns 1
 *         dp[2] = 1, returns 1
 *       dp[3] = 1, returns 1
 *     visits 4 -> base case returns 1
 *     dp[1] = 1 + 1 = 2, returns 2
 *   visits 2 -> dp[2] != -1, returns cached 1
 *   visits 4 -> base case returns 1
 *   dp[0] = 2 + 1 + 1 = 4, returns 4
 *
 * Output: 4
 *
 */
```

---

## 🔑 Key Insights

- **Why No `visited` Array Is Needed:** Unlike general directed graphs, a **DAG** contains no cycles. Every directed edge moves strictly forward in topological order, guaranteeing termination without cycle-detection states (`visiting` / `visited`).
- **Overlapping Subproblems:** In Example 1, vertex `2` is reached both directly (`0 -> 2`) and indirectly (`0 -> 1 -> 3 -> 2`). Memoizing `dp[2] = 1` prevents redundant traversal of `2`'s subgraph.
- **Overflow Safety:** Because path counts grow exponentially with graph depth, taking `(ways + ...) % 1000000007` at every step ensures integer overflow never occurs.
- **Alternative Bottom-Up Option:** You can also compute a **Topological Sort** (using Kahn's Algorithm) and propagate `ways[next] = (ways[next] + ways[curr]) % MOD` forward from `u` to `v` in $\mathcal{O}(V + E)$ time without recursion overhead.

---

## 🚀 Further Exploration

- [All Paths From Source to Target (Print All Paths)](https://www.geeksforgeeks.org/problems/find-all-possible-paths-from-top-to-bottom/1)
- [Number of Ways to Arrive at Destination (Shortest Paths Count)](https://www.geeksforgeeks.org/problems/number-of-ways-to-arrive-at-destination/1)
- [Topological Sort in a DAG](https://www.geeksforgeeks.org/problems/topological-sort/1)
- [Longest Path in a Directed Acyclic Graph](https://www.geeksforgeeks.org/problems/longest-path-in-a-directed-acyclic-graph/1)

---

## 📚 References

- **Original Problem:** [Count Paths Between Two Vertices — GeeksforGeeks](https://www.geeksforgeeks.org/problems/possible-paths-between-2-vertices-1587115620/1)
- **Concepts:** Depth-First Search (DFS), Directed Acyclic Graphs (DAG), Dynamic Programming (Memoization)

---

## 👨‍💻 Author

- **GitHub:** [imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

![DFS](https://img.shields.io/badge/DFS-blue?style=flat-square)
![Graph](https://img.shields.io/badge/Graph-green?style=flat-square)
![Dynamic Programming](https://img.shields.io/badge/Dynamic%20Programming-purple?style=flat-square)
![DAG](https://img.shields.io/badge/DAG-orange?style=flat-square)
![Memoization](https://img.shields.io/badge/Memoization-teal?style=flat-square)
![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-298D46?style=flat-square&logo=geeksforgeeks&logoColor=white)