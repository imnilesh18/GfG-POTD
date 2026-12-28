# 🟧 Sum of Subarray Ranges

[![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-298D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white)](https://www.geeksforgeeks.org/problems/sum-of-subarray-ranges--102202/1)
[![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)](https://www.geeksforgeeks.org/problems/sum-of-subarray-ranges--102202/1)
[![Accuracy](https://img.shields.io/badge/Accuracy-82.16%25-brightgreen?style=for-the-badge)](https://www.geeksforgeeks.org/problems/sum-of-subarray-ranges--102202/1)
[![Points](https://img.shields.io/badge/Points-4-blue?style=for-the-badge)](https://www.geeksforgeeks.org/problems/sum-of-subarray-ranges--102202/1)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

> ⚠️ **Educational Use Only**: This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 📋 Problem Statement

Given an integer array `arr[]`, find the **sum of the ranges** of all possible **non-empty subarrays**.

The **range** of a subarray is defined as the difference between its maximum and minimum elements:

$$\text{Range} = \max(\text{subarray}) - \min(\text{subarray})$$

> **Note:** The sum of all subarray ranges is guaranteed to fit in a **32-bit signed integer**.

---

## 🧪 Examples

### Example 1

```text
Input: arr[] = [1, 2, 3]
Output: 4
Explanation: All possible non-empty subarrays and their corresponding ranges are:
[1]       -> 1 - 1 = 0
[2]       -> 2 - 2 = 0
[3]       -> 3 - 3 = 0
[1, 2]    -> 2 - 1 = 1
[2, 3]    -> 3 - 2 = 1
[1, 2, 3] -> 3 - 1 = 2
Therefore, the sum of all subarray ranges is 0 + 0 + 0 + 1 + 1 + 2 = 4.
```

### Example 2

```text
Input: arr[] = [-32, 0, -2, 72]
Output: 318
Explanation: All possible non-empty subarrays and their corresponding ranges are:
[-32]           -> -32 - (-32) = 0
[0]             -> 0 - 0 = 0
[-2]            -> -2 - (-2) = 0
[72]            -> 72 - 72 = 0
[-32, 0]        -> 0 - (-32) = 32
[0, -2]         -> 0 - (-2) = 2
[-2, 72]        -> 72 - (-2) = 74
[-32, 0, -2]    -> 0 - (-32) = 32
[0, -2, 72]     -> 72 - (-2) = 74
[-32, 0, -2, 72]-> 72 - (-32) = 104
Therefore, the sum of all subarray ranges is 0 + 0 + 0 + 0 + 32 + 2 + 74 + 32 + 74 + 104 = 318.
```

<details>
<summary>📖 <strong>Example Breakdown (Click to expand)</strong></summary>

Let's examine **Example 1** (`arr = [1, 2, 3]`) using the **Contribution Technique**:

Instead of enumerating all $\frac{n(n+1)}{2} = 6$ subarrays individually, we separate the sum into two parts:

$$\sum (\max - \min) = \sum \max - \sum \min$$

| Element `arr[i]` | Subarrays where `arr[i]` is **Maximum** | Max Count | Subarrays where `arr[i]` is **Minimum** | Min Count |
| :--- | :--- | :---: | :--- | :---: |
| **`1`** (index 0) | `[1]` | `1` | `[1]`, `[1, 2]`, `[1, 2, 3]` | `3` |
| **`2`** (index 1) | `[2]`, `[1, 2]` | `2` | `[2]`, `[2, 3]` | `2` |
| **`3`** (index 2) | `[3]`, `[2, 3]`, `[1, 2, 3]` | `3` | `[3]` | `1` |

- **Total Max Sum**: $(1 \times 1) + (2 \times 2) + (3 \times 3) = 1 + 4 + 9 = 14$
- **Total Min Sum**: $(1 \times 3) + (2 \times 2) + (3 \times 1) = 3 + 4 + 3 = 10$
- **Subarray Ranges Sum**: $14 - 10 = \mathbf{4}$

</details>

---

## 🔒 Constraints & Expected Complexities

> - $1 \le \text{arr.size()} \le 10^5$
> - $-10^3 \le \text{arr}[i] \le 10^3$
> - **Expected Time Complexity:** $\mathcal{O}(n)$
> - **Expected Auxiliary Space:** $\mathcal{O}(n)$

---

## 💡 Solution Approaches

### 1️⃣ Approach 1: Brute Force (Nested Loops)

Generate all possible subarrays starting at index `i` and ending at index `j`, maintaining the running minimum and maximum along the way, and accumulate `currMax - currMin`. While intuitive, $\mathcal{O}(n^2)$ will exceed the time limit for $n = 10^5$.

```cpp
// Intuition: Every subarray has a minimum and a maximum element, so we can iterate over all possible subarrays and track their running min and max to sum up (max - min).
// Approach: Use two nested loops where the outer loop fixes the start index i and the inner loop extends the end index j, updating currMin and currMax in O(1) per step and adding their difference to totalSum.
// Time Complexity: O(n^2), because there are n*(n+1)/2 subarrays checked using two nested loops.
// Space Complexity: O(1), since only constant extra variables are used.
class Solution {
  public:
    int subarrayRanges(vector<int>& arr) {
        int n = arr.size();
        long long totalSum = 0; // Store total sum safely before returning int
        
        // Fix starting index of subarray
        for (int i = 0; i < n; i++) {
            int currMin = arr[i];
            int currMax = arr[i];
            
            // Extend subarray to ending index j
            for (int j = i; j < n; j++) {
                currMin = min(currMin, arr[j]); // Update subarray minimum
                currMax = max(currMax, arr[j]); // Update subarray maximum
                totalSum += (currMax - currMin); // Add current subarray range
            }
        }
        
        return (int)totalSum;
    }
};

/*
 *
 * Dry Run
 *
 * Input: arr = [1, 2, 3], n = 3
 *
 * Outer loop i = 0 (arr[0] = 1):
 * j = 0: subarray [1], currMin = 1, currMax = 1, totalSum += (1 - 1) = 0
 * j = 1: subarray [1, 2], currMin = 1, currMax = 2, totalSum += (2 - 1) = 1
 * j = 2: subarray [1, 2, 3], currMin = 1, currMax = 3, totalSum += (3 - 1) = 3
 *
 * Outer loop i = 1 (arr[1] = 2):
 * j = 1: subarray [2], currMin = 2, currMax = 2, totalSum += (2 - 2) = 3
 * j = 2: subarray [2, 3], currMin = 2, currMax = 3, totalSum += (3 - 2) = 4
 *
 * Outer loop i = 2 (arr[2] = 3):
 * j = 2: subarray [3], currMin = 3, currMax = 3, totalSum += (3 - 3) = 4
 *
 * Final Result: totalSum = 4
 *
 */
```

---

### 2️⃣ Approach 2: Optimized Monotonic Stack (Contribution Technique)

By linearity of summation, $\sum (\max - \min) = \sum \max - \sum \min$. Using monotonic stacks, we find for each index `i` the nearest smaller/greater boundaries on the left and right, allowing us to compute in $\mathcal{O}(n)$ time how many subarrays have `arr[i]` as their minimum and maximum.

```cpp
// Intuition: The sum of (max - min) across all subarrays equals (sum of all subarray maximums) - (sum of all subarray minimums), which can be computed by counting how many subarrays each element dominates as min or max.
// Approach: Use monotonic stacks to find Previous Smaller, Next Smaller or Equal, Previous Greater, and Next Greater or Equal indices for every element, then multiply each element's value by its left and right span counts to get sumMax and sumMin.
// Time Complexity: O(n), because each element is pushed onto and popped from each monotonic stack at most once.
// Space Complexity: O(n), for storing the boundary index arrays and the auxiliary stack.
class Solution {
  public:
    int subarrayRanges(vector<int>& arr) {
        int n = arr.size();
        vector<int> leftMin(n), rightMin(n), leftMax(n), rightMax(n);
        stack<int> st;
        
        // Find index of Previous Strictly Smaller element for each i
        for (int i = 0; i < n; i++) {
            while (!st.empty() && arr[st.top()] >= arr[i]) {
                st.pop();
            }
            leftMin[i] = st.empty() ? -1 : st.top();
            st.push(i);
        }
        
        while (!st.empty()) st.pop(); // Clear stack for reuse
        
        // Find index of Next Smaller or Equal element for each i
        for (int i = n - 1; i >= 0; i--) {
            while (!st.empty() && arr[st.top()] > arr[i]) {
                st.pop();
            }
            rightMin[i] = st.empty() ? n : st.top();
            st.push(i);
        }
        
        while (!st.empty()) st.pop(); // Clear stack for reuse
        
        // Find index of Previous Strictly Greater element for each i
        for (int i = 0; i < n; i++) {
            while (!st.empty() && arr[st.top()] <= arr[i]) {
                st.pop();
            }
            leftMax[i] = st.empty() ? -1 : st.top();
            st.push(i);
        }
        
        while (!st.empty()) st.pop(); // Clear stack for reuse
        
        // Find index of Next Greater or Equal element for each i
        for (int i = n - 1; i >= 0; i--) {
            while (!st.empty() && arr[st.top()] < arr[i]) {
                st.pop();
            }
            rightMax[i] = st.empty() ? n : st.top();
            st.push(i);
        }
        
        long long sumMax = 0, sumMin = 0;
        
        // Accumulate each element's total contribution to sumMax and sumMin
        for (int i = 0; i < n; i++) {
            long long minCount = 1LL * (i - leftMin[i]) * (rightMin[i] - i);
            long long maxCount = 1LL * (i - leftMax[i]) * (rightMax[i] - i);
            
            sumMin += minCount * arr[i];
            sumMax += maxCount * arr[i];
        }
        
        return (int)(sumMax - sumMin);
    }
};

/*
 *
 * Dry Run
 *
 * Input: arr = [1, 2, 3], n = 3
 *
 * Step 1: Compute Previous and Next Smaller boundaries
 * leftMin  = [-1, 0, 1]
 * rightMin = [3, 3, 3]
 *
 * Step 2: Compute Previous and Next Greater boundaries
 * leftMax  = [-1, -1, -1]
 * rightMax = [1, 2, 3]
 *
 * Step 3: Calculate contributions for each index i
 * i = 0 (arr[0] = 1): minCount = (0 - (-1)) * (3 - 0) = 3 -> sumMin += 3 * 1 = 3; maxCount = (0 - (-1)) * (1 - 0) = 1 -> sumMax += 1 * 1 = 1
 * i = 1 (arr[1] = 2): minCount = (1 - 0) * (3 - 1) = 2 -> sumMin += 2 * 2 = 4; maxCount = (1 - (-1)) * (2 - 1) = 2 -> sumMax += 2 * 2 = 4
 * i = 2 (arr[2] = 3): minCount = (2 - 1) * (3 - 2) = 1 -> sumMin += 1 * 3 = 3; maxCount = (2 - (-1)) * (3 - 2) = 3 -> sumMax += 3 * 3 = 9
 *
 * Total sumMin = 3 + 4 + 3 = 10
 * Total sumMax = 1 + 4 + 9 = 14
 * Final Result: sumMax - sumMin = 14 - 10 = 4
 *
 */
```

---

## 🔑 Key Insights

- **Algebraic Decomposition:** Breaking $\sum (\max - \min)$ into $\sum \max - \sum \min$ decouples two dependent constraints into two independent, well-known monotonic stack subproblems.
- **Handling Duplicate Elements Without Double Counting:** When duplicate values exist in `arr[]`, using **strict inequality** (`<` / `>`) on one boundary (e.g., left) and **non-strict inequality** (`<=` / `>=`) on the opposite boundary (e.g., right) guarantees that every subarray with tied extrema is uniquely attributed to a single index.
- **Intermediate Integer Overflow Prevention:** Even though the final difference `sumMax - sumMin` fits in a 32-bit signed `int`, individual sums (`sumMax` or `sumMin`) can reach up to $\approx 5 \times 10^{12}$ for $n = 10^5$ and $|\text{arr}[i]| = 10^3$. Using `long long` for intermediate sums avoids overflow.

---

## 🚀 Further Exploration

Practice these related GeeksforGeeks problems to strengthen your mastery of Monotonic Stacks and Subarray Contribution patterns:

- [Sum of Subarray Minimums](https://www.geeksforgeeks.org/problems/sum-of-subarray-minimum/1) — Direct building block for this problem.
- [Next Greater Element](https://www.geeksforgeeks.org/problems/next-larger-element-1587115620/1) — Foundational monotonic stack problem.
- [Smallest Number on Left](https://www.geeksforgeeks.org/problems/smallest-number-on-left3403/1) — Finding previous smaller boundaries in $\mathcal{O}(n)$.
- [Maximum Rectangular Area in a Histogram](https://www.geeksforgeeks.org/problems/maximum-rectangular-area-in-a-histogram-1587115620/1) — Classic left-and-right span calculation using monotonic stacks.

---

## 📚 References

- **Original Problem:** [GeeksforGeeks — Sum of Subarray Ranges](https://www.geeksforgeeks.org/problems/sum-of-subarray-ranges--102202/1)
- **Algorithmic Pattern:** Monotonic Stack & Contribution Technique

---

## 👨‍💻 Author

- **GitHub:** [imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

![Stack](https://img.shields.io/badge/Stack-blue?style=flat-square)
![Arrays](https://img.shields.io/badge/Arrays-green?style=flat-square)
![Monotonic Stack](https://img.shields.io/badge/Monotonic_Stack-purple?style=flat-square)
![Data Structures](https://img.shields.io/badge/Data_Structures-orange?style=flat-square)
![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-298D46?style=flat-square)