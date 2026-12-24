# 🟧 Longest Equal Subarray with K Increments

<div align="center">

[![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-298D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white)](https://www.geeksforgeeks.org/problems/longest-equal-subarray-with-at-most-k-increments/1)
[![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)](https://www.geeksforgeeks.org/problems/longest-equal-subarray-with-at-most-k-increments/1)
[![Accuracy](https://img.shields.io/badge/Accuracy-69.17%25-blue?style=for-the-badge)](https://www.geeksforgeeks.org/problems/longest-equal-subarray-with-at-most-k-increments/1)
[![Points](https://img.shields.io/badge/Points-4-brightgreen?style=for-the-badge)](https://www.geeksforgeeks.org/problems/longest-equal-subarray-with-at-most-k-increments/1)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

</div>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 📋 Problem Statement

Given an array `arr[]` of positive integers and an integer `k`, find the **maximum length of a contiguous subarray** whose elements can be made equal using **at most `k` increments**.

### Rules & Operations
* In **one operation**, you can increment any element of the array by `1`.
* An element can be incremented **multiple times**, provided the total number of operations across the chosen subarray does not exceed `k`.
* **Note:** You can **only increase** the elements; decrementing elements is not allowed.

---

## 🧪 Examples

### Example 1
```text
Input: arr[] = [2, 4, 8, 5, 9, 6], k = 6
Output: 3
Explanation: The subarray [8, 5, 9] can be converted into [9, 9, 9] using 5 increments (1 + 4 + 0 = 5 ≤ 6). Hence, the maximum possible length is 3.
```

### Example 2
```text
Input: arr[] = [2, 2, 4], k = 10
Output: 3
Explanation: The entire array can be converted into [4, 4, 4] using 4 increments (2 + 2 + 0 = 4 ≤ 10).
```

### Example 3
```text
Input: arr[] = [1, 2, 3, 4], k = 2
Output: 2
Explanation: The subarray [1, 2] can be converted into [2, 2] using 1 increment. No subarray of length 3 can be made equal within 2 increments.
```

<details>
<summary><b>📖 Example Breakdown (Walkthrough of Example 1)</b></summary>

Let's trace `arr[] = [2, 4, 8, 5, 9, 6]` with `k = 6`:

1. Since we can only **increment** numbers, every element in a chosen subarray `[left ... right]` must be raised to at least the **maximum element** in that subarray (`maxVal`).
2. The minimum operations needed for `[left ... right]` is:
   $$\text{Operations} = \text{maxVal} \times (\text{right} - \text{left} + 1) - \sum_{i=\text{left}}^{\text{right}} \text{arr}[i]$$
3. Evaluating key windows:
   * Window `[2, 4]` → `maxVal = 4`, `sum = 6` → `Operations = 4 × 2 - 6 = 2 ≤ 6` (Valid, length `2`)
   * Window `[2, 4, 8]` → `maxVal = 8`, `sum = 14` → `Operations = 8 × 3 - 14 = 10 > 6` (Invalid, shrink left)
   * Window `[8, 5, 9]` → `maxVal = 9`, `sum = 22` → `Operations = 9 × 3 - 22 = 5 ≤ 6` (Valid, length `3`)
   * Window `[8, 5, 9, 6]` → `maxVal = 9`, `sum = 28` → `Operations = 9 × 4 - 28 = 8 > 6` (Invalid, shrink left)
4. Maximum valid subarray length achieved is **`3`**.

</details>

---

## 🔒 Constraints & Expected Complexities

> * `1 ≤ arr.size() ≤ 10^5`
> * `1 ≤ arr[i] ≤ 10^9`
> * `0 ≤ k ≤ 10^9`
> * **Expected Time Complexity:** `O(n)`
> * **Expected Auxiliary Space:** `O(n)`

---

## 💡 Solution Approaches

### 1️⃣ Approach 1: Brute Force (Nested Loops)

#### Brief Summary
Check every possible contiguous subarray `arr[i ... j]`. While expanding `j`, maintain the running sum and the maximum element encountered so far in the subarray. Compute the required increments `maxVal * length - sum` and update the answer whenever the cost is at most `k`.

```cpp
// Intuition: To equalize any subarray using only increments, all elements must match the subarray's maximum value. We can test all subarrays and compute the cost in O(1) as we extend the right endpoint.
// Approach:
// 1. Fix a starting index i from 0 to n - 1.
// 2. Extend the ending index j from i to n - 1 while tracking running sum and maxVal.
// 3. Calculate required increments as 1LL * maxVal * (j - i + 1) - sum; if <= k, update maxLen.
// Time Complexity: O(n^2), where n is the size of arr, due to checking all O(n^2) subarrays.
// Space Complexity: O(1) auxiliary space since only scalar variables are used.

class Solution {
  public:
    int longestEqualK(vector<int>& arr, int k) {
        int n = arr.size();
        int maxLen = 0; // Stores maximum valid subarray length

        for (int i = 0; i < n; i++) {
            long long sum = 0;   // Running sum of subarray arr[i..j]
            int maxVal = 0;      // Maximum element in subarray arr[i..j]

            for (int j = i; j < n; j++) {
                sum += arr[j];
                maxVal = max(maxVal, arr[j]);

                // Operations needed to raise all elements in [i..j] to maxVal
                long long ops = 1LL * maxVal * (j - i + 1) - sum;

                if (ops <= k) {
                    maxLen = max(maxLen, j - i + 1);
                } else {
                    // Further extending j will never decrease ops
                    break;
                }
            }
        }

        return maxLen;
    }
};

/*
 *
 * Dry Run
 *
 * Input: arr = [1, 2, 3, 4], k = 2
 *
 * i = 0:
 *   j = 0: sum = 1, maxVal = 1, ops = 1 * 1 - 1 = 0 <= 2 -> maxLen = 1
 *   j = 1: sum = 3, maxVal = 2, ops = 2 * 2 - 3 = 1 <= 2 -> maxLen = 2
 *   j = 2: sum = 6, maxVal = 3, ops = 3 * 3 - 6 = 3 > 2  -> break
 *
 * i = 1:
 *   j = 1: sum = 2, maxVal = 2, ops = 2 * 1 - 2 = 0 <= 2 -> maxLen = 2
 *   j = 2: sum = 5, maxVal = 3, ops = 3 * 2 - 5 = 1 <= 2 -> maxLen = 2
 *   j = 3: sum = 9, maxVal = 4, ops = 4 * 3 - 9 = 3 > 2  -> break
 *
 * i = 2:
 *   j = 2: sum = 3, maxVal = 3, ops = 0 <= 2 -> maxLen = 2
 *   j = 3: sum = 7, maxVal = 4, ops = 4 * 2 - 7 = 1 <= 2 -> maxLen = 2
 *
 * i = 3:
 *   j = 3: sum = 4, maxVal = 4, ops = 0 <= 2 -> maxLen = 2
 *
 * Output: 2
 *
 */
```

---

### 2️⃣ Approach 2: Optimized — Sliding Window + Monotonic Deque

#### Brief Summary
Because the cost function `maxVal * windowLength - windowSum` is monotonically non-decreasing as a window expands, we can use a **Sliding Window** `[left, right]`. To retrieve `maxVal` in `O(1)` time as both `right` and `left` move forward, we maintain a **Monotonic Decreasing Deque** storing indices of candidate maximum elements.

```cpp
// Intuition: To make all elements in a contiguous subarray equal using only increments, every element must reach the maximum value in that subarray. Using a sliding window with a monotonic deque lets us track the window's maximum and total sum in O(1) amortized time.
// Approach:
// 1. Maintain a sliding window [left, right], a running windowSum, and a monotonic decreasing deque storing indices of potential maximums.
// 2. For each right index, pop smaller elements from the back of the deque, push right, and add arr[right] to windowSum.
// 3. While the required operations (1LL * arr[dq.front()] * (right - left + 1) - windowSum) exceed k, shrink the window from left and pop front of deque if it falls out of range.
// 4. Update maxLen with the valid window size (right - left + 1).
// Time Complexity: O(n), where n is the size of arr, as each element is added and removed from the window and deque at most once.
// Space Complexity: O(n) auxiliary space for the monotonic deque in the worst case (a strictly decreasing array).

class Solution {
  public:
    int longestEqualK(vector<int>& arr, int k) {
        int n = arr.size();
        deque<int> dq;           // Stores indices in decreasing order of values
        long long windowSum = 0; // Sum of elements in current window
        int left = 0;            // Left pointer of sliding window
        int maxLen = 0;          // Tracks maximum valid subarray length

        for (int right = 0; right < n; right++) {
            // Maintain decreasing order in deque
            while (!dq.empty() && arr[dq.back()] <= arr[right]) {
                dq.pop_back();
            }
            dq.push_back(right);
            windowSum += arr[right];

            // Shrink window from left while required increments exceed k
            while (1LL * arr[dq.front()] * (right - left + 1) - windowSum > k) {
                windowSum -= arr[left];
                if (dq.front() == left) {
                    dq.pop_front();
                }
                left++;
            }

            // Update maximum valid subarray length
            maxLen = max(maxLen, right - left + 1);
        }

        return maxLen;
    }
};

/*
 *
 * Dry Run
 *
 * Input: arr = [2, 4, 8, 5, 9, 6], k = 6
 * Initial: dq = [], windowSum = 0, left = 0, maxLen = 0
 *
 * right = 0 (val = 2):
 *   dq = [0], windowSum = 2
 *   ops = 2 * 1 - 2 = 0 <= 6 -> maxLen = 1
 *
 * right = 1 (val = 4):
 *   pop 0, dq = [1], windowSum = 6
 *   ops = 4 * 2 - 6 = 2 <= 6 -> maxLen = 2
 *
 * right = 2 (val = 8):
 *   pop 1, dq = [2], windowSum = 14
 *   ops = 8 * 3 - 14 = 10 > 6 -> shrink left = 0: windowSum = 12, left = 1
 *   ops = 8 * 2 - 12 = 4 <= 6 -> maxLen = 2
 *
 * right = 3 (val = 5):
 *   dq = [2, 3], windowSum = 17
 *   ops = 8 * 3 - 17 = 7 > 6 -> shrink left = 1: windowSum = 13, left = 2
 *   ops = 8 * 2 - 13 = 3 <= 6 -> maxLen = 2
 *
 * right = 4 (val = 9):
 *   pop 3, pop 2, dq = [4], windowSum = 22
 *   ops = 9 * 3 - 22 = 5 <= 6 -> maxLen = 3
 *
 * right = 5 (val = 6):
 *   dq = [4, 5], windowSum = 28
 *   ops = 9 * 4 - 28 = 8 > 6 -> shrink left = 2: windowSum = 20, left = 3
 *   ops = 9 * 3 - 20 = 7 > 6 -> shrink left = 3: windowSum = 15, left = 4
 *   ops = 9 * 2 - 15 = 3 <= 6 -> maxLen = 3
 *
 * Output: 3
 *
 */
```

---

## 🔑 Key Insights

* **Target Value is Always the Window Maximum:** Since operations only allow incrementing elements, raising elements to any value strictly greater than `maxVal` wastes operations without increasing the valid subarray length.
* **Monotonicity Enables Sliding Window:** Adding an element on the right increases required operations by `max(0, newMax - oldMax) * oldLen + (newMax - arr[right]) ≥ 0`. Shrinking from the left never increases required operations, guaranteeing sliding window validity.
* **Why Monotonic Deque Beats Multiset:** While a `std::multiset` or `std::map` solves window maximum queries in `O(n log n)`, a monotonic decreasing `std::deque` maintains the sliding window maximum in `O(1)` amortized time per step, achieving optimal `O(n)` runtime.
* **Overflow Prevention:** With `arr[i] ≤ 10^9` and `n ≤ 10^5`, `maxVal * windowLength` can reach `10^14`, exceeding 32-bit signed `int` limits (`~2.14 × 10^9`). Multiplying by `1LL` and storing `windowSum` as `long long` prevents integer overflow.

---

## 🚀 Further Exploration

* [Sliding Window Maximum (Maximum of all subarrays of size K)](https://www.geeksforgeeks.org/problems/maximum-of-all-subarrays-of-size-k3101/1) — Practice the core monotonic deque technique.
* [Longest Subarray with Absolute Diff Less Than or Equal to Limit](https://www.geeksforgeeks.org/problems/longest-subarray-with-absolute-diff-less-than-or-equal-to-limit/1) — Combines sliding window with both min and max monotonic deques.
* [Max Consecutive Ones III](https://www.geeksforgeeks.org/problems/maximize-number-of-1s0905/1) — Classic sliding window with a budget of `k` modifications.
* **Follow-up Challenge:** How would the solution change if the array elements were **not required to be contiguous** (i.e., you could pick any subset of elements)? *(Hint: Sort the array first, then apply a simple two-pointer sliding window without needing a deque!)*

---

## 📚 References

* [GeeksforGeeks Problem: Longest Equal Subarray with K Increments](https://www.geeksforgeeks.org/problems/longest-equal-subarray-with-at-most-k-increments/1)
* [GeeksforGeeks Article: Sliding Window Maximum (Monotonic Queue)](https://www.geeksforgeeks.org/sliding-window-maximum-maximum-of-all-subarrays-of-size-k/)

---

## 👨‍💻 Author

* **GitHub:** [imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

![Sliding Window](https://img.shields.io/badge/Sliding%20Window-blue?style=flat-square)
![Deque](https://img.shields.io/badge/Deque-purple?style=flat-square)
![Arrays](https://img.shields.io/badge/Arrays-teal?style=flat-square)
![Monotonic Queue](https://img.shields.io/badge/Monotonic%20Queue-orange?style=flat-square)
![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-298D46?style=flat-square)