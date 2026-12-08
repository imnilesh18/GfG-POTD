# 🌳 Minimum Spanning Tree

<p align="left">
  <a href="https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1">
    <img src="https://img.shields.io/badge/GeeksforGeeks-298D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white" alt="GeeksforGeeks" />
  </a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-FFB800?style=for-the-badge" alt="Difficulty: Medium" />
  <img src="https://img.shields.io/badge/Accuracy-47.82%25-2EA44F?style=for-the-badge" alt="Accuracy: 47.82%" />
  <img src="https://img.shields.io/badge/Points-4-007ACC?style=for-the-badge" alt="Points: 4" />
  <img src="https://img.shields.io/badge/Average_Time-25m-6F42C1?style=for-the-badge" alt="Average Time: 25m" />
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License: MIT" />
  </a>
</p>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 📝 Problem Statement

Given an **undirected**, **weighted**, and **connected** graph represented by an adjacency list `adj[][][]`, where `adj[u]` contains pairs `[v, w]` representing an edge between vertices `u` and `v` with weight `w`.

A **Minimum Spanning Tree (MST)** is a subset of edges that connects all vertices of the graph without forming any cycle and has the **minimum possible total edge weight**.

Your task is to find the **total weight of the Minimum Spanning Tree (MST)** using **Prim's Algorithm**.

---

## 📊 Examples

### Example 1
```text
Input:  adj[][][] = [[[1, 5], [2, 1]], [[0, 5], [2, 3]], [[0, 1], [1, 3]]]
Output: 4
Explanation: The MST contains edges (0, 2) with weight 1 and (1, 2) with weight 3.
The total weight is 1 + 3 = 4.
```

### Example 2
```text
Input:  adj[][][] = [[[1, 5]], [[0, 5]]]
Output: 5
Explanation: Only one Spanning Tree is possible which has a weight of 5.
```

<details>
<summary><b>📖 Example Breakdown (Example 1 Walkthrough)</b></summary>
<br>

Consider the graph with `V = 3` vertices (`0`, `1`, `2`) and weighted undirected edges:
* `0 — 1` (weight `5`)
* `0 — 2` (weight `1`)
* `1 — 2` (weight `3`)

1. **Start at Vertex `0`:** Add vertex `0` to the MST (`total weight = 0`). Available outgoing edges from `{0}` are `(0, 1, wt = 5)` and `(0, 2, wt = 1)`.
2. **Pick Minimum Edge `(0, 2)`:** Weight `1` is the smallest connecting `{0}` to unvisited vertices. Add vertex `2` to the MST (`total weight = 0 + 1 = 1`).
3. **Inspect Outgoing Edges from `{0, 2}`:** Available edges to unvisited vertex `1` are `(0, 1, wt = 5)` and `(2, 1, wt = 3)`.
4. **Pick Minimum Edge `(2, 1)`:** Weight `3` is smaller than `5`. Add vertex `1` to the MST (`total weight = 1 + 3 = 4`).
5. **Completion:** All `3` vertices are now included in the MST with `V - 1 = 2` edges and minimum total weight **`4`**.

</details>

---

## 🔒 Constraints & Expected Complexities

> * $2 \le \text{adj.size()} \le 10^3$
> * $0 \le \text{adj}[i][j][0] < \text{adj.size()}$
> * $1 \le \text{adj}[i][j][1] \le 10^3$
> * $\text{adj}[i][j].\text{size()} = 2$

* **Expected Time Complexity:** $\mathcal{O}((V + E) \log V)$
* **Expected Auxiliary Space:** $\mathcal{O}(V + E)$

---

## 💡 Solution Approaches

### 1. Brute-Force Prim's Algorithm (Linear Scan for Minimum Key)

#### Intuition & Summary
Prim's Algorithm grows a Minimum Spanning Tree one vertex at a time starting from an arbitrary root vertex (such as vertex `0`). At each step, we maintain a `key[]` array storing the minimum edge weight needed to connect each unvisited vertex to the growing MST, and we linearly scan all `V` vertices to pick the unvisited vertex with the smallest key value.

