# 🔴 Longest Cycle in Special Graph

<p align="center">
  <a href="https://www.geeksforgeeks.org/problems/length-of-longest-cycle-in-a-graph/1">
    <img src="https://img.shields.io/badge/GeeksforGeeks-298D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white" alt="GeeksforGeeks" />
  </a>
  <img src="https://img.shields.io/badge/Difficulty-Hard-red?style=for-the-badge" alt="Difficulty: Hard" />
  <img src="https://img.shields.io/badge/Accuracy-60.34%25-blue?style=for-the-badge" alt="Accuracy: 60.34%" />
  <img src="https://img.shields.io/badge/Points-8-orange?style=for-the-badge" alt="Points: 8" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License: MIT" />
</p>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

<div align="center">

```text
   2 ──▶ 4
         │
         ▼
   0 ──▶ 5 ──▶ 6 ──▶ 3 ──▶ 1
   ▲                       │
   └───────────────────────┘
     Longest Cycle Length = 5
```

</div>

---

## 📋 Problem Statement

Given a directed **special graph** where each vertex has **at most one outgoing edge**, find the length of the **longest cycle** in the graph. The graph is represented as an adjacency list `adj[][]`.

Return `-1` if the graph contains no cycle.

- **Company Tags:** `Google` · `JUSPAY` · `Amazon`
- **Topic Tags:** `Graph` · `DFS` · `BFS`

---

## 💡 Examples

### Example 1

```text
Input:  adj[][] = [[5], [0], [4], [1], [6], [6], [3]]
Output: 5
Explanation: The longest cycle in the graph is: 0 -> 5 -> 6 -> 3 -> 1 -> 0.
The cycle contains 5 distinct vertices, so its length is 5.
```

### Example 2

```text
Input:  adj[][] = [[1], [2], [3], [0], [1], [4], [2], [6]]
Output: 4
Explanation: The longest cycle in the graph is: 0 -> 1 -> 2 -> 3 -> 0.
Therefore, the longest cycle has length 4.
```

<details>
<summary><b>📖 Example Breakdown (Example 1 Walkthrough)</b></summary>

1. **Graph Edges (`u -> v`):**
   - `0 -> 5`
   - `1 -> 0`
   - `2 -> 4`
   - `3 -> 1`
   - `4 -> 6`
   - `5 -> 6`
   - `6 -> 3`
2. **Traversal from Vertex `0`:**
   - Path traced: `0 -> 5 -> 6 -> 3 -> 1 -> 0`.
   - Vertex `0` is encountered again after visiting `5` distinct vertices (`0, 5, 6, 3, 1`).
   - Cycle length recorded = `5`.
