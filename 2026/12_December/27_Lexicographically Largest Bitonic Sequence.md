# 📈 Lexicographically Largest Bitonic Sequence

<p align="left">
  <a href="https://www.geeksforgeeks.org/problems/lexicographically-largest-bitonic-sequence--104046/1">
    <img src="https://img.shields.io/badge/GeeksforGeeks-298D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white" alt="GeeksforGeeks" />
  </a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-00B8A3?style=for-the-badge" alt="Difficulty: Easy" />
  <img src="https://img.shields.io/badge/Accuracy-64.67%25-2ECC71?style=for-the-badge" alt="Accuracy: 64.67%" />
  <img src="https://img.shields.io/badge/Points-2-FFA116?style=for-the-badge" alt="Points: 2" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License: MIT" />
</p>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

| Field | Details |
| :--- | :--- |
| **Problem Link** | [Lexicographically Largest Bitonic Sequence](https://www.geeksforgeeks.org/problems/lexicographically-largest-bitonic-sequence--104046/1) |
| **Difficulty** | **Easy** |
| **Accuracy** | `64.67%` |
| **Submissions** | `8K+` |
| **Points** | `2` |
| **Expected Complexity** | Time: `O(n)` \| Auxiliary Space: `O(1)` |
| **Topic Tags** | `Greedy`, `Mathematics`, `Arrays`, `Algorithms` |

---

## 📌 Problem Statement

Given three integers `n`, `l`, and `r`, construct the **lexicographically largest bitonic sequence** of length `n` such that every element lies within the range `[l, r]` (inclusive).

A **bitonic sequence** must satisfy all of the following conditions:
- It first **strictly increases** and then **strictly decreases**, having **exactly one peak element**.
- Both the strictly increasing part and the strictly decreasing part must contain **at least two elements each**, including the common peak element.
- Every element $a_i$ satisfies $l \le a_i \le r$.
- If no such sequence can be constructed, return `[-1]`.

### Structural Anatomy of a Valid Bitonic Sequence

```text
                Peak (r)
                 /    \
                /      \
             r - 1    r - 1
              /          \
           ...            ...
            /              \
    Start (>= l)          End (>= l)
   |<-- incLen -->|
                 |<--- decLen --->|
   |<------- Total Length n ----->|
```

- **Minimum Increasing Length:** `incLen >= 2` (at least one element strictly less than the peak before it).
- **Minimum Decreasing Length:** `decLen >= 2` (at least one element strictly less than the peak after it).
- **Shared Peak:** `incLen + decLen - 1 = n`.

---

## 📊 Examples

### Example 1
```text
Input:  n = 5, l = 3, r = 10
Output: [9, 10, 9, 8, 7]
Explanation: The sequence strictly increases from 9 to 10 and then strictly decreases from 10 to 7.
It is the lexicographically largest valid bitonic sequence of length 5 within [3, 10].
```

### Example 2
```text
Input:  n = 7, l = 2, r = 5
Output: [2, 3, 4, 5, 4, 3, 2]
Explanation: The sequence strictly increases from 2 to 5 and then strictly decreases from 5 to 2.
```

### Example 3
```text
Input:  n = 6, l = 1, r = 3
Output: [-1]
Explanation: The maximum possible length of a bitonic sequence using integers in [1, 3] is 5 ([1, 2, 3, 2, 1]).
Therefore, constructing a sequence of length 6 is not possible.
```

<details>
<summary><b>📖 Example Breakdown (Step-by-Step Walkthrough of Examples 1 & 2)</b></summary>

#### Walkthrough 1: `n = 5, l = 3, r = 10`
1. **Check Feasibility:** Available distinct integers in `[3, 10]` is $D = 10 - 3 + 1 = 8$. Maximum possible bitonic length is $2D - 1 = 15$. Since $n = 5 \le 15$, a valid sequence exists.
2. **Maximize First Element (`a[0]`):** Since `a[0] < a[1] <= r`, the largest possible value for `a[0]` is `r - 1 = 9`, achieved by placing the peak `r = 10` at index `1` (`incLen = 2`).
3. **Check Decreasing Tail:** Placing peak `10` at index `1` leaves `decLen = 5 - 2 + 1 = 4` elements on the decreasing side: `[10, 9, 8, 7]`. Since the minimum element `7 >= l (3)`, this placement is completely valid!
4. **Final Sequence:** `[9, 10, 9, 8, 7]`.

#### Walkthrough 2: `n = 7, l = 2, r = 5`
1. **Check Feasibility:** Available distinct integers in `[2, 5]` is $D = 5 - 2 + 1 = 4$. Maximum possible bitonic length is $2D - 1 = 7$. Since $n = 7 \le 7$, a valid sequence exists.
2. **Can Peak Be at Index 1?** If `a = [4, 5, ...]`, the remaining 5 elements would have to strictly decrease from `5`, requiring `4, 3, 2, 1, 0`, which drops below `l = 2`.
3. **Cap the Decreasing Tail at `l`:** The decreasing side can contain at most $D = 4$ elements (`[5, 4, 3, 2]`), so `decLen = min(n - 1, D) = min(6, 4) = 4`.
4. **Push Remaining Elements to Increasing Prefix:** `incLen = n - decLen + 1 = 7 - 4 + 1 = 4`, so the increasing prefix must climb from `5 - 4 + 1 = 2` up to `5` (`[2, 3, 4, 5]`).
5. **Final Sequence:** `[2, 3, 4, 5, 4, 3, 2]`.

</details>

---

## 🔒 Constraints

```text
3 ≤ n ≤ 10^5
1 ≤ l ≤ r
r ≤ 10^9
```

- **Expected Time Complexity:** `O(n)`
- **Expected Auxiliary Space:** `O(1)`

---

## 💡 Solution Approaches

### 1. Brute Force Approach (Exhaustive Peak & Split Search)

#### Intuition & Summary
We can test every candidate peak value $P \in [l + 1, r]$ and every valid strictly increasing prefix length $k \in [2, n - 1]$. For a fixed pair $(P, k)$, the lexicographically largest bitonic array with peak $P$ at index $k - 1$ must step up by $+1$ on the left (`[P - k + 1, ..., P]`) and step down by $-1$ on the right (`[P - 1, ..., P - (n - k)]`). Whenever both ends stay $\ge l$, we compare the constructed array against the best lexicographical sequence found so far.

```cpp
// Intuition: Try every valid peak value P and increasing prefix length k, build the steepest sequence around P, and track the lexicographically largest valid array.
// Approach:
// 1. Iterate over all possible peak values P from l + 1 to r.
// 2. For each peak P, iterate over all valid increasing lengths k from 2 to n - 1.
// 3. Verify that both the leftmost element (P - k + 1) and rightmost element (P - (n - k)) are at least l.
// 4. Construct the candidate sequence and update best if candidate is lexicographically larger.
// Time Complexity: O((r - l) * n^2) in the worst case due to nested loops over P and k plus O(n) sequence construction/comparison.
// Space Complexity: O(n) to store the candidate and best sequences of length n.
class Solution {
  public:
    vector<int> bitonicArray(int n, int l, int r) {
        vector<int> best; // Stores lexicographically largest valid sequence

        // Test every candidate peak P in [l + 1, r]
        for (int P = l + 1; P <= r; ++P) {
            // Test every valid increasing length k in [2, n - 1]
            for (int k = 2; k <= n - 1; ++k) {
                int leftEnd = P - k + 1;       // First element of increasing part
                int rightEnd = P - (n - k);    // Last element of decreasing part

                // Skip if either end falls below lower bound l
                if (leftEnd < l || rightEnd < l) {
                    continue;
                }

                vector<int> cand;
                cand.reserve(n);

                // Fill strictly increasing part up to peak P
                for (int x = leftEnd; x <= P; ++x) {
                    cand.push_back(x);
                }
                // Fill strictly decreasing part after peak P
                for (int x = P - 1; x >= rightEnd; --x) {
                    cand.push_back(x);
                }

                // Keep the lexicographically larger sequence
                if (best.empty() || cand > best) {
                    best = cand;
                }
            }
        }

        // Return {-1} if no valid bitonic sequence exists
        return best.empty() ? vector<int>{-1} : best;
    }
};

/*
*
* Dry Run
*
* Input: n = 5, l = 3, r = 10
* P = 10, k = 2 gives leftEnd = 9 >= 3 and rightEnd = 7 >= 3
* Candidate built is [9, 10, 9, 8, 7] and best becomes [9, 10, 9, 8, 7]
* Any k > 2 with P = 10 starts with leftEnd <= 8 < 9 so best stays [9, 10, 9, 8, 7]
* Any P < 10 has leftEnd <= 8 < 9 so best stays [9, 10, 9, 8, 7]
* Output: [9, 10, 9, 8, 7]
*
*/
```

---

### 2. Optimized Approach (Greedy Mathematical Construction)

#### Intuition & Summary
To maximize the sequence **lexicographically**, we must maximize the earliest elements first:
1. **Peak Must Be `r`:** Raising the peak to the maximum allowed value `r` increases every element relative to lower peaks.
2. **Maximum Possible Length Check:** With integers in `[l, r]`, there are $D = r - l + 1$ distinct values. A bitonic sequence can climb at most $D$ values (`l` to `r`) and descend at most $D - 1$ additional values (`r - 1` down to `l`), giving a maximum possible length of $2(r - l) + 1$. If $n > 2(r - l) + 1$, no solution exists (`[-1]`).
3. **Push the Peak as Early as Possible:** Placing the peak `r` as early as possible makes `a[0] = r - incLen + 1` as large as possible. Thus, we want `incLen` to be as small as possible (ideally `2`, giving `a[0] = r - 1`), which means making `decLen` as **large** as possible without dropping below `l` (`decLen = min(n - 1, r - l + 1)`).

```cpp
// Intuition: Make the peak equal to r and place it as early as possible without pushing the decreasing suffix below l so early elements are maximized.
// Approach:
// 1. Check if n exceeds the maximum possible bitonic length 2 * (r - l) + 1; if so, return {-1}.
// 2. Set decLen = min(n - 1, r - l + 1) to maximize the decreasing suffix while keeping at least 1 element before the peak.
// 3. Set incLen = n - decLen + 1 for the strictly increasing prefix (including peak r).
// 4. Fill the increasing prefix from r - incLen + 1 up to r, then append the decreasing suffix from r - 1 down to r - decLen + 1.
// Time Complexity: O(n) because each of the n elements is generated and appended in O(1) time.
// Space Complexity: O(1) auxiliary space (excluding the O(n) space used by the returned answer vector).
class Solution {
  public:
    vector<int> bitonicArray(int n, int l, int r) {
        // Maximum bitonic length achievable with values in [l, r] is 2 * (r - l) + 1
        if (1LL * n > 2LL * (r - l) + 1) {
            return {-1};
        }

        vector<int> ans;
        ans.reserve(n); // Pre-allocate space for n elements

        // Maximize decreasing length (bounded by r - l + 1 and n - 1)
        int decLen = min(n - 1, r - l + 1);
        // Remaining elements form the strictly increasing part (including peak r)
        int incLen = n - decLen + 1;

        // Construct strictly increasing prefix ending at peak r
        for (int x = r - incLen + 1; x <= r; ++x) {
            ans.push_back(x);
        }

        // Construct strictly decreasing suffix starting after peak r
        for (int x = r - 1; x >= r - decLen + 1; --x) {
            ans.push_back(x);
        }

        return ans;
    }
};

/*
*
* Dry Run
*
* Input: n = 5, l = 3, r = 10
* Check 5 > 2 * (10 - 3) + 1 -> 5 > 15 is false
* decLen = min(4, 8) = 4 and incLen = 5 - 4 + 1 = 2
* First loop pushes x from 9 to 10 giving [9, 10]
* Second loop pushes x from 9 down to 7 giving [9, 10, 9, 8, 7]
* Output: [9, 10, 9, 8, 7]
*
* Input: n = 7, l = 2, r = 5
* Check 7 > 2 * (5 - 2) + 1 -> 7 > 7 is false
* decLen = min(6, 4) = 4 and incLen = 7 - 4 + 1 = 4
* First loop pushes x from 2 to 5 giving [2, 3, 4, 5]
* Second loop pushes x from 4 down to 2 giving [2, 3, 4, 5, 4, 3, 2]
* Output: [2, 3, 4, 5, 4, 3, 2]
*
* Input: n = 6, l = 1, r = 3
* Check 6 > 2 * (3 - 1) + 1 -> 6 > 5 is true
* Early return {-1}
* Output: [-1]
*
*/
```

---

## 🔑 Key Insights

- **Upper Bound on Bitonic Length:** With $D = r - l + 1$ distinct integers in $[l, r]$, the longest possible bitonic array uses all $D$ integers ascending (`l` to `r`) and $D - 1$ integers descending (`r - 1` down to `l`), yielding $2D - 1 = 2(r - l) + 1$. Any $n$ larger than this bound is impossible.
- **Why `a[0]` Can Never Exceed `r - 1`:** Because the strictly increasing prefix must have length $\ge 2$, `a[0] < a[1] <= r`, making `r - 1` the theoretical ceiling for `a[0]`. Placing the peak `r` at index `1` achieves `a[0] = r - 1` whenever $n - 1 \le r - l + 1$.
- **Why Minimum Step Size (`+1` / `-1`) is Optimal:** Any gap larger than `1` between adjacent elements wastes integer range capacity and forces earlier elements to start lower than necessary.
- **32-Bit Integer Overflow Prevention:** Since $r \le 10^9$, computing `2 * (r - l) + 1` in 32-bit `int` can overflow when $r - l \approx 10^9$. Promoting to `long long` (`2LL * (r - l) + 1`) prevents signed overflow completely.

---

## 🚀 Further Exploration

- [Longest Bitonic Subsequence (GeeksforGeeks)](https://www.geeksforgeeks.org/problems/longest-bitonic-subsequence0824/1) — Find the length of the longest bitonic subsequence in a given array using Dynamic Programming.
- [Bitonic Point (GeeksforGeeks)](https://www.geeksforgeeks.org/problems/maximum-value-in-a-bitonic-array3001/1) — Locate the peak element in an already-bitonic array in `O(log n)` time using Binary Search.
- [Maximum Sum Bitonic Subsequence (GeeksforGeeks)](https://www.geeksforgeeks.org/problems/maximum-sum-bitonic-subsequence1857/1) — Extend bitonic subsequence logic from length optimization to maximum element sum.
- **Follow-Up Variation:** What if non-strictly increasing/decreasing plateaus (`<=` and `>=`) were allowed? Then `n` could be arbitrarily large whenever `l < r`, and the lexicographically largest sequence would repeat `r` (`[r - 1, r, r, ..., r, r - 1]`).

---

## 📚 References

- [GeeksforGeeks Problem — Lexicographically Largest Bitonic Sequence](https://www.geeksforgeeks.org/problems/lexicographically-largest-bitonic-sequence--104046/1)
- Core Concepts: Greedy array construction, lexicographical ordering, and pigeonhole bounds on strictly monotonic integer sequences.

---

## 👨‍💻 Author

- [imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

<p align="left">
  <img src="https://img.shields.io/badge/GeeksforGeeks-298D46?style=flat-square&logo=geeksforgeeks&logoColor=white" alt="GeeksforGeeks" />
  <img src="https://img.shields.io/badge/Greedy-3182CE?style=flat-square" alt="Greedy" />
  <img src="https://img.shields.io/badge/Mathematics-805AD5?style=flat-square" alt="Mathematics" />
  <img src="https://img.shields.io/badge/Arrays-DD6B20?style=flat-square" alt="Arrays" />
  <img src="https://img.shields.io/badge/Algorithms-2B6CB0?style=flat-square" alt="Algorithms" />
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
</p>