```cpp
// Intuition: Grow the MST greedily from vertex 0 by repeatedly picking the unvisited vertex connected via the minimum-weight edge.
// Approach: Maintain key[] and inMST[] arrays, linearly scan all vertices V times to pick the minimum-key unvisited vertex, add its key to sum, and relax adjacent edge weights.
// Time Complexity: O(V^2 + E) because we perform a linear O(V) scan V times to find the minimum key vertex and iterate over all edges once.
// Space Complexity: O(V) for storing the key and inMST arrays of size V.

class Solution {
  public:
    int primMST(vector<vector<vector<int>>> &adj) {
        // code here
        int V = adj.size();
        vector<int> key(V, INT_MAX);   // Minimum edge weight to connect each vertex
        vector<bool> inMST(V, false);  // Tracks vertices already included in MST
        key[0] = 0;
        int sum = 0;

        for (int count = 0; count < V; count++) {
            int u = -1;

            // Linearly scan all vertices to pick unvisited vertex with smallest key
            for (int i = 0; i < V; i++) {
                if (!inMST[i] && (u == -1 || key[i] < key[u])) {
                    u = i;
                }
            }

            inMST[u] = true; // Add selected vertex to MST
            sum += key[u];   // Accumulate MST weight

            // Update key values of adjacent unvisited vertices
            for (auto &edge : adj[u]) {
                int v = edge[0];
                int wt = edge[1];
                if (!inMST[v] && wt < key[v]) {
                    key[v] = wt;
                }
            }
        }

        return sum;
    }
};

/*
*
* Dry Run
*
Input: adj = [[[1, 5], [2, 1]], [[0, 5], [2, 3]], [[0, 1], [1, 3]]], V = 3
Initial: key = [0, INF, INF], inMST = [false, false, false], sum = 0

Iteration count = 0:
Picked unvisited vertex with min key: u = 0 (key[0] = 0)
Mark inMST[0] = true, sum = 0 + 0 = 0
Relax neighbors of 0: key[1] = 5, key[2] = 1

Iteration count = 1:
Picked unvisited vertex with min key: u = 2 (key[2] = 1)
Mark inMST[2] = true, sum = 0 + 1 = 1
Relax neighbors of 2: vertex 0 already in MST, for vertex 1 weight 3 < 5 so key[1] = 3

Iteration count = 2:
Picked unvisited vertex with min key: u = 1 (key[1] = 3)
Mark inMST[1] = true, sum = 1 + 3 = 4
Relax neighbors of 1: vertices 0 and 2 already in MST

Loop ends and returns sum = 4
*/
```

---

### 2. Optimized Prim's Algorithm (Min-Heap / Priority Queue)

#### Intuition & Summary
Instead of scanning all `V` vertices linearly to find the cheapest connecting edge at every step, we use a **Min-Heap (`priority_queue`)** storing `{weight, vertex}` pairs. Whenever we pop the cheapest edge leading to an unvisited vertex `node`, we mark `node` as included in the MST (`inMST[node] = true`), add its edge weight to `sum`, and push all outgoing edges to unvisited neighbors into the heap.

