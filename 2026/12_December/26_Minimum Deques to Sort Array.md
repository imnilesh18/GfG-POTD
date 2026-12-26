# 🟧 Minimum Deques to Sort Array

<div align="center">

[![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-POTD-2F8D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white)](https://www.geeksforgeeks.org/problems/minimum-deques-to-sort-an-array/1)
[![Difficulty: Medium](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)](https://www.geeksforgeeks.org/problems/minimum-deques-to-sort-an-array/1)
[![Accuracy](https://img.shields.io/badge/Accuracy-67.33%25-brightgreen?style=for-the-badge)](https://www.geeksforgeeks.org/problems/minimum-deques-to-sort-an-array/1)
[![Submissions](https://img.shields.io/badge/Submissions-8K%2B-blue?style=for-the-badge)](https://www.geeksforgeeks.org/problems/minimum-deques-to-sort-an-array/1)
[![Points: 4](https://img.shields.io/badge/Points-4-informational?style=for-the-badge)](https://www.geeksforgeeks.org/problems/minimum-deques-to-sort-an-array/1)
[![Language: C++](https://img.shields.io/badge/Language-C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](#solution-approaches)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](#license)

</div>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 📋 Problem Statement

Given an array `arr[]` of **distinct integers**, find the **minimum number of deques** required to arrange all elements in strictly increasing order under the following rules:

1. Process the elements of `arr[]` strictly **from left to right**.
2. Each element must be inserted at either the **front** or the **back** of any existing deque, **or** into a **new empty deque**.
3. Once inserted, an element **cannot be moved or removed**.
4. After processing all elements, **each deque** must contain its elements in **increasing order** (from front to back).
5. The deques can be arranged in some order such that **concatenating them** yields the fully sorted array.

| Attribute | Details |
| :--- | :--- |
| **Problem Link** | [Minimum Deques to Sort Array — GeeksforGeeks](https://www.geeksforgeeks.org/problems/minimum-deques-to-sort-an-array/1) |
| **Difficulty** | **Medium** |
| **Accuracy** | `67.33%` |
| **Submissions** | `8K+` |
| **Points** | `4` |
| **Expected Time Complexity** | `O(n log n)` |
| **Expected Auxiliary Space** | `O(n)` |
| **Topic Tags** | `Sorting`, `Greedy`, `Deque`, `Arrays` |

---

## 🧪 Examples

### Example 1

```text
Input:  arr[] = [3, 6, 0, 9, 5, 4]
Output: 2
Explanation:
After inserting 3, 6, 0, 9, a single deque holds [0, 3, 6, 9].
Next comes 5, which cannot be placed at either end while keeping the deque sorted.
So one deque is not enough. We can arrange the elements into two deques:
[0, 3] and [4, 5, 6, 9] (or [0, 3, 4] and [5, 6, 9]).
Concatenating them yields [0, 3, 4, 5, 6, 9]. Hence, the answer is 2.
```

### Example 2

```text
Input:  arr[] = [50, 45, 55, 60, 65, 40, 70, 35, 30, 75]
Output: 1
Explanation:
All elements can be inserted into a single deque to obtain
[30, 35, 40, 45, 50, 55, 60, 65, 70, 75].
Hence, only 1 deque is required.
```

<details>
<summary><b>📖 Example Breakdown — Visualizing the V-Shape Property</b></summary>

<br>

Pair each element with its original index `(value, original_index)` and **sort by `value` ascending**.

#### Trace for Example 1: `arr[] = [3, 6, 0, 9, 5, 4]`

| Sorted Value | `0` | `3` | `4` | `5` | `6` | `9` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Original Index (`pos`)** | `2` | `0` | `5` | `4` | `1` | `3` |

Now look at the sequence of original indices:

```text
pos = [2, 0, 5, 4, 1, 3]
       \ / \   \ / \
        ↓   ↑   ↓   ↑
      [2, 0, 5] [4, 1, 3]
      Deque 1   Deque 2
```

- **Deque 1 (`{0, 3, 4}`):** Indices are `[2, 0, 5]` → strictly decreases (`2 > 0`), then strictly increases (`0 < 5`) → valid **V-shape**!
  - `3` (idx `0`) arrives first → `[3]`
  - `0` (idx `2`) arrives next (`0 < 3`) → pushed to **front** → `[0, 3]`
  - `4` (idx `5`) arrives last (`4 > 3`) → pushed to **back** → `[0, 3, 4]`
- **Break between `4` (idx `5`) and `5` (idx `4`):** After going **up** (`0 → 5`), `pos` drops back **down** (`5 → 4`). A single deque cannot accept an element between two ends once the trend reverses downward again, so **Deque 2** starts at `5`!
- **Deque 2 (`{5, 6, 9}`):** Indices are `[4, 1, 3]` → strictly decreases (`4 > 1`), then strictly increases (`1 < 3`) → valid **V-shape**!
  - `6` (idx `1`) arrives first → `[6]`
  - `9` (idx `3`) arrives next (`9 > 6`) → pushed to **back** → `[6, 9]`
  - `5` (idx `4`) arrives last (`5 < 6`) → pushed to **front** → `[5, 6, 9]`
- Concatenating Deque 1 + Deque 2 gives `[0, 3, 4, 5, 6, 9]`. **Minimum deques = `2`!**

#### Trace for Example 2: `arr[] = [50, 45, 55, 60, 65, 40, 70, 35, 30, 75]`

| Sorted Value | `30` | `35` | `40` | `45` | `50` | `55` | `60` | `65` | `70` | `75` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Original Index (`pos`)** | `8` | `7` | `5` | `1` | `0` | `2` | `3` | `4` | `6` | `9` |

`pos = [8, 7, 5, 1, 0, 2, 3, 4, 6, 9]`

- Strictly **decreasing** from `8 → 7 → 5 → 1 → 0` (pushed to **front** in order `45, 40, 35, 30`)
- Strictly **increasing** from `0 → 2 → 3 → 4 → 6 → 9` (pushed to **back** in order `55, 60, 65, 70, 75`)
- The entire array forms **one single V-shape** with pivot `50` (index `0`) → **Minimum deques = `1`!**

</details>

---

## 🔒 Constraints

> - `1 ≤ arr.size() ≤ 10^5`
> - `0 ≤ arr[i] ≤ 10^9`
> - **All elements of `arr` are distinct.**
> - **Expected Time Complexity:** `O(n log n)`
> - **Expected Auxiliary Space:** `O(n)`

---

## 💻 Solution Approaches

### Core Idea: The V-Shape Characterization

Because every deque must stay sorted in increasing order and concatenating the deques produces the final sorted array:
- Every deque must contain a **contiguous subarray** of the **sorted** values `s[l..r]`.
- Let `pos[k]` be the original index of sorted element `s[k]`.
- The very first element placed into that deque is some pivot `s[m]` (`l ≤ m ≤ r`), which has the **smallest original index** in `[l..r]`.
- Elements **smaller** than `s[m]` (`s[m-1], s[m-2], ..., s[l]`) must be pushed to the **front** in decreasing order of value, so their original indices must strictly increase as we move left: `pos[l] > pos[l+1] > ... > pos[m]`.
- Elements **larger** than `s[m]` (`s[m+1], s[m+2], ..., s[r]`) must be pushed to the **back** in increasing order of value, so their original indices must strictly increase as we move right: `pos[m] < pos[m+1] < ... < pos[r]`.

Therefore, a contiguous slice `s[l..r]` fits inside **one single deque** **if and only if** `pos[l..r]` forms a **V-shape** (strictly decreasing, then strictly increasing—where either arm may be empty).

---

### Approach 1: Brute Force (Partition DP over V-Shaped Subarrays)

First sort `(value, index)` pairs to construct `pos[]`. Then use Dynamic Programming where `dp[i]` stores the minimum number of deques needed for `pos[0..i]`. For each ending index `i`, try every starting index `j ≤ i` and check whether `pos[j..i]` forms a valid V-shape. This directly validates the V-shape formulation, though checking every subarray takes `O(n^3)` time and exceeds the time limit for `n = 10^5`.

```cpp
// Intuition: After sorting elements by value and keeping their original indices in pos[], each deque corresponds to a contiguous V-shaped subarray (strictly decreasing then strictly increasing). We can use DP to try all possible V-shaped blocks ending at each position i and take the minimum count.
// Approach:
// 1. Pair each element with its original index and sort by value ascending.
// 2. Extract the original indices into a vector pos[] of size n.
// 3. Define dp[i] as the minimum number of deques needed to cover pos[0..i].
// 4. For each i from 0 to n - 1 and every j from 0 to i, check if pos[j..i] forms a V-shape via isVShape().
// 5. If valid, update dp[i] = min(dp[i], (j > 0 ? dp[j - 1] : 0) + 1).
// 6. Return dp[n - 1].
// Time Complexity: O(n^3) because there are O(n^2) subarrays (j, i) and each isVShape check takes up to O(n) time (sorting takes O(n log n)).
// Space Complexity: O(n) to store indexed pairs, pos[], and the dp[] array.
class Solution {
  private:
    bool isVShape(const vector<int>& pos, int l, int r) {
        int i = l;
        while (i + 1 <= r && pos[i] > pos[i + 1]) {
            i++;                                // Walk down descending arm
        }
        while (i + 1 <= r && pos[i] < pos[i + 1]) {
            i++;                                // Walk up ascending arm
        }
        return i == r;                          // Valid V-shape if end reached
    }

  public:
    int minDeques(vector<int>& arr) {
        // code here - partition sorted indices into minimum V-shaped blocks using DP
        int n = arr.size();
        vector<pair<int, int>> indexed;
        indexed.reserve(n);

        for (int i = 0; i < n; i++) {
            indexed.push_back({arr[i], i});     // Pair value with original index
        }

        sort(indexed.begin(), indexed.end());   // Sort by value ascending

        vector<int> pos(n);
        for (int i = 0; i < n; i++) {
            pos[i] = indexed[i].second;         // Extract sorted-order indices
        }

        vector<int> dp(n, n);                   // dp[i] = min deques for pos[0..i]
        for (int i = 0; i < n; i++) {
            for (int j = 0; j <= i; j++) {      // Try last deque covering [j..i]
                if (isVShape(pos, j, i)) {
                    int prev = (j > 0) ? dp[j - 1] : 0;
                    dp[i] = min(dp[i], prev + 1);
                }
            }
        }

        return dp[n - 1];
    }
};

/*
*
* Dry Run
*
* Input: arr = [3, 6, 0, 9, 5, 4]
* indexed after sorting: (0,2), (3,0), (4,5), (5,4), (6,1), (9,3)
* pos = [2, 0, 5, 4, 1, 3]
*
* i = 0: [2] is V-shape -> dp[0] = 1
* i = 1: [2, 0] is V-shape -> dp[1] = 1
* i = 2: [2, 0, 5] is V-shape -> dp[2] = 1
* i = 3: [2, 0, 5, 4] is NOT V-shape; [0, 5, 4] is NOT V-shape; [5, 4] is V-shape -> dp[3] = dp[1] + 1 = 2
* i = 4: [5, 4, 1] is V-shape -> dp[4] = dp[1] + 1 = 2
* i = 5: [5, 4, 1, 3] is V-shape -> dp[5] = dp[1] + 1 = 2
*
* Output: dp[5] = 2
*
*/
```

---

### Approach 2: Optimal (Sorting + Greedy V-Shape Partitioning)

Since every contiguous subarray of a V-shape is itself a V-shape, **greedily extending the current deque as far right as possible** is always globally optimal: if an optimal split ends the first deque earlier, pulling the boundary forward only shortens the remaining suffix (which can never increase the number of deques needed). So after sorting `(arr[i], i)`, we simply scan left to right tracking whether we are in the **decreasing** arm or the **increasing** arm—and start a new deque only when an **increasing** trend drops back **down**.

```cpp
// Intuition: After sorting elements by value while keeping their original indices, each deque forms a contiguous V-shape (strictly decreasing, then strictly increasing) in the index sequence. Greedily extending each V-shape as far right as possible minimizes the total number of deques.
// Approach:
// 1. Store each element as a pair {arr[i], i} in a vector 'indexed' and sort it by value in ascending order.
// 2. Initialize deques = 1, last = indexed[0].second, and decreasing = true (every new deque starts in the downward arm).
// 3. Traverse i from 1 to n - 1 with curr = indexed[i].second:
//    - If decreasing is true and curr > last, switch to the upward arm (decreasing = false).
//    - If decreasing is false and curr < last, the V-shape breaks, so increment deques and reset decreasing = true for the new deque.
//    - Update last = curr.
// 4. Return deques.
// Time Complexity: O(n log n) due to sorting n (value, index) pairs, followed by a single O(n) greedy pass.
// Space Complexity: O(n) to store the vector of n (value, index) pairs.
class Solution {
  public:
    int minDeques(vector<int>& arr) {
        // code here - greedily partition sorted indices into minimum V-shaped blocks
        int n = arr.size();
        vector<pair<int, int>> indexed;
        indexed.reserve(n);

        for (int i = 0; i < n; i++) {
            indexed.push_back({arr[i], i});     // Store (value, original index)
        }

        sort(indexed.begin(), indexed.end());   // Sort by value ascending

        int deques = 1;                         // At least one deque is required
        int last = indexed[0].second;           // Previous element's original index
        bool decreasing = true;                 // Track downward arm of current V

        for (int i = 1; i < n; i++) {
            int curr = indexed[i].second;       // Current element's original index

            if (decreasing) {
                if (curr > last) {
                    decreasing = false;         // Switch to upward arm of V
                }
            } else {
                if (curr < last) {
                    deques++;                   // V-shape broken, open new deque
                    decreasing = true;          // Reset to downward arm
                }
            }

            last = curr;                        // Advance to current index
        }

        return deques;
    }
};

/*
*
* Dry Run
*
* Input: arr = [3, 6, 0, 9, 5, 4]
* indexed after sorting: (0,2), (3,0), (4,5), (5,4), (6,1), (9,3)
*
* Start: deques = 1, last = 2, decreasing = true
*
* i = 1: curr = 0 < 2, decreasing = true  -> stay decreasing, last = 0   (Deque 1: {0, 3})
* i = 2: curr = 5 > 0, decreasing = true  -> set decreasing = false, last = 5 (Deque 1: {0, 3, 4})
* i = 3: curr = 4 < 5, decreasing = false -> break! deques = 2, decreasing = true, last = 4 (Deque 2: {5})
* i = 4: curr = 1 < 4, decreasing = true  -> stay decreasing, last = 1   (Deque 2: {5, 6})
* i = 5: curr = 3 > 1, decreasing = true  -> set decreasing = false, last = 3 (Deque 2: {5, 6, 9})
*
* Output: 2
*
*/
```

---

### 📊 Approach Comparison

| Metric | Approach 1: Partition DP | Approach 2: Greedy V-Shape |
| :--- | :---: | :---: |
| **Time Complexity** | `O(n^3)` | **`O(n log n)`** |
| **Auxiliary Space** | `O(n)` | **`O(n)`** |
| **Technique** | Sorting + DP + subarray validation | Sorting + single-pass greedy |
| **Passes Constraints (`n ≤ 10^5`)?** | ❌ No (TLE) | ✅ Yes (Optimal) |

---

## 🔑 Key Insights

- **Flip the Perspective (Value Order vs. Time Order):** Simulating left-to-right insertions across multiple deques directly is tricky because you don't know which deque future elements will belong to. Sorting by value and tracking original indices transforms the problem into a pure **1D sequence partitioning** question.
- **One Deque ⇔ One V-Shape:** Since all indices in `pos[]` are distinct, a block fits in a single deque if and only if its indices strictly decrease to a single minimum (the first element inserted into that deque) and then strictly increase.
- **Reset, Don't Connect, on Break:** When `decreasing == false` and `curr < last`, the new deque starts fresh **at `curr` alone** with `decreasing = true`—because the element immediately after `curr` can go either downward (pushed to front before `curr`) or upward (pushed to back after `curr`).
- **Why Greedy Works (Exchange Argument):** If an optimal partition ends its first V-shape earlier than the greedy endpoint `g`, extending the first deque to `g` leaves a suffix starting at `g + 1`. Because every contiguous slice of a V-shape is also a V-shape, shrinking the next segment preserves validity and never increases the deque count.
- **Special Cases Handled Automatically:**
  - Already sorted array (`pos = [0, 1, ..., n-1]`) → transitions to `decreasing = false` at `i = 1`, stays there → returns `1`.
  - Reverse sorted array (`pos = [n-1, ..., 1, 0]`) → stays `decreasing = true` throughout → returns `1`.
  - Single element (`n = 1`) → loop doesn't execute → returns `1`.

---

## 🚀 Further Exploration

- **What if elements could contain duplicates?** Equal values would need careful tie-breaking (stable sorting / allowing non-increasing then non-decreasing transitions) depending on whether equal values are permitted at either end.
- **Follow-up — Output the actual deques:** Store the split boundaries whenever `deques++` triggers, then simulate each block left-to-right into its assigned deque (pushing values `< pivot` to the front and `> pivot` to the back).
- **Related Problems to Practice:**
  - *Minimum Number of Increasing Subsequences* (greedy subsequence partitioning)
  - *Longest Bitonic Subsequence* (mountain / valley sequence intuition)
  - *Sort an Array Using Stacks / Queues* (container-constrained sorting)
  - *Patience Sorting / LIS* (greedy partitioning equivalence)

---

## 🔗 References

- [GeeksforGeeks — Minimum Deques to Sort Array](https://www.geeksforgeeks.org/problems/minimum-deques-to-sort-an-array/1)

---

## 🏷️ Tags

![Sorting](https://img.shields.io/badge/Sorting-blue?style=flat-square)
![Greedy](https://img.shields.io/badge/Greedy-brightgreen?style=flat-square)
![Deque](https://img.shields.io/badge/Deque-orange?style=flat-square)
![Arrays](https://img.shields.io/badge/Arrays-purple?style=flat-square)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![GFG POTD](https://img.shields.io/badge/GFG-POTD-2F8D46?style=flat-square)

- `sorting` · `greedy` · `deque` · `arrays` · `geeksforgeeks` · `gfg-potd` · `cpp` · `v-shape`

---

## 👨‍💻 Author

- [imnilesh18](https://github.com/imnilesh18)