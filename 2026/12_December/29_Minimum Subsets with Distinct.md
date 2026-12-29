# 🟩 Minimum Subsets with Distinct

<div align="center">

[![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-298D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white)](https://www.geeksforgeeks.org/problems/minimum-subsets-with-distinct-elements/1)
[![Difficulty: Easy](https://img.shields.io/badge/Difficulty-Easy-2DA44E?style=for-the-badge)](https://www.geeksforgeeks.org/problems/minimum-subsets-with-distinct-elements/1)
[![Accuracy: 74.1%](https://img.shields.io/badge/Accuracy-74.1%25-0969DA?style=for-the-badge)](https://www.geeksforgeeks.org/problems/minimum-subsets-with-distinct-elements/1)
[![Points: 2](https://img.shields.io/badge/Points-2-FFA116?style=for-the-badge)](https://www.geeksforgeeks.org/problems/minimum-subsets-with-distinct-elements/1)
[![Submissions: 8K+](https://img.shields.io/badge/Submissions-8K%2B-6E40C9?style=for-the-badge)](https://www.geeksforgeeks.org/problems/minimum-subsets-with-distinct-elements/1)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](./LICENSE)

</div>

> **⚠️ Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 📋 Problem Statement

Given an integer array `arr[]`, divide its elements into the **minimum number of subsets** such that **no subset contains duplicate elements**.

Return that minimum number of subsets.

---

## 🔒 Constraints

> - `1 ≤ arr.size() ≤ 10^5`
> - `1 ≤ arr[i] ≤ 10^9`
>
> **Expected Complexities**
> - **Time Complexity:** `O(n)`
> - **Auxiliary Space:** `O(n)`

---

## 🧪 Examples

### Example 1

```text
Input:  arr[] = [1, 2, 3, 4]
Output: 1
Explanation: All elements are distinct, so the entire array can be placed in a single subset: [1, 2, 3, 4].
```

### Example 2

```text
Input:  arr[] = [1, 2, 3, 3]
Output: 2
Explanation: Since the element 3 appears twice, at least two subsets are required. We can partition the array into two subsets [1, 2, 3] and [3], or [1, 3] and [2, 3], such that both subsets have distinct elements.
```

<details>
<summary><b>📖 Example Breakdown</b></summary>

<br>

Consider a richer example: `arr[] = [1, 2, 1, 2, 3, 3, 2, 2]`

1. Count how many times each distinct value appears:
   - `1` appears **2** times
   - `2` appears **4** times *(maximum frequency)*
   - `3` appears **2** times
2. Because no subset may hold two copies of `2`, all four `2`s **must** go into 4 separate subsets:
   - Subset 1: `[2, ...]`
   - Subset 2: `[2, ...]`
   - Subset 3: `[2, ...]`
   - Subset 4: `[2, ...]`
3. Every other value has frequency `≤ 4`, so we distribute each copy into distinct subsets round-robin:
   - Subset 1: `[2, 1, 3]`
   - Subset 2: `[2, 1, 3]`
   - Subset 3: `[2]`
   - Subset 4: `[2]`
4. Total subsets needed = **`4`** = maximum element frequency!

</details>

---

## 💡 Solution Approaches

> **Core Observation (Pigeonhole Principle):**  
> Suppose the most frequent element in `arr[]` appears `maxCount` times.
> - **Lower bound (`≥ maxCount`):** All `maxCount` copies of that element must be placed in different subsets so no subset has duplicates, so at least `maxCount` subsets are mandatory.
> - **Upper bound (`≤ maxCount`):** Create `maxCount` empty subsets. For any distinct value with frequency `f ≤ maxCount`, place its `f` copies into subsets `1, 2, ..., f` respectively. No subset ever receives duplicates, so `maxCount` subsets always suffice.
>
> Therefore, the problem reduces purely to **finding the highest frequency of any element in `arr[]`**.

| Approach | Strategy | Time Complexity | Auxiliary Space | Verdict |
| :--- | :--- | :---: | :---: | :---: |
| **1. Brute Force** | Nested loops to count each element | `O(n²)` | `O(1)` | TLE for `n = 10^5` |
| **2. Better** | Sort array, count longest equal run | `O(n log n)` | `O(1)`* | Accepted, modifies input |
| **3. Expected (Optimal)** | Hash map (`unordered_map`) frequencies | `O(n)` avg | `O(n)` | Meets target complexity |

*\*`std::sort` uses `O(log n)` stack space internally.*

---

### Approach 1: Brute Force (Nested Loops)

For every index `i`, scan the entire array with index `j` to count how many times `arr[i]` occurs, updating `maxCount`. Simple to write with zero extra memory, but too slow when `n` reaches `10^5`.

```cpp
// Intuition: The minimum number of distinct-element subsets equals the maximum frequency of any element, so we can count each element's occurrences directly.
// Approach: Loop over each element arr[i], run an inner loop over all elements arr[j] to count matches with arr[i], track the maximum count in maxCount, and return it.
// Time Complexity: O(n^2), where n is arr.size(), because for every element we scan the entire array once.
// Space Complexity: O(1), since only a fixed number of integer variables are used.
class Solution {
  public:
    int minSubsets(vector<int>& arr) {
        // code here: count each element's frequency using nested loops
        int n = arr.size();
        int maxCount = 0; // Tracks the highest frequency seen so far

        for (int i = 0; i < n; i++) {
            int count = 0; // Frequency of arr[i]
            for (int j = 0; j < n; j++) {
                if (arr[i] == arr[j]) {
                    count++; // Found another occurrence of arr[i]
                }
            }
            maxCount = max(maxCount, count); // Update peak frequency
        }

        return maxCount; // Peak frequency equals minimum subsets needed
    }
};

/*
*
* Dry Run
*
* Input: arr = [1, 2, 3, 3], n = 4
* Initially maxCount = 0
* i = 0, arr[0] = 1: matches at j = 0, count = 1, maxCount = 1
* i = 1, arr[1] = 2: matches at j = 1, count = 1, maxCount = 1
* i = 2, arr[2] = 3: matches at j = 2, 3, count = 2, maxCount = 2
* i = 3, arr[3] = 3: matches at j = 2, 3, count = 2, maxCount = 2
* Return 2
*
*/
```

---

### Approach 2: Better Approach (Sorting)

Sorting `arr[]` groups all identical elements adjacently. A single linear pass then measures each consecutive run of equal values and keeps the longest run length. Useful when you want to avoid hash map memory, though it mutates the input array and takes `O(n log n)` time.

```cpp
// Intuition: Sorting places identical elements next to each other, turning frequency counting into finding the longest consecutive run of equal values.
// Approach: Sort arr in non-decreasing order, initialize currCount and maxCount to 1, traverse from index 1 incrementing currCount when arr[i] equals arr[i - 1] or resetting to 1 otherwise, and keep maxCount updated.
// Time Complexity: O(n log n), dominated by sorting the array of size n, followed by an O(n) scan.
// Space Complexity: O(1) auxiliary space (ignoring O(log n) recursion stack used internally by std::sort).
class Solution {
  public:
    int minSubsets(vector<int>& arr) {
        // code here: sort to group duplicates, then find the longest equal run
        int n = arr.size();
        sort(arr.begin(), arr.end()); // Group identical values adjacently

        int maxCount = 1; // At least 1 subset is required since n >= 1
        int currCount = 1; // Length of the current run of equal elements

        for (int i = 1; i < n; i++) {
            if (arr[i] == arr[i - 1]) {
                currCount++; // Continue the current duplicate run
            } else {
                currCount = 1; // Start counting a new distinct value
            }
            maxCount = max(maxCount, currCount); // Keep the longest run length
        }

        return maxCount; // Longest run equals minimum subsets needed
    }
};

/*
*
* Dry Run
*
* Input: arr = [3, 1, 2, 2, 3, 3], n = 6
* After sort: arr = [1, 2, 2, 3, 3, 3]
* Initially maxCount = 1, currCount = 1
* i = 1: arr[1] = 2 != arr[0] = 1, currCount = 1, maxCount = 1
* i = 2: arr[2] = 2 == arr[1] = 2, currCount = 2, maxCount = 2
* i = 3: arr[3] = 3 != arr[2] = 2, currCount = 1, maxCount = 2
* i = 4: arr[4] = 3 == arr[3] = 3, currCount = 2, maxCount = 2
* i = 5: arr[5] = 3 == arr[4] = 3, currCount = 3, maxCount = 3
* Return 3
*
*/
```

---

### Approach 3: Expected / Optimized Approach (Hashing)

Use an `unordered_map<int, int>` to tally element frequencies in a single pass while updating `maxCount` on the fly. Because `arr[i]` can reach `10^9`, hashing works cleanly without needing a huge fixed-size frequency array.

```cpp
// Intuition: Every duplicate of a value must go into a different subset, so the minimum number of subsets equals the maximum frequency of any element in arr.
// Approach: Maintain an unordered_map to count each element's frequency in one pass, update maxCount whenever a value's count increases, and return maxCount.
// Time Complexity: O(n) average, where n is arr.size(), since each hash map lookup and increment takes O(1) expected time.
// Space Complexity: O(n), as the hash map stores up to n distinct keys in the worst case.
class Solution {
  public:
    int minSubsets(vector<int>& arr) {
        // code here: count element frequencies using a hash map and track peak count
        unordered_map<int, int> freq; // Maps each value to its occurrence count
        int maxCount = 0; // Stores the maximum frequency found so far

        for (int x : arr) {
            freq[x]++; // Increment frequency for the current element
            maxCount = max(maxCount, freq[x]); // Update maximum frequency on the fly
        }

        return maxCount; // Peak frequency equals minimum subsets with distinct elements
    }
};

/*
*
* Dry Run
*
* Input: arr = [1, 2, 3, 3]
* Initially freq = {}, maxCount = 0
* x = 1: freq = {1: 1}, maxCount = 1
* x = 2: freq = {1: 1, 2: 1}, maxCount = 1
* x = 3: freq = {1: 1, 2: 1, 3: 1}, maxCount = 1
* x = 3: freq = {1: 1, 2: 1, 3: 2}, maxCount = 2
* Return 2
*
*/
```

---

## 🔑 Key Insights

- **Why `maxFrequency` is both necessary and sufficient:** By the Pigeonhole Principle, if the most frequent value appears `k` times, no fewer than `k` subsets can separate all `k` copies; conversely, distributing each element's copies across subsets `1..freq[x]` guarantees zero duplicates inside `k` subsets.
- **No direct counting array:** Because `arr[i]` goes up to `10^9`, allocating a plain array `count[10^9]` would exceed memory limits. An `unordered_map` scales with `arr.size()` (`≤ 10^5`), not the value range.
- **Single-pass tracking:** Updating `maxCount = max(maxCount, freq[x])` inside the insertion loop avoids a second pass over the hash map.
- **Edge cases:**
  - Single element (`[42]`) → returns `1`.
  - All elements identical (`[7, 7, 7, 7]`) → returns `n` (`4`).
  - All elements distinct (`[1, 2, 3, 4]`) → returns `1`.
- **Anti-hash collision tip:** In adversarial competitive programming environments, C++ `unordered_map` with default integer hashing can degrade to `O(n²)` under crafted collisions. Using `freq.reserve(arr.size())` reduces rehashing overhead, and a custom hash (e.g., `splitmix64`) guards against worst-case collisions.

---

## 🚀 Further Exploration

- [Most Frequent in Array](https://www.geeksforgeeks.org/problems/most-frequent-element-in-an-array/1) — find the actual element with the highest frequency (tie-break by largest value).
- [Partition array into minimum number of equal length subsets consisting of a single distinct value](https://www.geeksforgeeks.org/dsa/partition-array-into-minimum-number-of-equal-length-subsets-consisting-of-a-single-distinct-value/) — combines frequency counting with GCD.
- [Split array into minimum number of subsets with every element of a subset divisible by its minimum](https://www.geeksforgeeks.org/dsa/split-array-into-minimum-number-of-subsets-with-every-element-of-a-subset-divisible-by-its-minimum-element/) — a sorting + greedy partitioning twist.
- **Follow-up challenge:** Modify your solution to actually **output** the `maxCount` subsets explicitly (using `vector<vector<int>> subsets(maxCount)` and inserting each occurrence at index `count - 1`).

---

## 📚 References

- [GeeksforGeeks Practice — Minimum Subsets with Distinct](https://www.geeksforgeeks.org/problems/minimum-subsets-with-distinct-elements/1)
- [GeeksforGeeks Editorial — Minimum Subsets with Distinct Elements](https://www.geeksforgeeks.org/dsa/minimum-number-subsets-distinct-elements/)
- [GeeksforGeeks Problem of the Day (29 Dec 2026)](https://www.geeksforgeeks.org/problem-of-the-day)

---

## 🏷️ Tags

![Array](https://img.shields.io/badge/Array-24292F?style=flat-square)
![Hash](https://img.shields.io/badge/Hash-24292F?style=flat-square)
![Sorting](https://img.shields.io/badge/Sorting-24292F?style=flat-square)
![Pigeonhole Principle](https://img.shields.io/badge/Pigeonhole%20Principle-24292F?style=flat-square)
![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-298D46?style=flat-square&logo=geeksforgeeks&logoColor=white)

---

## 👨‍💻 Author

- [imnilesh18](https://github.com/imnilesh18)
