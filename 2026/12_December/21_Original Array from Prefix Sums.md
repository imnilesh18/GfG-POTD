# 🟩 Original Array from Prefix Sums

[![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-Original%20Array%20from%20Prefix%20Sums-2F8D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white)](https://www.geeksforgeeks.org/problems/original-array-from-prefix-sums/1)
[![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge)](https://www.geeksforgeeks.org/problems/original-array-from-prefix-sums/1)
[![Accuracy](https://img.shields.io/badge/Accuracy-85.83%25-blue?style=for-the-badge)](https://www.geeksforgeeks.org/problems/original-array-from-prefix-sums/1)
[![Submissions](https://img.shields.io/badge/Submissions-7K%2B-informational?style=for-the-badge)](https://www.geeksforgeeks.org/problems/original-array-from-prefix-sums/1)
[![Points](https://img.shields.io/badge/Points-2-orange?style=for-the-badge)](https://www.geeksforgeeks.org/problems/original-array-from-prefix-sums/1)
[![Language](https://img.shields.io/badge/Language-C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![License](https://img.shields.io/badge/License-MIT-lightgrey?style=for-the-badge)](./LICENSE)

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 📋 Problem Statement

Given an array `presum[]` representing the **prefix sums** of an original array, reconstruct and return the original array.

The prefix sum at index `i` represents the sum of all elements from index `0` to `i` in the original array:

$$\text{presum}[i] = \text{arr}[0] + \text{arr}[1] + \dots + \text{arr}[i]$$

- **Expected Time Complexity:** `O(n)`
- **Expected Auxiliary Space:** `O(1)`

---

## 🧪 Examples

### Example 1

```text
Input:  presum[] = [5, 7, 10, 11, 18]
Output: [5, 2, 3, 1, 7]
Explanation:
The given presum array [5, 7, 10, 11, 18] is the sum of prefixes of [5, 2, 3, 1, 7].
Prefix sum validation: {5, 5+2, 5+2+3, 5+2+3+1, 5+2+3+1+7} = {5, 7, 10, 11, 18}.
```

### Example 2

```text
Input:  presum[] = [45, 57, 63, 78, 89, 97]
Output: [45, 12, 6, 15, 11, 8]
Explanation:
The given presum array [45, 57, 63, 78, 89, 97] is the sum of prefixes of [45, 12, 6, 15, 11, 8].
Prefix sum validation: {45, 45+12, 45+12+6, 45+12+6+15, 45+12+6+15+11, 45+12+6+15+11+8} = [45, 57, 63, 78, 89, 97].
```

<details>
<summary><b>📖 Example Breakdown (Example 1)</b></summary>

Given `presum[] = [5, 7, 10, 11, 18]`:

Since every entry equals the previous cumulative sum plus the current original element (`presum[i] = presum[i - 1] + arr[i]`), we invert the relation as `arr[i] = presum[i] - presum[i - 1]`:

| Index `i` | Calculation | Original Element `arr[i]` |
| :---: | :---: | :---: |
| `0` | `presum[0]` | `5` |
| `1` | `presum[1] - presum[0] = 7 - 5` | `2` |
| `2` | `presum[2] - presum[1] = 10 - 7` | `3` |
| `3` | `presum[3] - presum[2] = 11 - 10` | `1` |
| `4` | `presum[4] - presum[3] = 18 - 11` | `7` |

Resulting original array: **`[5, 2, 3, 1, 7]`**.

</details>

---

## 📏 Constraints

> - `1 ≤ presum.size() ≤ 10^5`
> - `-10^9 ≤ presum[i] ≤ 10^9`

---

## 💡 Solution Approaches

Because `presum[0] = arr[0]` and `presum[i] = presum[i - 1] + arr[i]` for every `i ≥ 1`, recovering the original array reduces to computing the difference between consecutive prefix sums:

$$\text{arr}[0] = \text{presum}[0], \qquad \text{arr}[i] = \text{presum}[i] - \text{presum}[i - 1] \quad (i \ge 1)$$

### Approach 1: Extra Output Array (Forward Traversal)

If preserving the input `presum[]` array untouched is preferred, allocate a separate result vector `res` of length `n`, copy `presum[0]` into `res[0]`, and fill each subsequent entry `res[i] = presum[i] - presum[i - 1]` from left to right.

```cpp
// Intuition: Every prefix sum at index i adds arr[i] to the cumulative sum at index i - 1, so subtracting consecutive prefix sums recovers each original element.
// Approach: Allocate a result vector res of size n, set res[0] = presum[0], and loop forward from i = 1 to n - 1 storing res[i] = presum[i] - presum[i - 1].
// Time Complexity: O(n), where n is the size of presum, because each index is visited once.
// Space Complexity: O(n) for the separate output vector res (O(1) extra working variables if output space is excluded).

class Solution {
  public:
    vector<int> decodeArray(vector<int> &presum) {
        // code here: reconstruct original array without mutating presum
        int n = presum.size(); // Store array length
        vector<int> res(n); // Allocate output array

        res[0] = presum[0]; // First element has no preceding sum
        for (int i = 1; i < n; i++) { // Traverse left to right
            res[i] = presum[i] - presum[i - 1]; // Recover original element at index i
        }

        return res; // Return decoded original array
    }
};

/*
*
* Dry Run
*
* Input: presum = [5, 7, 10, 11, 18]
* n = 5, res = [0, 0, 0, 0, 0]
*
* res[0] = presum[0] = 5            -> res = [5, 0, 0, 0, 0]
* i = 1: res[1] = 7 - 5 = 2         -> res = [5, 2, 0, 0, 0]
* i = 2: res[2] = 10 - 7 = 3        -> res = [5, 2, 3, 0, 0]
* i = 3: res[3] = 11 - 10 = 1       -> res = [5, 2, 3, 1, 0]
* i = 4: res[4] = 18 - 11 = 7       -> res = [5, 2, 3, 1, 7]
*
* Output: [5, 2, 3, 1, 7]
*
*/
```

---

### Approach 2: In-Place Backward Traversal (Optimal — `O(1)` Auxiliary Space)

Because `presum` is passed by reference (`vector<int> &presum`), we can overwrite `presum` directly in-place to hit the strict `O(1)` auxiliary space target. Traversing **backward** from `n - 1` down to `1` guarantees `presum[i - 1]` still holds the unmodified prefix sum when computing `presum[i] -= presum[i - 1]`.

```cpp
// Intuition: Subtracting presum[i - 1] from presum[i] recovers arr[i]; doing this from right to left keeps every earlier prefix sum intact before it is read.
// Approach: Store n = presum.size(), iterate i from n - 1 down to 1 updating presum[i] -= presum[i - 1], leave presum[0] unchanged, and return presum.
// Time Complexity: O(n), where n is the size of presum, because each element from index n - 1 to 1 is updated exactly once.
// Space Complexity: O(1) auxiliary space because decoding is performed in-place without allocating extra arrays.

class Solution {
  public:
    vector<int> decodeArray(vector<int> &presum) {
        // code here: reconstruct original array in-place in O(1) auxiliary space
        int n = presum.size(); // Store array length

        for (int i = n - 1; i > 0; i--) { // Traverse right to left to preserve presum[i - 1]
            presum[i] -= presum[i - 1]; // Replace prefix sum with original element
        }

        return presum; // Index 0 stays unchanged; return decoded array
    }
};

/*
*
* Dry Run
*
* Input: presum = [45, 57, 63, 78, 89, 97]
* n = 6
*
* i = 5: presum[5] = 97 - 89 = 8    -> presum = [45, 57, 63, 78, 89, 8]
* i = 4: presum[4] = 89 - 78 = 11   -> presum = [45, 57, 63, 78, 11, 8]
* i = 3: presum[3] = 78 - 63 = 15   -> presum = [45, 57, 63, 15, 11, 8]
* i = 2: presum[2] = 63 - 57 = 6    -> presum = [45, 57, 6, 15, 11, 8]
* i = 1: presum[1] = 57 - 45 = 12   -> presum = [45, 12, 6, 15, 11, 8]
* Loop ends; presum[0] remains 45
*
* Output: [45, 12, 6, 15, 11, 8]
*
*/
```

### Complexity Comparison

| Approach | Time Complexity | Auxiliary Space | Mutates Input? |
| :--- | :---: | :---: | :---: |
| **Approach 1 (Extra Output Array)** | `O(n)` | `O(n)` | No |
| **Approach 2 (In-Place Backward)** | `O(n)` | `O(1)` | Yes |

---

## 🔑 Key Insights

- **Why Backward Traversal Matters In-Place:** Updating `presum[i] -= presum[i - 1]` from left to right fails immediately because `presum[i - 1]` has already been overwritten with `arr[i - 1]` instead of the original cumulative sum. Walking from `n - 1` down to `1` reads every predecessor before modifying it.
- **Alternative Forward In-Place Trick:** You can also decode in-place going forward with `O(1)` auxiliary space by keeping the previous raw prefix sum in a single scalar `prev` variable before overwriting `presum[i]`.
- **No Integer Overflow Under Given Constraints:** With `-10^9 ≤ presum[i] ≤ 10^9`, the worst-case difference is `10^9 - (-10^9) = 2 × 10^9` (or `-2 × 10^9`), both of which fit safely inside a 32-bit signed `int` (`[-2,147,483,648, 2,147,483,647]`).
- **Single-Element Edge Case (`n = 1`):** When `presum` has only one element, the loop `i = n - 1; i > 0; i--` does not execute and `presum[0]` is returned as-is, which is exact since `arr[0] = presum[0]`.

---

## 🚀 Further Exploration

- **In-Place Forward Decoding:** Rewrite `decodeArray` to iterate from `i = 1` to `n - 1` while tracking `prev = presum[i]` before subtracting—still `O(n)` time and `O(1)` auxiliary space.
- **Handling 2D Prefix Sums:** Extend the exact same inclusion–exclusion reversal idea to reconstruct an original matrix from a 2D prefix sum matrix.
- **Related Prefix Sum & Difference Array Topics on GeeksforGeeks:**
  - *Prefix Sum Array* construction (the forward counterpart to this problem)
  - *Equilibrium Point* and *Subarray with Given Sum*
  - *Difference Array | Range Update Query in O(1)* (applying the inverse relationship between prefix sums and adjacent differences)
  - *Find the Original Array of Prefix Xor* (XOR analog of this problem)

---

## 📚 References

- [GeeksforGeeks — Original Array from Prefix Sums](https://www.geeksforgeeks.org/problems/original-array-from-prefix-sums/1)

---

## 👨‍💻 Author

- [imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

![Prefix Sum](https://img.shields.io/badge/Topic-Prefix%20Sum-2F8D46?style=flat-square)
![Arrays](https://img.shields.io/badge/Topic-Arrays-00599C?style=flat-square)
![Easy](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=flat-square)
![GeeksforGeeks](https://img.shields.io/badge/Platform-GeeksforGeeks-2F8D46?style=flat-square&logo=geeksforgeeks&logoColor=white)
![C++](https://img.shields.io/badge/Language-C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