3. **Traversal from Vertex `2`:**
   - Path traced: `2 -> 4 -> 6`.
   - Vertex `6` was already visited during the previous traversal (`0`'s component), so `2 -> 4 -> 6` is merely a tail leading into an already-evaluated cycle. No new cycle is formed.
4. **Final Result:** Maximum cycle length across all components is **`5`**.

</details>

---

## 🔒 Constraints

> - $1 \le \text{adj.size()} \le 10^4$
> - $0 \le \text{adj}[i][j] < \text{adj.size()}$
> - Each vertex has **at most one** outgoing edge.
> - **Expected Time Complexity:** $\mathcal{O}(V)$
> - **Expected Auxiliary Space:** $\mathcal{O}(V)$

---

## 🛠️ Solution Approaches

### 1. Brute Force Approach (Cycle Detection from Every Node)

- **Summary:** Start a fresh traversal from every vertex `i` (`0` to `V - 1`), recording the step distance at each visited node along the current walk. If a node already seen in the current walk is reached again, compute the cycle length as `currentStep - step[node]`. While simple, nodes along long chains get re-traversed multiple times.

```cpp
// Intuition: Since each node has at most one outgoing edge, following edges from any start node produces a single deterministic path that either terminates or enters a cycle.
// Approach: Iterate through each vertex as a starting point, track step distances in a fresh array for that walk, and update the maximum cycle length whenever a node in the current walk is revisited.
// Time Complexity: O(V^2) in the worst case (e.g., a long chain where each start node traverses up to V vertices).
// Space Complexity: O(V) to maintain the step distance array for each traversal.

class Solution {
  public:
    int longestCycle(vector<vector<int>>& adj) {
        int n = adj.size();
        int maxLen = -1; // Default to -1 if no cycle exists

        // Try starting a walk from every vertex
        for (int i = 0; i < n; i++) {
            vector<int> step(n, -1); // Tracks distance from start node i
            int curr = i;
            int dist = 0;

            // Follow unique outgoing edges until dead-end or cycle
            while (curr != -1 && step[curr] == -1) {
                step[curr] = dist++;
                curr = adj[curr].empty() ? -1 : adj[curr][0];
            }

            // If we stopped at an already-visited node, compute cycle length
            if (curr != -1) {
                maxLen = max(maxLen, dist - step[curr]);
            }
        }

        return maxLen;
    }
};

/*
*
* Dry Run
* Input: adj = [[1], [2], [3], [0], [1], [4], [2], [6]]
* i = 0: walk 0(0) -> 1(1) -> 2(2) -> 3(3) -> 0(already at step 0), dist = 4 -> cycle = 4 - 0 = 4, maxLen = 4
* i = 1: walk 1(0) -> 2(1) -> 3(2) -> 0(3) -> 1(already at step 0), dist = 4 -> cycle = 4 - 0 = 4
* i = 4: walk 4(0) -> 1(1) -> 2(2) -> 3(3) -> 0(4) -> 1(already at step 1), dist = 5 -> cycle = 5 - 1 = 4
* i = 7: walk 7(0) -> 6(1) -> 2(2) -> 3(3) -> 0(4) -> 1(5) -> 2(already at step 2), dist = 6 -> cycle = 6 - 2 = 4
* Final Output: 4
*
*/
```

---

### 2. Optimal Approach (Single-Pass Traversal with Visit Timestamps)

- **Summary:** Because every vertex has at most one outgoing edge, a vertex can belong to **at most one cycle**. Once a vertex has been explored in any traversal, it never needs to be visited again. By using a global `timer` and recording `visTime[u]` when visiting `u`, we can distinguish a cycle in the **current** traversal (`visTime[curr] >= startTime`) from a path merging into a **previously** explored component (`visTime[curr] < startTime`).

```cpp
// Intuition: Because each vertex has at most one outgoing edge, every connected component contains at most one cycle, so no vertex ever needs to be visited more than once.
// Approach: Maintain a global timer and visit timestamp array; for each unvisited vertex, follow its outgoing path and if a node visited in the current traversal (visTime[curr] >= startTime) is reached, calculate cycle length as timer - visTime[curr].
// Time Complexity: O(V) since each vertex is visited and processed at most once across the entire loop.
// Space Complexity: O(V) for the visit timestamp array of size V.

class Solution {
  public:
    int longestCycle(vector<vector<int>>& adj) {
        int n = adj.size();
        vector<int> visTime(n, 0); // 0 means unvisited; >0 stores discovery timestamp
        int timer = 1;
        int maxLen = -1;

        for (int i = 0; i < n; i++) {
            // Skip vertices already processed in earlier traversals
            if (visTime[i] != 0) continue;

            int startTime = timer; // Marks the beginning timestamp of current path
            int curr = i;

            // Traverse along unique outgoing edges while unvisited
            while (curr != -1 && visTime[curr] == 0) {
                visTime[curr] = timer++;
                curr = adj[curr].empty() ? -1 : adj[curr][0];
            }

            // Cycle exists only if curr was first visited in the current traversal
            if (curr != -1 && visTime[curr] >= startTime) {
                maxLen = max(maxLen, timer - visTime[curr]);
            }
        }

        return maxLen;
    }
};

/*
*
* Dry Run
* Input: adj = [[5], [0], [4], [1], [6], [6], [3]]
* Initial: visTime = [0, 0, 0, 0, 0, 0, 0], timer = 1, maxLen = -1
* i = 0: startTime = 1
*   curr = 0 -> visTime[0] = 1, timer = 2, next = 5
*   curr = 5 -> visTime[5] = 2, timer = 3, next = 6
*   curr = 6 -> visTime[6] = 3, timer = 4, next = 3
*   curr = 3 -> visTime[3] = 4, timer = 5, next = 1
*   curr = 1 -> visTime[1] = 5, timer = 6, next = 0
*   Loop stops at curr = 0 (visTime[0] = 1 >= startTime 1) -> maxLen = max(-1, 6 - 1) = 5
* i = 1: visTime[1] != 0 -> skip
* i = 2: startTime = 6
*   curr = 2 -> visTime[2] = 6, timer = 7, next = 4
*   curr = 4 -> visTime[4] = 7, timer = 8, next = 6
*   Loop stops at curr = 6 (visTime[6] = 3 < startTime 6) -> merges into old component, no new cycle
* i = 3..6: all visTime[i] != 0 -> skip
* Final Output: 5
*
*/
```

---

## 🔑 Key Insights

- **Functional Graph Property:** A directed graph where every vertex has out-degree $\le 1$ is called a **functional graph**. Every weakly connected component consists of at most one directed cycle with directed trees (tails) pointing into the cycle.
- **No Overlapping Cycles:** Because no vertex can branch out into two different outgoing edges, two cycles can never share a vertex. This guarantees that visiting every vertex once is sufficient to find all cycles.
- **Handling "Rho" ($\rho$) Shapes:** A walk starting on a tail enters a cycle (forming a $\rho$ shape). Using `startTime` ensures that when a later walk merges into an already-visited node (`visTime[curr] < startTime`), it stops immediately in $\mathcal{O}(1)$ without falsely counting a cycle or re-walking the cycle.

---

## 🚀 Further Exploration

- [Longest Cycle in a Graph (LeetCode 2360)](https://leetcode.com/problems/longest-cycle-in-a-graph/) — Direct counterpart using a `edges[]` array representation.
- [Detect Cycle in a Directed Graph (GeeksforGeeks)](https://www.geeksforgeeks.org/problems/detect-cycle-in-a-directed-graph/1) — General cycle detection using DFS recursion stack or Kahn's Algorithm (BFS).
- [Find Eventual Safe States (GeeksforGeeks)](https://www.geeksforgeeks.org/problems/eventual-safe-states/1) — Identifying vertices that do not lead to any cycle in a directed graph.

---

## 📚 References

- **GeeksforGeeks Problem:** [Longest Cycle in Special Graph](https://www.geeksforgeeks.org/problems/length-of-longest-cycle-in-a-graph/1)
- **Graph Theory Concept:** [Functional Graphs & Cycle Detection](https://usaco.guide/silver/func-graphs)

---

## 👨‍💻 Author

- **GitHub:** [imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

<p>
  <img src="https://img.shields.io/badge/Graph-2E8B57?style=flat-square" alt="Graph" />
  <img src="https://img.shields.io/badge/DFS-4682B4?style=flat-square" alt="DFS" />
  <img src="https://img.shields.io/badge/BFS-6A5ACD?style=flat-square" alt="BFS" />
  <img src="https://img.shields.io/badge/Cycle_Detection-D2691E?style=flat-square" alt="Cycle Detection" />
  <img src="https://img.shields.io/badge/Functional_Graph-8B0000?style=flat-square" alt="Functional Graph" />
  <img src="https://img.shields.io/badge/Google-4285F4?style=flat-square&logo=google&logoColor=white" alt="Google" />
  <img src="https://img.shields.io/badge/Amazon-FF9900?style=flat-square&logo=amazon&logoColor=black" alt="Amazon" />
  <img src="https://img.shields.io/badge/JUSPAY-0052CC?style=flat-square" alt="JUSPAY" />
</p>