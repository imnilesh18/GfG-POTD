# 🟧 Minimize the Heights

[![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-298D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white)](https://www.geeksforgeeks.org/problems/minimize-the-heights3351/1)
[![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)](https://www.geeksforgeeks.org/problems/minimize-the-heights3351/1)
[![Accuracy](https://img.shields.io/badge/Accuracy-15.06%25-blue?style=for-the-badge)](https://www.geeksforgeeks.org/problems/minimize-the-heights3351/1)
[![Points](https://img.shields.io/badge/Points-4-brightgreen?style=for-the-badge)](https://www.geeksforgeeks.org/problems/minimize-the-heights3351/1)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 📋 Problem Statement

Given an array `arr[]` representing the heights of `n` towers and a positive integer `k`. For each tower, perform **exactly one** of the following operations **exactly once**:

1. **Increase** its height by `k` (`arr[i] + k`), or
2. **Decrease** its height by `k` (`arr[i] - k`).

After performing the operation on every tower, **the height of any tower must not become negative**.

Return the **minimum possible difference** between the heights of the tallest and the shortest towers after modifying all the towers.

---

## 🧪 Examples

### Example 1
```text
Input: k = 2, arr[] = [1, 5, 8, 10]
Output: 5
Explanation: The array can be modified as [1+k, 5-k, 8-k, 10-k] = [3, 3, 6, 8]. 
The difference between the largest and the smallest is 8 - 3 = 5.
```

### Example 2
```text
Input: k = 3, arr[] = [3, 9, 12, 16, 20]
Output: 11
Explanation: The array can be modified as [3+k, 9+k, 12-k, 16-k, 20-k] = [6, 12, 9, 13, 17]. 
The difference between the largest and the smallest is 17 - 6 = 11.
```

<details>
<summary>📖 <b>Example Breakdown (Test Case 1)</b></summary>

Given `k = 2` and `arr[] = [1, 5, 8, 10]`:
- **Initial State:** Sorted heights are `[1, 5, 8, 10]`. Current max difference = `10 - 1 = 9`.
- **Goal:** Pull smaller towers up (`+2`) and push taller towers down (`-2`) to bring all heights closer together without letting any height drop below `0`.
- **Partition between index `0` and `1`:**
  - Left side `[1]` gets `+2` $\rightarrow$ `[3]`
  - Right side `[5, 8, 10]` gets `-2` $\rightarrow$ `[3, 6, 8]`
- **Resulting Array:** `[3, 3, 6, 8]`
  - Minimum height = `min(1 + 2, 5 - 2) = 3`
  - Maximum height = `max(10 - 2, 1 + 2) = 8`
  - Minimum difference = `8 - 3 = 5`

</details>

---

## 🔒 Constraints

> - $1 \le k, \text{arr}[i] \le 10^7$
> - $1 \le \text{arr.size()} \le 10^5$
> - **Expected Time Complexity:** $\mathcal{O}(n \log n)$
> - **Expected Auxiliary Space:** $\mathcal{O}(1)$

---

## 💡 Solution Approaches

### 1. Brute Force Approach (Recursion / Backtracking)

- **Intuition:** Every tower has two independent choices: either add `k` or subtract `k`. Exploring all $2^n$ valid combinations (where no tower height becomes negative) and tracking the minimum `(maxHeight - minHeight)` guarantees the optimal result, though it causes Time Limit Exceeded (TLE) for $n \le 10^5$.
- **Time Complexity:** $\mathcal{O}(2^n)$ — Two choices per element across $n$ towers.
- **Space Complexity:** $\mathcal{O}(n)$ — Recursion stack depth.

---

### 2. Optimized Approach (Sorting + Greedy Partitioning)

- **Intuition:** To minimize the spread between the tallest and shortest towers, smaller towers should be increased by `k` while taller towers should be decreased by `k`. Once the array is sorted, the optimal choice always splits the array at some index `i` such that elements `0...i` are increased by `k` and elements `i+1...n-1` are decreased by `k`.

#### 💻 C++ Implementation

```cpp
// Intuition: Sorting lets us minimize the height range by adding k to smaller towers and subtracting k from taller towers.
// Approach: Sort the array, initialize ans with arr[n-1] - arr[0], then test every valid split index i where left elements get +k and right elements get -k.
// Time Complexity: O(n log n) due to sorting the array, followed by a single O(n) linear scan.
// Space Complexity: O(1) auxiliary space (ignoring the in-place sorting stack space).

class Solution {
  public:
    int getMinDiff(vector<int> &arr, int k) {
        int n = arr.size();
        // Sort heights to evaluate contiguous prefix (+k) and suffix (-k) partitions
        sort(arr.begin(), arr.end());
        
        // Baseline difference if all towers move in the same direction
        int ans = arr[n - 1] - arr[0];
        
        // Boundary candidates after shifting ends inward
        int smallest = arr[0] + k;
        int largest = arr[n - 1] - k;
        
        int minH, maxH;
        
        // Test splitting at every index i: [0..i] get +k, [i+1..n-1] get -k
        for (int i = 0; i < n - 1; i++) {
            // Skip split if subtracting k causes a negative tower height
            if (arr[i + 1] - k < 0) continue;
            
            // New min is either the lifted first element or the lowered element at i+1
            minH = min(smallest, arr[i + 1] - k);
            // New max is either the lowered last element or the lifted element at i
            maxH = max(largest, arr[i] + k);
            
            // Update the minimum possible height difference
            ans = min(ans, maxH - minH);
        }
        
        return ans;
    }
};

/*
 *
 * Dry Run
 *
 * Input: k = 2, arr = [1, 5, 8, 10]
 * n = 4
 *
 * Step 1: Sort array -> arr = [1, 5, 8, 10]
 * Initial ans = 10 - 1 = 9
 * smallest = 1 + 2 = 3
 * largest = 10 - 2 = 8
 *
 * Step 2: Iterate i from 0 to 2
 *
 * i = 0:
 * arr[1] - k = 5 - 2 = 3 (valid, >= 0)
 * minH = min(3, 5 - 2) = 3
 * maxH = max(8, 1 + 2) = 8
 * ans = min(9, 8 - 3) = 5
 *
 * i = 1:
 * arr[2] - k = 8 - 2 = 6 (valid, >= 0)
 * minH = min(3, 8 - 2) = 3
 * maxH = max(8, 5 + 2) = 8
 * ans = min(5, 8 - 3) = 5
 *
 * i = 2:
 * arr[3] - k = 10 - 2 = 8 (valid, >= 0)
 * minH = min(3, 10 - 2) = 3
 * maxH = max(8, 8 + 2) = 10
 * ans = min(5, 10 - 3) = 5
 *
 * Final Output: 5
 *
 */
```

---

## 🔑 Key Insights

1. **Why a Single Partition Point Works:** In a sorted array, if an element at index `i` gets `+k` and an element at `j > i` gets `-k`, we never want `j` to get `+k` while `i` gets `-k`, because that would only widen the gap between them. Therefore, there is always an optimal pivot `i` where all elements to its left are increased by `k` and all elements to its right are decreased by `k`.
2. **Only Four Extremes Matter:** Once the array is split at `i`, the elements `arr[0..i] + k` are monotonically non-decreasing (so their min is `arr[0] + k` and max is `arr[i] + k`), and `arr[i+1..n-1] - k` are also monotonically non-decreasing (so their min is `arr[i+1] - k` and max is `arr[n-1] - k`). Thus, only these four values can ever be the global minimum or maximum.
3. **Non-Negative Guard:** Since the array is sorted, checking `arr[i + 1] - k < 0` is sufficient to ensure no tower in the suffix `[i+1..n-1]` becomes negative when decreased by `k`.

---

## 🚀 Further Exploration

- **Minimize the Heights I:** Solve the variant where tower heights **are allowed** to become negative after subtracting `k` (simply remove the `if (arr[i + 1] - k < 0) continue;` check).
- **Chocolate Distribution Problem:** Another classic sorting + sliding window/partitioning problem minimizing `max - min`.
- **Smallest Range Covering Elements from K Lists:** Generalization of minimizing the range across multiple sorted sequences.

---

## 📚 References

- [GeeksforGeeks Problem: Minimize the Heights](https://www.geeksforgeeks.org/problems/minimize-the-heights3351/1)
- [Greedy Algorithms — GeeksforGeeks](https://www.geeksforgeeks.org/greedy-algorithms/)

---

## 👨‍💻 Author

- **Nilesh** — [@imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

![Arrays](https://img.shields.io/badge/Topic-Arrays-blue?style=flat-square)
![Greedy](https://img.shields.io/badge/Topic-Greedy-green?style=flat-square)
![Sorting](https://img.shields.io/badge/Topic-Sorting-purple?style=flat-square)
![Microsoft](https://img.shields.io/badge/Company-Microsoft-00A4EF?style=flat-square&logo=microsoft)
![Adobe](https://img.shields.io/badge/Company-Adobe-FF0000?style=flat-square&logo=adobe)
![GeeksforGeeks](https://img.shields.io/badge/Platform-GeeksforGeeks-298D46?style=flat-square&logo=geeksforgeeks)