```cpp
// Intuition: Use a min-heap to always extract the cheapest edge connecting the current MST to an unvisited vertex in logarithmic time.
// Approach: Push {0, 0} into a min-heap, repeatedly pop the smallest weight pair, skip if already in MST, otherwise mark visited, add weight to sum, and push unvisited neighbors.
// Time Complexity: O((V + E) log V) because each vertex and edge is pushed/popped from the priority queue at most once, taking O(log V) per heap operation.
// Space Complexity: O(V + E) for the inMST visited array of size V and the priority queue holding up to E edges.

class Solution {
  public:
    int primMST(vector<vector<vector<int>>> &adj) {
        // code here
        int V = adj.size();
        // Min-heap storing {weight, vertex}
        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;
        vector<bool> inMST(V, false);
        int sum = 0;

        // Start Prim's algorithm from vertex 0 with weight 0
        pq.push({0, 0});

        while (!pq.empty()) {
            auto p = pq.top();
            pq.pop();

            int wt = p.first;
            int node = p.second;

            // Skip if vertex is already included in MST
            if (inMST[node]) continue;

            // Include vertex in MST and add edge weight
            inMST[node] = true;
            sum += wt;

            // Explore all adjacent vertices
            for (auto &edge : adj[node]) {
                int adjNode = edge[0];
                int edgeWt = edge[1];

                // Push unvisited neighbors into min-heap
                if (!inMST[adjNode]) {
                    pq.push({edgeWt, adjNode});
                }
            }
        }

        return sum;
    }
};

/*
*
* Dry Run
*
Input: adj = [[[1, 5], [2, 1]], [[0, 5], [2, 3]], [[0, 1], [1, 3]]], V = 3
Initial: inMST = [false, false, false], sum = 0, pq = [{0, 0}]

Step 1:
Pop {0, 0} -> wt = 0, node = 0
inMST[0] is false -> mark inMST[0] = true, sum = 0 + 0 = 0
Push unvisited neighbors of 0: {5, 1} and {1, 2}
pq = [{1, 2}, {5, 1}]

Step 2:
Pop {1, 2} -> wt = 1, node = 2
inMST[2] is false -> mark inMST[2] = true, sum = 0 + 1 = 1
Neighbor 0 is in MST (skip), push unvisited neighbor {3, 1}
pq = [{3, 1}, {5, 1}]

Step 3:
Pop {3, 1} -> wt = 3, node = 1
inMST[1] is false -> mark inMST[1] = true, sum = 1 + 3 = 4
Neighbors 0 and 2 are in MST (skip)
pq = [{5, 1}]

Step 4:
Pop {5, 1} -> wt = 5, node = 1
inMST[1] is already true -> skip stale entry
pq is now empty

Loop ends and returns sum = 4
*/
```

---

## 🔑 Key Insights

* **Greedy Cut Property:** At any point, the vertices in `inMST` and the vertices outside `inMST` form a *cut* of the graph. Selecting the minimum-weight edge crossing this cut is guaranteed to be safe and part of an optimal Minimum Spanning Tree.
* **Mark `inMST` on Pop, Not on Push:** A vertex can be pushed into the priority queue multiple times via different edges with different weights. Marking `inMST[node] = true` only when `node` is **popped** from the min-heap ensures we always commit to the minimum possible edge weight reaching `node` and ignore heavier stale entries via `if (inMST[node]) continue;`.
* **Cycle Prevention:** Because we only add edges connecting an already-included vertex (`inMST[node] == true`) to an unvisited vertex (`inMST[adjNode] == false`), cycles can never form, and a connected graph of $V$ vertices will always select exactly $V - 1$ edges.
* **Prim's vs. Kruskal's:** Prim's Algorithm with a priority queue excels on dense graphs and adjacency lists without needing edge sorting or Disjoint Set Union (DSU), whereas Kruskal's Algorithm is often preferred when edges are already provided as an edge list.

---

## 🚀 Further Exploration

* [Minimum Spanning Tree - Kruskal's Algorithm (GeeksforGeeks)](https://www.geeksforgeeks.org/kruskals-minimum-spanning-tree-algorithm-greedy-algo-2/)
* [Connecting the Graph (GeeksforGeeks)](https://www.geeksforgeeks.org/problems/connecting-the-graph/1)
* [Minimum Cost to Connect All Points (LeetCode 1584)](https://leetcode.com/problems/min-cost-to-connect-all-points/)
* [Implementing Dijkstra Algorithm (GeeksforGeeks)](https://www.geeksforgeeks.org/problems/implementing-dijkstra-set-1-adjacency-matrix/1)

---

## 📚 References

* [GeeksforGeeks Problem: Minimum Spanning Tree](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1)
* [Prim's Algorithm using `priority_queue` in C++ STL](https://www.geeksforgeeks.org/prims-algorithm-using-priority_queue-stl/)

---

## 🏷️ Tags

`Greedy` • `Graph` • `Minimum Spanning Tree` • `Prim's Algorithm` • `Priority Queue` • `C++` • `Flipkart` • `Amazon` • `Microsoft` • `Samsung` • `Cisco`

---

## 👨‍💻 Author

* [imnilesh18](https://github.com/imnilesh18)