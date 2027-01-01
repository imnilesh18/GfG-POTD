# 🟧 Split into Sorted Subsequences

<p align="center">
  <a href="https://www.geeksforgeeks.org/problems/split-into-subsequences/1">
    <img src="https://img.shields.io/badge/GeeksforGeeks-Practice-2F8D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white" alt="GeeksforGeeks" />
  </a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-FFA116?style=for-the-badge" alt="Difficulty: Medium" />
  <img src="https://img.shields.io/badge/Accuracy-65.76%25-brightgreen?style=for-the-badge" alt="Accuracy: 65.76%" />
  <img src="https://img.shields.io/badge/Submissions-9K%2B-informational?style=for-the-badge" alt="Submissions: 9K+" />
  <img src="https://img.shields.io/badge/Points-4-blue?style=for-the-badge" alt="Points: 4" />
  <img src="https://img.shields.io/badge/Company-Google-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Google" />
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="License: MIT" />
</p>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

| Metadata | Details |
| :--- | :--- |
| **Problem Link** | [Split into Sorted Subsequences — GeeksforGeeks](https://www.geeksforgeeks.org/problems/split-into-subsequences/1) |
| **Difficulty** | Medium |
| **Accuracy** | `65.76%` |
| **Submissions** | `9K+` |
| **Points** | `4` |
| **Company Tags** | `Google` |
| **Topic Tags** | `Set`, `Dynamic Programming`, `Greedy` |
| **Expected Complexity** | Time: `O(n log n)` \| Auxiliary Space: `O(n)` |

---

## 📋 Problem Statement

Given an array `arr[]` of integers, partition the array into the **minimum number of subsequences** such that **every subsequence is strictly decreasing**. Return the minimum number of subsequences required.

> **Important Note:**
> - A **subsequence** is obtained by deleting zero or more elements from `arr[]` **without changing the relative order** of the remaining elements.
> - Every element of `arr[]` must belong to **exactly one** subsequence.
> - **Strictly decreasing** means for consecutive elements $a, b$ within a subsequence, $a > b$ must hold (equal elements **cannot** share the same subsequence).

---

## 📌 Examples

### Example 1

```text
Input:  arr[] = [3, 5, 1, 2]
Output: 2
Explanation: We partition the array into two strictly decreasing subsequences: [3, 1] and [5, 2].
```

### Example 2

```text
Input:  arr[] = [3, 3, 3]
Output: 3
Explanation: Since the subsequences must be strictly decreasing, no two equal elements can belong to the same subsequence. Therefore, three subsequences are required: [3], [3] and [3].
```

<details>
<summary><b>📖 Example Breakdown (Click to Expand)</b></summary>

<br>

Let's trace **`arr[] = [3, 5, 1, 2]`** using the greedy tail-tracking strategy:

We maintain a sorted list `tails` holding the **last element** of each active strictly decreasing subsequence:

```text
Index 0 -> x = 3
  Active tails: []
  No tail > 3 exists -> Start Subsequence 1: [3]
  tails = [3]

Index 1 -> x = 5
  Active tails: [3]
  No tail > 5 exists -> Start Subsequence 2: [5]
  tails = [3, 5]

Index 2 -> x = 1
  Active tails: [3, 5]
  Smallest tail > 1 is 3 (Subsequence 1) -> Append 1 to Subsequence 1: [3, 1]
  Replace 3 with 1 in tails -> tails = [1, 5]

Index 3 -> x = 2
  Active tails: [1, 5]
  Smallest tail > 2 is 5 (Subsequence 2) -> Append 2 to Subsequence 2: [5, 2]
  Replace 5 with 2 in tails -> tails = [1, 2]
```

**Final Partition:** `[3, 1]` and `[5, 2]` → **`tails.size() = 2`**.

Why greedily pick the **smallest** tail strictly greater than `x` (`upper_bound`) instead of the largest?
- Picking `3` over `5` for `x = 1` keeps the larger tail `5` free for future elements that are larger than `3` (like `2`, `3`, or `4`).
- Replacing the first tail strictly greater than `x` also keeps `tails` **sorted in non-decreasing order** at every single step, which lets us use binary search (`upper_bound`) in $O(\log n)$ time!

</details>

---

## 🔒 Constraints

```text
1 ≤ arr.size() ≤ 10⁶
1 ≤ arr[i]     ≤ 10⁹
```

> **Performance & Type Check:**
> - With `arr.size()` up to `10⁶`, an $O(n^2)$ brute-force simulation will time out (`TLE`). Aim for **`O(n log n)`** time and **`O(n)`** auxiliary space.
> - Each element fits comfortably in a 32-bit signed `int` (since $10^9 < 2^{31} - 1$), and no element arithmetic is needed, so integer overflow does not occur.

---

## 💡 Solution Approaches

### Comparison Overview

| Approach | Technique | Time Complexity | Space Complexity | Verdict for $n \le 10^6$ |
| :--- | :--- | :---: | :---: | :---: |
| **1. Brute Force** | Greedy Simulation (Scan All Subsequences) | $O(n^2)$ | $O(n)$ | TLE |
| **2. Better (STL Set)** | Greedy + `multiset::upper_bound` | $O(n \log n)$ | $O(n)$ | Accepted |
| **3. Optimal (Binary Search)** | Greedy + Sorted `vector` + `std::upper_bound` | $O(n \log n)$ | $O(n)$ | Accepted (Fastest) |

---

### 1. Brute-Force Approach (Greedy Simulation)

Store each active strictly decreasing subsequence directly. For every element `x` in `arr`, scan through all existing subsequences and append `x` to the first one whose last element is strictly greater than `x`. If none qualifies, start a new subsequence containing `{x}`.

This makes the greedy idea concrete and easy to visualize, though scanning all subsequences for each element costs $O(n^2)$ in the worst case (e.g., when `arr` is non-decreasing and every element creates a new subsequence).

```cpp
// Intuition: Place each element into the first existing strictly decreasing subsequence whose tail is greater than it; otherwise start a new subsequence.
// Approach: Maintain a list of active subsequences. For each element x in arr, linearly scan the subsequences and append x to the first one with s.back() > x. If no subsequence matches, create {x}. Return the total number of subsequences created.
// Time Complexity: O(n^2) in the worst case when each element creates a new subsequence and triggers a full scan of previous tails.
// Space Complexity: O(n) to store all elements across the active subsequences.

class Solution {
  public:
    int minDecreasingSub(vector<int>& arr) {
        // code here: store all active strictly decreasing subsequences
        vector<vector<int>> subs;

        for (int x : arr) {
            bool placed = false;

            for (vector<int>& s : subs) {
                if (s.back() > x) {  // valid strictly decreasing extension
                    s.push_back(x);
                    placed = true;
                    break;           // greedily attach to the first match
                }
            }

            if (!placed) {
                subs.push_back({x}); // start a new subsequence for x
            }
        }

        return static_cast<int>(subs.size());
    }
};

/*
*
* Dry Run
*
* Input: arr = [3, 5, 1, 2]
* Start: subs = []
* x = 3, no existing subsequence, create [3], subs = [[3]]
* x = 5, 3 > 5 is false, create [5], subs = [[3], [5]]
* x = 1, 3 > 1 is true, append to first subsequence, subs = [[3, 1], [5]]
* x = 2, 1 > 2 is false, 5 > 2 is true, append to second subsequence, subs = [[3, 1], [5, 2]]
* Return subs.size() = 2
* Output: 2
*
*/
```

---

### 2. Better Approach (Greedy + `multiset`)

We do not need to keep the entire contents of every subsequence—only the **last element (tail)** of each subsequence determines whether a new element `x` can extend it. Storing these tails in a C++ `std::multiset<int>` keeps them automatically sorted and allows duplicate tail values (crucial for inputs like `[3, 3, 3]`).

For each `x`, `tails.upper_bound(x)` finds the **smallest tail strictly greater than `x`** in $O(\log n)$ time:
- If found (`it != tails.end()`), remove that old tail using `tails.erase(it)` (by **iterator**, not value!) and insert `x`.
- Otherwise, simply insert `x` to represent starting a new subsequence.

This approach aligns directly with the problem's **`Set`** tag.

```cpp
// Intuition: Only the last element of each strictly decreasing subsequence matters, so store all active tails in a multiset to greedily replace the smallest tail strictly greater than the current element.
// Approach: Initialize an empty multiset<int> named tails. For each element x in arr, query tails.upper_bound(x). If an iterator is found, erase that single occurrence and insert x; otherwise insert x as a new subsequence tail. Return tails.size().
// Time Complexity: O(n log n) because each element performs one O(log n) upper_bound search, at most one amortized O(1) iterator erase, and one O(log n) insertion.
// Space Complexity: O(n) in the worst case when all elements form separate subsequences (e.g., non-decreasing input).

class Solution {
  public:
    int minDecreasingSub(vector<int>& arr) {
        // code here: maintain active subsequence tails sorted with duplicates allowed
        multiset<int> tails;

        for (int x : arr) {
            auto it = tails.upper_bound(x); // smallest tail strictly > x

            if (it != tails.end()) {
                tails.erase(it);            // erase by iterator to remove one copy
            }

            tails.insert(x);                // update extended tail or start new one
        }

        return static_cast<int>(tails.size());
    }
};

/*
*
* Dry Run
*
* Input: arr = [3, 3, 3]
* Start: tails = {}
* x = 3, upper_bound(3) = end, insert 3, tails = {3}
* x = 3, upper_bound(3) = end, insert 3, tails = {3, 3}
* x = 3, upper_bound(3) = end, insert 3, tails = {3, 3, 3}
* Return tails.size() = 3
* Output: 3
*
*/
```

---

### 3. Optimal Approach (Greedy + Binary Search on Sorted `vector`)

Because replacing the **first** tail strictly greater than `x` with `x` **always preserves non-decreasing order** inside `tails`, we don't need the pointer-heavy red-black tree overhead of `std::multiset`!

Using a flat, contiguous `std::vector<int> tails` paired with `std::upper_bound` gives the exact same $O(n \log n)$ asymptotic complexity while dramatically improving **CPU cache locality**, memory footprint, and runtime speed on large inputs (`n = 10⁶`).

```cpp
// Intuition: Maintaining active subsequence tails in a sorted vector preserves non-decreasing order when replacing the first tail strictly greater than x, which matches the length of the longest non-decreasing subsequence by Dilworth's theorem.
// Approach: Maintain a vector<int> tails holding the current tail of each strictly decreasing subsequence. For each element x in arr, find it = upper_bound(tails.begin(), tails.end(), x). If it == tails.end(), push_back(x) to start a new subsequence; otherwise overwrite *it = x to extend that subsequence. Return tails.size().
// Time Complexity: O(n log n) because each of the n elements runs one binary search via upper_bound in O(log n) time and performs an O(1) update.
// Space Complexity: O(n) in the worst case when no element can extend an existing subsequence.

class Solution {
  public:
    int minDecreasingSub(vector<int>& arr) {
        // code here: sorted list of current tails of strictly decreasing subsequences
        vector<int> tails;

        for (int x : arr) {
            auto it = upper_bound(tails.begin(), tails.end(), x); // first tail > x

            if (it == tails.end()) {
                tails.push_back(x); // no valid tail > x, start new subsequence
            } else {
                *it = x;            // replace smallest tail > x to keep tails optimal
            }
        }

        return static_cast<int>(tails.size());
    }
};

/*
*
* Dry Run
*
* Input: arr = [3, 5, 1, 2]
* Start: tails = []
* x = 3, upper_bound([], 3) = end, push_back 3, tails = [3]
* x = 5, upper_bound([3], 5) = end, push_back 5, tails = [3, 5]
* x = 1, upper_bound([3, 5], 1) points to index 0 (3), overwrite with 1, tails = [1, 5]
* x = 2, upper_bound([1, 5], 2) points to index 1 (5), overwrite with 2, tails = [1, 2]
* Return tails.size() = 2
* Output: 2
*
*/
```

---

## 🔑 Key Insights

- **Connection to Dilworth's Theorem & LNDS:** Partitioning an array into the minimum number of **strictly decreasing** subsequences is mathematically equivalent to finding the length of the **Longest Non-Decreasing Subsequence (LNDS)**. Any two elements in a non-decreasing subsequence ($a_i \le a_j$ with $i < j$) can *never* reside in the same strictly decreasing subsequence, establishing a lower bound that the greedy `upper_bound` strategy matches exactly.
- **`upper_bound` vs `lower_bound`:**
  - Use **`upper_bound(x)`** (first element **strictly greater** than `x`) because subsequences must be **strictly decreasing** (`tail > x`). Equal elements like `[3, 3]` must be split into separate subsequences.
  - If the problem instead asked for *non-increasing* subsequences (`tail >= x`), you would switch to `lower_bound(x)`.
- **Why `tails` Stays Sorted:** Suppose `tails = [t₀, t₁, ..., t_{k-1}]` is non-decreasing and `it` points to the first `t_j > x`. Then `t_{j-1} <= x < t_j <= t_{j+1}`. Replacing `t_j` with `x` preserves `t_{j-1} <= x <= t_{j+1}`, keeping `tails` sorted without re-sorting!
- **Subtle Distinction:** Each individual entry `tails[j]` *really is* the current last element of the `j`-th active strictly decreasing subsequence—however, the `tails` array *as a whole* is **not** necessarily a valid LNDS of `arr` (only its final length equals the LNDS length).
- **Classic C++ `multiset` Pitfalls (Approach 2):**
  1. Always call **`tails.erase(it)`** (iterator), **never** `tails.erase(*it)` (value), which deletes *all* duplicate copies of that tail!
  2. Always use the member function **`tails.upper_bound(x)`** ($O(\log n)$), **never** `std::upper_bound(tails.begin(), tails.end(), x)` ($O(n)$ on bidirectional tree iterators).

---

## 🚀 Further Exploration

- [Longest Increasing Subsequence — GeeksforGeeks Practice](https://www.geeksforgeeks.org/problems/longest-increasing-subsequence-1587115620/1): Master the core $O(n \log n)$ patience-sorting template (`lower_bound`).
- [Printing Longest Increasing Subsequence — GeeksforGeeks](https://www.geeksforgeeks.org/dsa/construction-of-longest-increasing-subsequence-using-dynamic-programming/): Learn how to reconstruct the actual subsequence elements, not just the length.
- [Minimum Number of Increasing Subsequences — GeeksforGeeks](https://www.geeksforgeeks.org/dsa/minimum-number-of-increasing-subsequences/): Explore the symmetric version of this problem.
- [Maximize Count of Decreasing Consecutive Subsequences from an Array — GeeksforGeeks](https://www.geeksforgeeks.org/dsa/maximize-count-of-decreasing-consecutive-subsequences-from-an-array/): Greedy frequency tracking variant using a HashMap.
- [Minimum Elements Outside Subsequences — GeeksforGeeks Practice](https://www.geeksforgeeks.org/problems/minimum-number-of-elements-which-are-not-part-of-increasing-or-decreasing-subsequence2617/1): Harder DP variant combining increasing and decreasing subsequence partitions.

---

## 📚 References

- [GeeksforGeeks Problem — Split into Sorted Subsequences](https://www.geeksforgeeks.org/problems/split-into-subsequences/1)
- [GeeksforGeeks Article — Split into Subsequences](https://www.geeksforgeeks.org/dsa/minimum-number-of-strictly-decreasing-subsequences-1/)
- [GeeksforGeeks Article — Minimum Number of Strictly Decreasing Subsequences](https://www.geeksforgeeks.org/dsa/minimum-number-of-strictly-decreasing-subsequences/)
- [GeeksforGeeks Article — Dilworth's Theorem](https://www.geeksforgeeks.org/dsa/dilworths-theorem/)

---

## 🏷️ Tags

<p>
  <img src="https://img.shields.io/badge/Greedy-2F8D46?style=flat-square" alt="Greedy" />
  <img src="https://img.shields.io/badge/Dynamic%20Programming-00599C?style=flat-square" alt="Dynamic Programming" />
  <img src="https://img.shields.io/badge/Set%20%2F%20Multiset-6C3483?style=flat-square" alt="Set / Multiset" />
  <img src="https://img.shields.io/badge/Binary%20Search-D35400?style=flat-square" alt="Binary Search" />
  <img src="https://img.shields.io/badge/Dilworth's%20Theorem-1ABC9C?style=flat-square" alt="Dilworth's Theorem" />
  <img src="https://img.shields.io/badge/Google-4285F4?style=flat-square" alt="Google" />
  <img src="https://img.shields.io/badge/GeeksforGeeks-2F8D46?style=flat-square" alt="GeeksforGeeks" />
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square" alt="C++" />
</p>

- `greedy` • `set` • `multiset` • `dynamic-programming` • `binary-search` • `upper-bound` • `dilworths-theorem` • `lnds` • `google` • `geeksforgeeks` • `cpp`

---

## 👨‍💻 Author

- [imnilesh18](https://github.com/imnilesh18)