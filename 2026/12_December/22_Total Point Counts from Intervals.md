# 🟩 Total Point Counts from Intervals

<div align="center">

[![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-298D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white)](https://www.geeksforgeeks.org/problems/total-point-counts-from-intervals/1)
[![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge)](https://www.geeksforgeeks.org/problems/total-point-counts-from-intervals/1)
[![Accuracy](https://img.shields.io/badge/Accuracy-71.39%25-blue?style=for-the-badge)](https://www.geeksforgeeks.org/problems/total-point-counts-from-intervals/1)
[![Submissions](https://img.shields.io/badge/Submissions-8K%2B-informational?style=for-the-badge)](https://www.geeksforgeeks.org/problems/total-point-counts-from-intervals/1)
[![Points](https://img.shields.io/badge/Points-2-orange?style=for-the-badge)](https://www.geeksforgeeks.org/problems/total-point-counts-from-intervals/1)
[![Language](https://img.shields.io/badge/Language-C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](#-solution-approaches)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](#-license)

</div>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 📋 Problem Statement

Given an integer `n` representing the number of points numbered from `0` to `n - 1` and a 2D array `intervals[][]`, where each `intervals[i] = [l, r, count]` represents an operation that adds `count` to every point in the range **`[l, r]` (inclusive)**.

Initially, the count at each point is `0`. Return an array of size `n` containing the **total count at each point** after applying all the given operations.

- **Expected Time Complexity:** `O(m + n)` *(where `m = intervals.size()`)*
- **Expected Auxiliary Space:** `O(1)` *(excluding the returned output array of size `n`)*

---

## 🧪 Examples

### Example 1
```text
Input:  n = 5, intervals[][] = [[0, 1, 9], [1, 3, 5], [2, 4, 7]]
Output: [9, 14, 12, 12, 7]
Explanation:
Initially, all points have a count of 0: [0, 0, 0, 0, 0]
Interval [0, 1, 9] updates the counts to [9, 9, 0, 0, 0]
Interval [1, 3, 5] updates the counts to [9, 14, 5, 5, 0]
Interval [2, 4, 7] updates the counts to [9, 14, 12, 12, 7]
```

### Example 2
```text
Input:  n = 4, intervals[][] = [[0, 2, 2], [1, 3, 3]]
Output: [2, 5, 5, 3]
Explanation:
Initially, all points have a count of 0: [0, 0, 0, 0]
Interval [0, 2, 2] updates the counts to [2, 2, 2, 0]
Interval [1, 3, 3] updates the counts to [2, 5, 5, 3]
```

<details>
<summary><b>📖 Example Breakdown (Difference Array Visualization for Example 1)</b></summary>

Given `n = 5` and `intervals = [[0, 1, 9], [1, 3, 5], [2, 4, 7]]`:

| Step | Operation | Difference Array `result` | What It Means |
| :-: | :--- | :--- | :--- |
| Init | — | `[0, 0, 0, 0, 0]` | No active range updates yet |
| 1 | `[0, 1, 9]` | `[9, 0, -9, 0, 0]` | Add `9` starting at index `0`; cancel it at index `2` |
| 2 | `[1, 3, 5]` | `[9, 5, -9, 0, -5]` | Add `5` starting at index `1`; cancel it at index `4` |
| 3 | `[2, 4, 7]` | `[9, 5, -2, 0, -5]` | Add `7` starting at index `2`; `r + 1 = 5` is out of bounds, skip |

Now compute the **in-place prefix sum** from left to right:

| Index `i` | Computation (`result[i] += result[i - 1]`) | Final Count |
| :-: | :--- | :-: |
| `0` | `9` (stays as is) | **`9`** |
| `1` | `5 + 9` | **`14`** |
| `2` | `-2 + 14` | **`12`** |
| `3` | `0 + 12` | **`12`** |
| `4` | `-5 + 12` | **`7`** |

**Result:** `[9, 14, 12, 12, 7]`

</details>

---

## 📏 Constraints

> - `1 ≤ n, intervals.size() ≤ 10^5`
> - `intervals[i].size() = 3`
> - `0 ≤ l ≤ r ≤ n - 1`
> - `1 ≤ count ≤ 10^4`

> **Overflow Check:** Even if all `10^5` intervals cover the same point with `count = 10^4`, the maximum point count is `10^5 × 10^4 = 10^9`, which fits safely within a signed 32-bit `int` (max `2,147,483,647`).

---

## 💡 Solution Approaches

> *Note: Only the empty starter signature (`// code here`) was provided in the input snippet, so both complete Brute Force and Optimized C++ implementations are populated below while keeping the exact `class Solution` and `pointCounts` method signature intact.*

### 1. Brute Force Approach (Direct Range Update)

For every interval `[l, r, count]`, directly iterate from index `l` to index `r` (inclusive) and add `count` to each position in the `result` array. While simple and intuitive, updating large overlapping intervals repeatedly leads to quadratic runtime when `n` and `m` both reach `10^5` (resulting in Time Limit Exceeded).

```cpp
// Intuition: Directly simulate each interval operation by adding count to every point from l to r.
// Approach: Initialize a result vector of size n with zeros, iterate over each interval [l, r, count], loop through indices l to r inclusive adding count to result[i], and return result.
// Time Complexity: O(m * n) where m is the number of intervals and n is the number of points, since each interval can cover up to n indices.
// Space Complexity: O(1) auxiliary space (O(n) including the output vector returned).
class Solution {
  public:
    vector<int> pointCounts(int n, vector<vector<int>> &intervals) {
        // code here - initialize result array for points 0 to n - 1
        vector<int> result(n, 0);

        // Apply each interval operation directly
        for (const auto &interval : intervals) {
            int l = interval[0];     // Start point (inclusive)
            int r = interval[1];     // End point (inclusive)
            int count = interval[2]; // Value to add

            // Add count to every index in [l, r]
            for (int i = l; i <= r; i++) {
                result[i] += count;
            }
        }

        return result;
    }
};

/*
*
* Dry Run
*
* Input: n = 5, intervals = [[0, 1, 9], [1, 3, 5], [2, 4, 7]]
*
* Initial state: result = [0, 0, 0, 0, 0]
*
* Interval [0, 1, 9]: add 9 to indices 0 and 1
* result = [9, 9, 0, 0, 0]
*
* Interval [1, 3, 5]: add 5 to indices 1, 2, and 3
* result = [9, 14, 5, 5, 0]
*
* Interval [2, 4, 7]: add 7 to indices 2, 3, and 4
* result = [9, 14, 12, 12, 7]
*
* Output: [9, 14, 12, 12, 7]
*
*/
```

---

### 2. Optimized Approach (Difference Array + In-Place Prefix Sum)

Instead of updating every single element inside `[l, r]`, record only **where each increment starts and where it stops** using a **Difference Array**:
- Add `+count` at index `l` so that `count` starts contributing from `l` onward.
- Subtract `-count` at index `r + 1` (only if `r + 1 < n`) so that `count` stops contributing right after index `r`.

After processing all intervals in `O(1)` time each, run a single **prefix sum** pass over the array from left to right. This propagates every active increment across its exact interval and combines overlapping intervals automatically. Reusing the output vector `result` itself as the difference array achieves **`O(1)` auxiliary space**.

```cpp
// Intuition: Record only interval boundaries (+count at l, -count at r + 1) instead of updating every element inside [l, r], then reconstruct exact totals with a prefix sum.
// Approach: Initialize result of size n with zeros to double as a difference array, add count at result[l] and subtract count at result[r + 1] (when r + 1 < n) for every interval, compute the in-place prefix sum from index 1 to n - 1, and return result.
// Time Complexity: O(m + n) where m is the number of intervals (O(1) update per interval) and n is the number of points (single prefix sum pass).
// Space Complexity: O(1) auxiliary space since the output vector of size n is reused in-place as the difference array.
class Solution {
  public:
    vector<int> pointCounts(int n, vector<vector<int>> &intervals) {
        // code here - reuse the output array as a difference array
        vector<int> result(n, 0);

        // Mark start (+count) and stop (-count) boundaries for each interval
        for (const auto &interval : intervals) {
            int l = interval[0];     // Start index (inclusive)
            int r = interval[1];     // End index (inclusive)
            int count = interval[2]; // Increment value

            result[l] += count;       // Start adding count from l
            if (r + 1 < n) {
                result[r + 1] -= count; // Stop adding count after r
            }
        }

        // Propagate range updates using an in-place prefix sum
        for (int i = 1; i < n; i++) {
            result[i] += result[i - 1];
        }

        return result;
    }
};

/*
*
* Dry Run
*
* Input: n = 5, intervals = [[0, 1, 9], [1, 3, 5], [2, 4, 7]]
*
* Initial state: result = [0, 0, 0, 0, 0]
*
* Interval [0, 1, 9]: result[0] += 9, result[2] -= 9
* result = [9, 0, -9, 0, 0]
*
* Interval [1, 3, 5]: result[1] += 5, result[4] -= 5
* result = [9, 5, -9, 0, -5]
*
* Interval [2, 4, 7]: result[2] += 7, skip r + 1 = 5 since 5 is not less than 5
* result = [9, 5, -2, 0, -5]
*
* Prefix sum pass:
* i = 1: result[1] = 5 + 9 = 14
* i = 2: result[2] = -2 + 14 = 12
* i = 3: result[3] = 0 + 12 = 12
* i = 4: result[4] = -5 + 12 = 7
*
* Output: [9, 14, 12, 12, 7]
*
* Edge Case: n = 4, intervals = [[0, 2, 2], [1, 3, 3]]
* After marking boundaries: result = [2, 3, 0, -2]
* After prefix sum: result = [2, 5, 5, 3]
* Output: [2, 5, 5, 3]
*
*/
```

### Complexity Comparison

| Approach | Time Complexity | Auxiliary Space | Status for `n, m = 10^5` |
| :--- | :-: | :-: | :-: |
| Brute Force (Direct Loop) | `O(m × n)` | `O(1)` | May TLE (`~10^10` ops) |
| **Difference Array + Prefix Sum** | **`O(m + n)`** | **`O(1)`** | **Optimal (`~2×10^5` ops)** |

---

## 🔑 Key Insights

- **Why Difference Arrays Shine:** Every range-addition query takes **`O(1)`** instead of `O(n)` because you defer summing across the range to a single final prefix-sum sweep.
- **Boundary Safety (`r + 1 < n`):** Since intervals are inclusive on both ends (`[l, r]`), the cancellation marker belongs at `r + 1`. Whenever `r == n - 1`, there are no points beyond index `r`, so skipping the subtraction avoids an out-of-bounds access.
- **In-Place Space Optimization:** Because all points start at `0`, the returned array `result` can serve directly as the difference array—eliminating the need for a second vector and meeting the `O(1)` auxiliary space target.
- **Single-Point & Overlapping Intervals:** Using `+=` and `-=` naturally handles single-point ranges (`l == r`) and multiple intervals starting or ending at the same index without overwriting prior updates.
- **No Integer Overflow:** Maximum possible value at any index is `10^5 × 10^4 = 10^9`, well inside the signed 32-bit `int` limit (`2.14 × 10^9`).

---

## 🚀 Further Exploration

- [Difference Array — GeeksforGeeks Practice](https://www.geeksforgeeks.org/problems/difference-array/1) *(Medium — apply range additions on a pre-filled array with both positive and negative values)*
- [1D Difference Array Range Update Query O(1) — GeeksforGeeks](https://www.geeksforgeeks.org/dsa/difference-array-range-update-query-o1/) *(Deep dive into in-place difference arrays on non-zero arrays)*
- [Segment Tree for Range Addition and Range Minimum Query — GeeksforGeeks](https://www.geeksforgeeks.org/dsa/segment-tree-for-range-addition-and-range-minimum-query/) *(Follow-up when updates and range queries are interleaved online)*
- **Follow-up Question:** How would your solution change if `n` were up to `10^9` while `intervals.size()` remained `10^5`? *(Hint: Use a map / coordinate compression + sweep line instead of allocating an array of size `n`.)*

---

## 📚 References

- [GeeksforGeeks Problem — Total Point Counts from Intervals](https://www.geeksforgeeks.org/problems/total-point-counts-from-intervals/1)
- [GeeksforGeeks Article — Computing Point Counts from a Set of Intervals](https://www.geeksforgeeks.org/dsa/computing-point-counts-from-a-set-of-intervals/)
- [GeeksforGeeks DSA Guide — 1D Difference Array](https://www.geeksforgeeks.org/dsa/difference-array-range-update-query-o1/)

---

## 🏷️ Tags

<div align="left">

![Prefix Sum](https://img.shields.io/badge/Prefix%20Sum-298D46?style=flat-square)
![Arrays](https://img.shields.io/badge/Arrays-1F6FEB?style=flat-square)
![Difference Array](https://img.shields.io/badge/Difference%20Array-8957E5?style=flat-square)
![Range Update](https://img.shields.io/badge/Range%20Update-D97706?style=flat-square)
![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-0F9D58?style=flat-square&logo=geeksforgeeks&logoColor=white)
![Easy](https://img.shields.io/badge/Easy-brightgreen?style=flat-square)

</div>

---

## 👨💻 Author

- [imnilesh18](https://github.com/imnilesh18)