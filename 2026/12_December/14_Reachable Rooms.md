# 🔴 Reachable Rooms

<div align="center">

[![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-298D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white)](https://www.geeksforgeeks.org/problems/kill-captain-america0228/1)
![Difficulty](https://img.shields.io/badge/Difficulty-Hard-red?style=for-the-badge)
![Accuracy](https://img.shields.io/badge/Accuracy-50.07%25-blue?style=for-the-badge)
![Points](https://img.shields.io/badge/Points-8-orange?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

</div>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

<div align="center">

```text
  [1] ──▶ [2] ──▶ ( [3] ⇄ [4] ) ◀── [5]
                   ▲         ▲
                   └─────────┘
         Unique Sink SCC = {3, 4} → Answer: 2
```

</div>

---

## 📋 Problem Statement

Given a directed graph with `n` rooms (numbered `1` to `n`) and unidirectional gates represented by a 2D array `gates[][]`, where each gate `[u, v]` connects room `u` to room `v`, find the total number of rooms that are **reachable from all other rooms**.

A room `v` is considered reachable from another room `u` if there exists a direct gate `u -> v` or a directed path consisting of one or more gates connecting `u` to `v`.

Return the total number of rooms that can be reached from every other room.

---

## 🧪 Examples

### Example 1

```text
Input: n = 5, gates[][] = [[1, 2], [2, 3], [3, 4], [4, 3], [5, 4]]
Output: 2
Explanation: Vertices 3 and 4 are reachable from all rooms.
Rooms 3 and 4 form a cycle, so each of them is reachable from the other.
Also, rooms 1, 2, and 5 can reach this group of rooms.
```

### Example 2

```text
Input: n = 2, gates[][] = [[1, 2]]
Output: 1
Explanation: There is a directed gate from room 1 to room 2. Therefore, room 2 is
reachable from every other room, whereas room 1 is not reachable from room 2.
Hence, the answer is 1.
```

<details>
<summary><b>📖 Example Breakdown (Walkthrough of Example 1)</b></summary>

1. **Graph Construction (`n = 5`):**
   - `1 -> 2`
   - `2 -> 3`
   - `3 -> 4`
   - `4 -> 3`
   - `5 -> 4`
2. **Identify Strongly Connected Components (SCCs):**
   - Rooms `3` and `4` mutually reach each other (`3 -> 4 -> 3`), forming a single SCC `{3, 4}` of size `2`.
   - Rooms `1`, `2`, and `5` are individual SCCs of size `1` each: `{1}`, `{2}`, `{5}`.
3. **Condense into a Directed Acyclic Graph (DAG):**
   - `{1} -> {2} -> {3, 4}`
   - `{5} -> {3, 4}`
4. **Analyze Sink SCCs (`out-degree == 0`):**
   - `{1}` has `out-degree = 1`
   - `{2}` has `out-degree = 1`
   - `{5}` has `out-degree = 1`
   - `{3, 4}` has `out-degree = 0` (the **only** sink SCC)
5. **Final Result:**
   - Since `{3, 4}` is the **unique** sink in the condensed finite DAG, every path starting from any room eventually terminates inside `{3, 4}`. Thus, all `2` rooms in `{3, 4}` are reachable from every other room.

</details>

---

## 🔒 Constraints & Expected Complexities

> - $2 \le n \le 2 \times 10^4$
> - $1 \le \text{gates.size()} \le 2 \times 10^5$
> - $1 \le \text{gates}[i][j] \le n$
> - $\text{gates}[i].\text{size()} = 2$

| Metric | Expected Complexity |
| :--- | :--- |
| **Time Complexity** | $\mathcal{O}(n + m)$ |
| **Auxiliary Space** | $\mathcal{O}(n + m)$ |

*(where $n$ is the number of rooms and $m$ is the number of gates)*

---

## 💡 Solution Approaches

### 1. Brute-Force Approach (BFS on Reversed Graph for Every Room)

#### Intuition
A target room `t` is reachable from every other room in the original graph if and only if, after reversing the direction of every gate, starting a traversal from `t` reaches all `n` rooms. We can test every room `1..n` individually using BFS on the reversed graph.

#### C++ Implementation

```cpp
// Intuition: A room is reachable from every other room in the original graph if and only if starting from that room in the reversed graph allows us to visit all n rooms.
// Approach:
// 1. Construct the reversed adjacency list (revAdj) by flipping every directed gate u -> v into v -> u.
// 2. Iterate through each room from 1 to n as a candidate target room.
// 3. Perform a BFS traversal starting from the candidate room on revAdj to count how many rooms can reach it.
// 4. If the visited count equals n, increment the answer counter.
// 5. Return the total count of valid target rooms.
// Time Complexity: O(n * (n + m)) since we run a full BFS traversal across n rooms and m gates for each of the n candidate rooms.
// Space Complexity: O(n + m) to store the reversed adjacency list, visited array, and BFS queue.

class Solution {
  public:
    int reachableRooms(int n, vector<vector<int>>& gates) {
        vector<vector<int>> revAdj(n + 1);

        // Reverse all directed gates: u -> v becomes v -> u
        for (auto& g : gates) {
            revAdj[g[1]].push_back(g[0]);
        }

        int reachableCount = 0;

        // Check each room as a potential destination reachable from all rooms
        for (int target = 1; target <= n; target++) {
            vector<bool> vis(n + 1, false);
            queue<int> q;

            vis[target] = true;
            q.push(target);
            int visitedRooms = 0;

            // BFS on reversed graph to count rooms that can reach target
            while (!q.empty()) {
                int curr = q.front();
                q.pop();
                visitedRooms++;

                for (int prevRoom : revAdj[curr]) {
                    if (!vis[prevRoom]) {
                        vis[prevRoom] = true;
                        q.push(prevRoom);
                    }
                }
            }

            // Target is reachable from all rooms if all n rooms were visited
            if (visitedRooms == n) {
                reachableCount++;
            }
        }

        return reachableCount;
    }
};

/*
*
* Dry Run
*
* Input: n = 5, gates = [[1, 2], [2, 3], [3, 4], [4, 3], [5, 4]]
* Reversed Graph revAdj:
* 1 -> []
* 2 -> [1]
* 3 -> [2, 4]
* 4 -> [3, 5]
* 5 -> []
* target = 1: BFS visits {1}, visitedRooms = 1 != 5
* target = 2: BFS visits {2, 1}, visitedRooms = 2 != 5
* target = 3: BFS visits {3, 2, 4, 1, 5}, visitedRooms = 5 == 5 -> reachableCount = 1
* target = 4: BFS visits {4, 3, 5, 2, 1}, visitedRooms = 5 == 5 -> reachableCount = 2
* target = 5: BFS visits {5}, visitedRooms = 1 != 5
* Output: 2
*
*/
```

---

### 2. Optimized Approach (Kosaraju's Strongly Connected Components & Sink SCC)

#### Intuition
All rooms inside a Strongly Connected Component (SCC) can mutually reach one another. When we contract every SCC into a single super-node, the directed graph becomes a **Directed Acyclic Graph (DAG)**. In a finite DAG, every path eventually ends at a **sink SCC** (an SCC with `out-degree == 0`). If there is **uniquely one** sink SCC, every room in the graph can reach it; if there are two or more sink SCCs, they cannot reach each other, so the answer is `0`.

#### C++ Implementation

```cpp
// Intuition: Rooms in a cycle can all reach one another (forming a Strongly Connected Component). When we compress every SCC into a single node, the graph becomes a DAG, and a room is reachable from all other rooms if and only if its SCC is the unique sink (zero outgoing edges) of that DAG.
// Approach:
// 1. Build the directed adjacency list (adj) and reversed graph (revAdj) for all n rooms.
// 2. Run DFS on adj to record vertices in a stack ordered by their finishing times.
// 3. Pop vertices from the stack and run DFS on revAdj to group nodes into SCCs and record each SCC's size.
// 4. Compute the out-degree of every SCC in the condensed DAG using the original gates.
// 5. Count SCCs with out-degree 0; if exactly one sink SCC exists, return its size, otherwise return 0.
// Time Complexity: O(n + m) where n is the number of rooms and m is the number of gates, as Kosaraju's two DFS passes and edge scan each visit every vertex and edge once.
// Space Complexity: O(n + m) for storing the forward graph, reversed graph, visited array, recursion stack, and SCC metadata.

class Solution {
  private:
    // First DFS pass to push nodes onto stack by finishing time
    void dfs1(int u, vector<vector<int>>& adj, vector<bool>& vis, stack<int>& st) {
        vis[u] = true;
        for (int v : adj[u]) {
            if (!vis[v]) {
                dfs1(v, adj, vis, st);
            }
        }
        st.push(u);
    }

    // Second DFS pass on reversed graph to assign SCC IDs and count size
    void dfs2(int u, int id, vector<vector<int>>& revAdj, vector<int>& compId, int& size) {
        compId[u] = id;
        size++;
        for (int v : revAdj[u]) {
            if (compId[v] == -1) {
                dfs2(v, id, revAdj, compId, size);
            }
        }
    }

  public:
    int reachableRooms(int n, vector<vector<int>>& gates) {
        vector<vector<int>> adj(n + 1), revAdj(n + 1);

        // Build forward and reversed adjacency lists
        for (auto& g : gates) {
            adj[g[0]].push_back(g[1]);
            revAdj[g[1]].push_back(g[0]);
        }

        // Order all rooms by DFS finishing times
        vector<bool> vis(n + 1, false);
        stack<int> st;
        for (int i = 1; i <= n; i++) {
            if (!vis[i]) {
                dfs1(i, adj, vis, st);
            }
        }

        // Discover all Strongly Connected Components (SCCs)
        vector<int> compId(n + 1, -1);
        vector<int> compSize;
        int sccCount = 0;

        while (!st.empty()) {
            int u = st.top();
            st.pop();
            if (compId[u] == -1) {
                int size = 0;
                dfs2(u, sccCount, revAdj, compId, size);
                compSize.push_back(size);
                sccCount++;
            }
        }

        // Calculate out-degree for each SCC in the condensed DAG
        vector<int> outDegree(sccCount, 0);
        for (auto& g : gates) {
            int uComp = compId[g[0]];
            int vComp = compId[g[1]];
            if (uComp != vComp) {
                outDegree[uComp]++;
            }
        }

        // Find if there is a unique sink SCC (out-degree == 0)
        int sinkCount = 0;
        int ans = 0;
        for (int i = 0; i < sccCount; i++) {
            if (outDegree[i] == 0) {
                sinkCount++;
                ans = compSize[i];
            }
        }

        // Only a unique sink SCC can be reached from all other rooms
        return (sinkCount == 1) ? ans : 0;
    }
};

/*
*
* Dry Run
*
* Input: n = 5, gates = [[1, 2], [2, 3], [3, 4], [4, 3], [5, 4]]
* Pass 1 (dfs1 finishing order pushed to stack):
* Start at 1 -> visits 2 -> visits 3 -> visits 4 -> pushes 4, 3, 2, 1
* Start at 5 -> 4 already visited -> pushes 5
* Stack st (top to bottom): [5, 1, 2, 3, 4]
* Pass 2 (dfs2 on revAdj):
* Pop 5 -> SCC 0 = {5}, compSize[0] = 1
* Pop 1 -> SCC 1 = {1}, compSize[1] = 1
* Pop 2 -> SCC 2 = {2}, compSize[2] = 1
* Pop 3 -> visits 3 and 4 -> SCC 3 = {3, 4}, compSize[3] = 2
* Pop 4 -> already assigned to SCC 3
* Condensed DAG out-degrees:
* Gate [1, 2]: outDegree[1] = 1
* Gate [2, 3]: outDegree[2] = 1
* Gate [5, 4]: outDegree[0] = 1
* outDegree array = [1, 1, 1, 0]
* Sink check: Only SCC 3 has outDegree == 0 (sinkCount = 1), ans = compSize[3] = 2
* Output: 2
*
*/
```

---

## 🔑 Key Insights

- **Why Uniqueness of the Sink SCC Matters:** In any finite non-empty DAG, there is always at least one vertex with `out-degree == 0` (a sink). If there are **two or more** sink SCCs ($S_1$ and $S_2$), neither can reach the other, so no room can be universally reachable. Conversely, if there is **only one** sink SCC ($S^*$), every maximal path in the finite DAG must terminate at $S^*$, guaranteeing every room can reach every node inside $S^*$.
- **Alternative Mother Vertex Perspective:** Finding rooms reachable from all rooms in $G$ is dual to finding **Mother Vertices** (vertices that can reach all other vertices) in the reversed graph $G^R$.
- **Handles Disconnected Graphs Automatically:** If the graph has two disconnected components, each component produces at least one sink SCC, yielding `sinkCount >= 2` and cleanly returning `0`.

---

## 🚀 Further Exploration

- [Strongly Connected Components (Kosaraju's Algo) — GeeksforGeeks](https://www.geeksforgeeks.org/problems/strongly-connected-components-kosarajus-algo/1)
- [Mother Vertex — GeeksforGeeks](https://www.geeksforgeeks.org/problems/mother-vertex/1)
- [Find the Town Judge — GeeksforGeeks](https://www.geeksforgeeks.org/problems/find-the-town-judge/1)
- [Tarjan's Algorithm to Find Strongly Connected Components](https://www.geeksforgeeks.org/tarjan-algorithm-find-strongly-connected-components/)

---

## 📚 References

- **Original Problem:** [Reachable Rooms (Kill Captain America) — GeeksforGeeks](https://www.geeksforgeeks.org/problems/kill-captain-america0228/1)
- **Algorithm Reference:** [Kosaraju's Algorithm for Strongly Connected Components](https://www.geeksforgeeks.org/strongly-connected-components/)

---

## 👨‍💻 Author

- **Nilesh** — [@imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

![DFS](https://img.shields.io/badge/DFS-blue?style=flat-square)
![BFS](https://img.shields.io/badge/BFS-blue?style=flat-square)
![Graph](https://img.shields.io/badge/Graph-purple?style=flat-square)
![Strongly Connected Components](https://img.shields.io/badge/Strongly_Connected_Components-orange?style=flat-square)
![Kosaraju's Algorithm](https://img.shields.io/badge/Kosaraju's_Algorithm-teal?style=flat-square)
![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-298D46?style=flat-square)