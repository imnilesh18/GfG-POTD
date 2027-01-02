# 🟧 Subarrays with Max in Range

<div align="center">

[![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-298D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white)](https://www.geeksforgeeks.org/problems/number-of-subarrays-with-maximum-values-in-given-range5949/1)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-FFA116?style=for-the-badge)
![Accuracy](https://img.shields.io/badge/Accuracy-52.5%25-brightgreen?style=for-the-badge)
![Points](https://img.shields.io/badge/Points-4-blue?style=for-the-badge)
![Submissions](https://img.shields.io/badge/Submissions-40K%2B-informational?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-purple?style=for-the-badge)

</div>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the [GeeksforGeeks problem](https://www.geeksforgeeks.org/problems/number-of-subarrays-with-maximum-values-in-given-range5949/1).

---

## 📋 Table of Contents

- [Problem Statement](#-problem-statement)
- [Examples](#-examples)
- [Constraints](#-constraints)
- [Solution Approaches](#-solution-approaches)
  - [1. Brute Force Approach (Nested Subarray Scan)](#1-brute-force-approach-nested-subarray-scan)
  - [2. Optimized Approach (Single-Pass Two-Pointer / Sliding Window)](#2-optimized-approach-single-pass-two-pointer--sliding-window)
- [Complexity Comparison](#-complexity-comparison)
- [Key Insights](#-key-insights)
- [Further Exploration](#-further-exploration)
- [References](#-references)
- [Tags](#-tags)
- [Author](#-author)
- [License](#-license)

---

## 📌 Problem Statement

Given an integer array `arr[]` and two integers `l` and `r`, find the total number of contiguous **subarrays** whose **maximum element** lies in the inclusive range **`[l, r]`** (i.e., `l <= max(subarray) <= r`).

### Expected Complexities
- **Time Complexity:** `O(n)`
- **Auxiliary Space:** `O(1)`

---

## 🧪 Examples

### Example 1
```text
Input: arr[] = [1, 2, 3, 4, 5], l = 2, r = 5
Output: 14
Explanation: Valid subarrays are: [2], [3], [4], [5], [1, 2], [2, 3], [3, 4], [4, 5],
[1, 2, 3], [2, 3, 4], [3, 4, 5], [1, 2, 3, 4], [2, 3, 4, 5], [1, 2, 3, 4, 5].
```

### Example 2
```text
Input: arr[] = [3, 1, 6, 4], l = 3, r = 6
Output: 9
Explanation: Valid subarrays are: [3], [6], [4], [3, 1], [1, 6], [6, 4],
[3, 1, 6], [1, 6, 4], [3, 1, 6, 4].
```

### Example 3
```text
Input: arr[] = [1, 2, 3, 4], l = 5, r = 7
Output: 0
Explanation: There is no subarray where the maximum is at least 5 and at most 7.
```

<details>
<summary><b>📖 Example Breakdown — Walkthrough of Example 2 (<code>arr[] = [3, 1, 6, 4], l = 3, r = 6</code>)</b></summary>

<br>

Let us classify every element relative to the range `[3, 6]`:
- **Valid range element (`3 <= x <= 6`):** Can act as the maximum of a valid subarray (`3`, `6`, `4`).
- **Small element (`x < 3`):** Can be included inside a valid subarray as long as at least one valid range element is also present (`1`).
- **Breaker element (`x > 6`):** Cannot appear anywhere in a valid subarray because it pushes the subarray maximum above `r` (none in this example).

Now count all valid subarrays ending at each index `i` while keeping `start = 0` and tracking `lastValid`:

| Index `i` | `arr[i]` | Category | `start` | `lastValid` | Valid Subarrays Ending at `i` | Added Count (`lastValid - start + 1`) | Running Total |
| :---: | :---: | :--- | :---: | :---: | :--- | :---: | :---: |
| `0` | `3` | In `[3, 6]` | `0` | `0` | `[3]` | `0 - 0 + 1 = 1` | `1` |
| `1` | `1` | `< 3` | `0` | `0` | `[3, 1]` | `0 - 0 + 1 = 1` | `2` |
| `2` | `6` | In `[3, 6]` | `0` | `2` | `[3, 1, 6]`, `[1, 6]`, `[6]` | `2 - 0 + 1 = 3` | `5` |
| `3` | `4` | In `[3, 6]` | `0` | `3` | `[3, 1, 6, 4]`, `[1, 6, 4]`, `[6, 4]`, `[4]` | `3 - 0 + 1 = 4` | `9` |

**Why does `lastValid - start + 1` work at index `1` (`arr[1] = 1`)?**  
- Subarrays ending at index `1` starting from `start = 0` are `[3, 1]` (starts at `0`) and `[1]` (starts at `1`).
- `[1]` has maximum `1 < 3`, so it is invalid.
- Only subarrays starting at or before `lastValid = 0` include `3` and achieve a maximum in `[3, 6]`. Thus, there is `0 - 0 + 1 = 1` valid subarray (`[3, 1]`).

</details>

---

## 🔒 Constraints

> - `1 ≤ arr.size() ≤ 5 * 10^4`
> - `1 ≤ arr[i] ≤ 10^8`
> - `1 ≤ l ≤ r`
> - `r ≤ 10^8`

---

## 💡 Solution Approaches

### 1. Brute Force Approach (Nested Subarray Scan)

#### Summary & Intuition
Generate every possible subarray `arr[i..j]` using two nested loops while maintaining the running maximum `maxVal` of the current subarray:
- If `maxVal > r`, we can immediately `break` out of the inner loop because adding more elements to the right will never decrease the maximum below `r`.
- If `l <= maxVal <= r`, increment the valid subarray counter.

#### C++ Implementation
```cpp
// Intuition: Check every possible subarray, maintain its running maximum, and count it if the maximum lies within [l, r].
// Approach: Fix each starting index i and expand ending index j from i to n - 1 while updating maxVal. Break early if maxVal exceeds r; otherwise increment count whenever maxVal is at least l.
// Time Complexity: O(n^2), where n is the size of arr, due to nested loops checking all O(n^2) subarrays in the worst case.
// Space Complexity: O(1), since only constant extra variables are used.
class Solution {
  public:
    int countSubarrays(vector<int>& arr, int l, int r) {
        // code here - evaluate all subarrays and count those with max in [l, r]
        int n = arr.size();
        int count = 0;

        for (int i = 0; i < n; i++) {
            int maxVal = 0; // Tracks maximum element in subarray arr[i..j]
            for (int j = i; j < n; j++) {
                maxVal = max(maxVal, arr[j]); // Update running maximum

                if (maxVal > r) {
                    break; // Extending further cannot reduce maxVal back into [l, r]
                }
                if (maxVal >= l) {
                    count++; // Subarray arr[i..j] has maximum in [l, r]
                }
            }
        }

        return count;
    }
};

/*
*
* Dry Run
*
* Input: arr[] = [3, 1, 6, 4], l = 3, r = 6
*
* i = 0 (arr[0] = 3):
* j = 0 -> maxVal = 3 (in [3, 6]) -> count = 1
* j = 1 -> maxVal = 3 (in [3, 6]) -> count = 2
* j = 2 -> maxVal = 6 (in [3, 6]) -> count = 3
* j = 3 -> maxVal = 6 (in [3, 6]) -> count = 4
*
* i = 1 (arr[1] = 1):
* j = 1 -> maxVal = 1 (< 3) -> count = 4
* j = 2 -> maxVal = 6 (in [3, 6]) -> count = 5
* j = 3 -> maxVal = 6 (in [3, 6]) -> count = 6
*
* i = 2 (arr[2] = 6):
* j = 2 -> maxVal = 6 (in [3, 6]) -> count = 7
* j = 3 -> maxVal = 6 (in [3, 6]) -> count = 8
*
* i = 3 (arr[3] = 4):
* j = 3 -> maxVal = 4 (in [3, 6]) -> count = 9
*
* Output: 9
*
*/
```

---

### 2. Optimized Approach (Single-Pass Two-Pointer / Sliding Window)

#### Summary & Intuition
Any element strictly greater than `r` acts as a **hard wall** — no valid subarray can ever include it. Within each valid segment of elements `<= r`, a subarray ending at index `i` is valid if and only if:
1. It starts at or after `start` (the index right after the most recent element `> r`), ensuring `max <= r`.
2. It includes at least one element in `[l, r]`, which means its starting index cannot exceed `lastValid` (the most recent index where `l <= arr[idx] <= r`).

Therefore, whenever `lastValid != -1`, the valid starting indices for subarrays ending at `i` are every index in `[start, lastValid]`, giving **`lastValid - start + 1`** valid subarrays!

#### C++ Implementation
```cpp
// Intuition: A subarray ending at index i has maximum in [l, r] if it contains no element > r and includes at least one element in [l, r].
// Approach: Maintain two pointers: start (index after the last element > r) and lastValid (index of the latest element in [l, r]). Scan the array once; reset both when arr[i] > r, update lastValid when l <= arr[i] <= r, and add (lastValid - start + 1) whenever lastValid != -1.
// Time Complexity: O(n), where n is the size of arr, because the array is traversed in a single linear pass.
// Space Complexity: O(1), since only a fixed number of integer variables are used.
class Solution {
  public:
    int countSubarrays(vector<int>& arr, int l, int r) {
        // code here - single-pass sliding window tracking valid start and latest in-range index
        int n = arr.size();
        int count = 0;
        int start = 0;      // Left boundary after the most recent element > r
        int lastValid = -1; // Index of the most recent element within [l, r]

        for (int i = 0; i < n; i++) {
            if (arr[i] > r) {
                start = i + 1;  // Element exceeds r; start a fresh valid window
                lastValid = -1; // Reset latest valid element tracker
            } else if (arr[i] >= l) {
                lastValid = i;  // arr[i] is within [l, r], so update lastValid
            }

            if (lastValid != -1) {
                count += (lastValid - start + 1); // Add all valid subarrays ending at index i
            }
        }

        return count;
    }
};

/*
*
* Dry Run
*
* Input: arr[] = [3, 1, 6, 4], l = 3, r = 6
* Initial: count = 0, start = 0, lastValid = -1
*
* i = 0, arr[0] = 3 -> in [3, 6] -> lastValid = 0 -> count += (0 - 0 + 1) = 1
* i = 1, arr[1] = 1 -> < 3 -> lastValid remains 0 -> count += (0 - 0 + 1) = 2
* i = 2, arr[2] = 6 -> in [3, 6] -> lastValid = 2 -> count += (2 - 0 + 1) = 5
* i = 3, arr[3] = 4 -> in [3, 6] -> lastValid = 3 -> count += (3 - 0 + 1) = 9
*
* Output: 9
*
*/
```

---

## 📊 Complexity Comparison

| Approach | Time Complexity | Auxiliary Space | Passes | Handles `n = 5 * 10^4`? |
| :--- | :---: | :---: | :---: | :---: |
| **Brute Force (Nested Loops)** | `O(n²)` | `O(1)` | Nested | ❌ Risk of TLE |
| **Optimized (Two-Pointer Window)** | **`O(n)`** | **`O(1)`** | **Single Pass** | ✅ Optimal |

---

## 🔑 Key Insights

- **Three-Way Element Classification:** Every element in `arr[]` falls into exactly one of three roles:
  1. `arr[i] > r`: **Window Breaker** — resets `start = i + 1` and `lastValid = -1`.
  2. `l <= arr[i] <= r`: **Anchor Element** — satisfies both bounds and updates `lastValid = i`.
  3. `arr[i] < l`: **Neutral Filler** — extends existing valid subarrays without creating new ones on its own (`lastValid` stays unchanged).
- **Alternative Prefix Decomposition Trick:** You can also solve this in `O(n)` time and `O(1)` space via inclusion-exclusion:
  $$\text{Count}(\max \in [l, r]) = \text{Count}(\max \le r) - \text{Count}(\max \le l - 1)$$
  where $\text{Count}(\max \le K)$ simply sums contiguous run lengths of elements $\le K$. The single-pass two-pointer solution above computes the exact same answer in **one pass** instead of two.
- **Overflow Check:** With `n ≤ 5 × 10^4`, the maximum possible number of subarrays is $\frac{50000 \times 50001}{2} = 1,250,025,000$, which fits safely inside a 32-bit signed `int` (`2,147,483,647`).

---

## 🚀 Further Exploration

- **[LeetCode 795 — Number of Subarrays with Bounded Maximum](https://leetcode.com/problems/number-of-subarrays-with-bounded-maximum/):** Direct counterpart of this problem on LeetCode.
- **[GeeksforGeeks — Count Subarrays with Maximum Element Greater than K](https://www.geeksforgeeks.org/count-subarrays-whose-maximum-element-is-greater-than-k/):** Practice complementary subarray counting using total subarrays minus subarrays with `max <= K`.
- **[LeetCode 2444 — Count Subarrays With Fixed Bounds](https://leetcode.com/problems/count-subarrays-with-fixed-bounds/):** Extension where **both** the minimum (`minK`) and maximum (`maxK`) of the subarray must match exact bounds simultaneously.

---

## 📚 References

- [GeeksforGeeks Problem: Subarrays with Max in Range](https://www.geeksforgeeks.org/problems/number-of-subarrays-with-maximum-values-in-given-range5949/1)
- [GeeksforGeeks Editorial: Number of subarrays with maximum values in given range](https://www.geeksforgeeks.org/number-subarrays-maximum-values-given-range/)

---

## 🏷️ Tags

`#GeeksforGeeks` `#Medium` `#CPP` `#Arrays` `#SlidingWindow` `#TwoPointers` `#Subarrays` `#DSA`

---

## 👨💻 Author

- [imnilesh18](https://github.com/imnilesh18)