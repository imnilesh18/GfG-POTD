# 🟧 Longest Common Substring

<div align="center">

[![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-2F8D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white)](https://www.geeksforgeeks.org/problems/longest-common-substring1452/1)
[![Difficulty](https://img.shields.io/badge/Difficulty-Medium-FFB800?style=for-the-badge)]()
[![Accuracy](https://img.shields.io/badge/Accuracy-42.69%25-2EA44F?style=for-the-badge)]()
[![Submissions](https://img.shields.io/badge/Submissions-360K%2B-0969DA?style=for-the-badge)]()
[![Points](https://img.shields.io/badge/Points-4-6F42C1?style=for-the-badge)]()
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](./LICENSE)

**Company Tags:** `Morgan Stanley` • `Amazon` • `Microsoft`  
**Topic Tags:** `Strings` • `Dynamic Programming`

</div>

> **⚠️ Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 📋 Problem Statement

Given two strings `s1` and `s2`, find the length of the **longest substring** that appears in both strings.

> **Note:** The comparison is **case-sensitive**, meaning uppercase and lowercase characters are considered different (e.g., `'A' ≠ 'a'`).

A **substring** is a contiguous sequence of characters within a string.

---

## 💡 Examples

### Example 1
```text
Input:  s1 = "acbc", s2 = "abc"
Output: 2
Explanation: The longest common substring is "bc", which has a length of 2.
```

### Example 2
```text
Input:  s1 = "YZ", s2 = "yz"
Output: 0
Explanation: Comparison is case-sensitive, so 'Y' ≠ 'y' and 'Z' ≠ 'z'. Hence, no common substring exists.
```

### Example 3
```text
Input:  s1 = "abc", s2 = ""
Output: 0
Explanation: Since the second string is empty, no common substring exists.
```

<details>
<summary><b>📖 Example Breakdown — Example 1 (<code>s1 = "acbc"</code>, <code>s2 = "abc"</code>)</b></summary>
<br>

Let `dp[i][j]` represent the length of the longest common **suffix** of prefixes `s1[0..i-1]` and `s2[0..j-1]`:
- If `s1[i-1] == s2[j-1]`, we extend the previous diagonal match: `dp[i][j] = 1 + dp[i-1][j-1]`.
- If `s1[i-1] != s2[j-1]`, the contiguous chain breaks, so we reset: `dp[i][j] = 0`.

| `s1` \ `s2` | `""` (0) | `'a'` (1) | `'b'` (2) | `'c'` (3) |
| :---: | :---: | :---: | :---: | :---: |
| **`""` (0)** | `0` | `0` | `0` | `0` |
| **`'a'` (1)** | `0` | **`1`** | `0` | `0` |
| **`'c'` (2)** | `0` | `0` | `0` | **`1`** |
| **`'b'` (3)** | `0` | `0` | **`1`** | `0` |
| **`'c'` (4)** | `0` | `0` | `0` | **`2`** |

- At `(i=1, j=1)`: `'a' == 'a'` → common substring `"a"` (length `1`).
- At `(i=2, j=3)`: `'c' == 'c'` → common substring `"c"` (length `1`).
- At `(i=3, j=2)`: `'b' == 'b'` → common substring `"b"` (length `1`).
- At `(i=4, j=3)`: `'c' == 'c'` → extends diagonal `dp[3][2] = 1` → `"bc"` (length **`2`**).

The maximum value across the entire table is **`2`**.

</details>

---

## 📌 Constraints

> - `0 ≤ s1.size(), s2.size() ≤ 5 * 10^3`
> - `s1` consists only of English alphabets
> - `s2` consists only of English alphabets
>
> **Expected Complexities:**
> - **Time Complexity:** `O(m * n)`
> - **Auxiliary Space:** `O(n)`
>
> *(where `m = s1.size()` and `n = s2.size()`)*

---

## 🧠 Solution Approaches

> **Note on provided code:** The input file contained the empty GeeksforGeeks starter template (`// code here`). All three approaches below preserve the exact `Solution::longCommSubstr(string& s1, string& s2)` signature and build up to the expected `O(m * n)` time and `O(n)` auxiliary space complexity.

### Approach 1: Brute Force (Pairwise Substring Matching)

Try every possible starting index `i` in `s1` and every starting index `j` in `s2`. Extend forward character by character while `s1[i + k] == s2[j + k]`, recording the maximum matched length. Because substring comparison is contiguous, we stop immediately on the first mismatch.

```cpp
// Intuition: Every common substring starts at some index i in s1 and some index j in s2; extending forward until characters mismatch finds the longest match anchored at (i, j).
// Approach: Loop over all starting pairs (i, j), expand k while both indices stay in bounds and s1[i + k] == s2[j + k], and update res with the maximum k found.
// Time Complexity: O(m * n * min(m, n)) — tries all m * n start pairs, each extending up to min(m, n) characters in the worst case.
// Space Complexity: O(1) — uses only a constant number of scalar variables.
class Solution {
  public:
    int longCommSubstr(string& s1, string& s2) {
        // code here - brute force comparison of all starting pairs
        int m = s1.size();
        int n = s2.size();
        int res = 0;

        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                int len = 0; // current matching substring length

                while (i + len < m && j + len < n && s1[i + len] == s2[j + len]) {
                    len++; // extend match while characters are equal
                }

                res = max(res, len); // update global maximum
            }
        }

        return res;
    }
};

/*
*
* Dry Run
*
* Input: s1 = "acbc", s2 = "abc", m = 4, n = 3, res = 0
*
* i = 0 ('a'):
*   j = 0 ('a'): s1[0] == s2[0] -> len = 1, s1[1]='c' != s2[1]='b' -> stop, res = 1
*   j = 1 ('b'): mismatch -> len = 0, res = 1
*   j = 2 ('c'): mismatch -> len = 0, res = 1
*
* i = 1 ('c'):
*   j = 0 ('a'): mismatch -> len = 0
*   j = 1 ('b'): mismatch -> len = 0
*   j = 2 ('c'): s1[1] == s2[2] -> len = 1, j+1 reaches n -> stop, res = 1
*
* i = 2 ('b'):
*   j = 0 ('a'): mismatch -> len = 0
*   j = 1 ('b'): s1[2]=='b'==s2[1], s1[3]=='c'==s2[2] -> len = 2, stop, res = 2
*   j = 2 ('c'): mismatch -> len = 0
*
* i = 3 ('c'):
*   j = 0 ('a'): mismatch -> len = 0
*   j = 1 ('b'): mismatch -> len = 0
*   j = 2 ('c'): s1[3] == s2[2] -> len = 1, stop, res = 2
*
* Output: 2
*
*/
```

---

### Approach 2: Dynamic Programming — 2D Tabulation (`O(m * n)` Space)

Define `dp[i][j]` as the length of the longest common **suffix** ending exactly at `s1[i-1]` and `s2[j-1]`:
- If `s1[i-1] == s2[j-1]`, we extend the diagonal state: `dp[i][j] = 1 + dp[i-1][j-1]`.
- Otherwise, contiguity breaks, so **`dp[i][j] = 0`** (unlike Longest Common Subsequence, we cannot carry over `max(dp[i-1][j], dp[i][j-1])`).
- Since the longest common substring can end at any `(i, j)`, track the global maximum `res` across the whole table.

```cpp
// Intuition: Two substrings ending at s1[i-1] and s2[j-1] extend a common suffix by 1 if the characters match, otherwise the contiguous match resets to 0.
// Approach: Build an (m+1) x (n+1) table dp initialized to 0; for each pair (i, j), set dp[i][j] = 1 + dp[i-1][j-1] on match (updating res) or 0 on mismatch.
// Time Complexity: O(m * n) — fills every cell of the m x n DP grid in O(1) time per cell.
// Space Complexity: O(m * n) — stores the full (m+1) x (n+1) integer DP table.
class Solution {
  public:
    int longCommSubstr(string& s1, string& s2) {
        // code here - bottom-up 2D dynamic programming
        int m = s1.size();
        int n = s2.size();
        vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0)); // row 0 and col 0 are base cases (0)
        int res = 0;

        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                if (s1[i - 1] == s2[j - 1]) {
                    dp[i][j] = 1 + dp[i - 1][j - 1]; // extend matching diagonal suffix
                    res = max(res, dp[i][j]);        // track best substring ending anywhere
                } else {
                    dp[i][j] = 0; // mismatch breaks contiguity
                }
            }
        }

        return res;
    }
};

/*
*
* Dry Run
*
* Input: s1 = "acbc", s2 = "abc", m = 4, n = 3, res = 0
*
* Initial dp row 0 = [0, 0, 0, 0]
*
* i = 1 ('a'):
*   j = 1 ('a'): match -> dp[1][1] = 1 + dp[0][0] = 1, res = 1
*   j = 2 ('b'): mismatch -> dp[1][2] = 0
*   j = 3 ('c'): mismatch -> dp[1][3] = 0
*   row 1 = [0, 1, 0, 0]
*
* i = 2 ('c'):
*   j = 1 ('a'): mismatch -> dp[2][1] = 0
*   j = 2 ('b'): mismatch -> dp[2][2] = 0
*   j = 3 ('c'): match -> dp[2][3] = 1 + dp[1][2] = 1, res = 1
*   row 2 = [0, 0, 0, 1]
*
* i = 3 ('b'):
*   j = 1 ('a'): mismatch -> dp[3][1] = 0
*   j = 2 ('b'): match -> dp[3][2] = 1 + dp[2][1] = 1, res = 1
*   j = 3 ('c'): mismatch -> dp[3][3] = 0
*   row 3 = [0, 0, 1, 0]
*
* i = 4 ('c'):
*   j = 1 ('a'): mismatch -> dp[4][1] = 0
*   j = 2 ('b'): mismatch -> dp[4][2] = 0
*   j = 3 ('c'): match -> dp[4][3] = 1 + dp[3][2] = 2, res = 2
*   row 4 = [0, 0, 0, 2]
*
* Output: 2
*
*/
```

---

### Approach 3: Space-Optimized DP (`O(n)` Auxiliary Space — Optimal)

In Approach 2, each row `dp[i]` reads **only** from the immediately preceding row `dp[i - 1]` (specifically `dp[i - 1][j - 1]`). We do not need to retain earlier rows! Replacing the full 2D matrix with just two 1D arrays—`prev` and `curr` of size `n + 1`—achieves the expected `O(m * n)` time and `O(n)` auxiliary space. Using `swap(prev, curr)` moves the current row into `prev` in `O(1)` time without copying elements.

```cpp
// Intuition: Computing row i only requires diagonal values from row i-1, so keeping two 1D rows (prev and curr) gives the exact same result in O(n) space.
// Approach: Maintain prev and curr vectors of size n+1 initialized to 0; for each row i, fill curr[j] = 1 + prev[j-1] on match (updating res) or 0 on mismatch, then swap prev and curr.
// Time Complexity: O(m * n) — processes every pair (i, j) once with O(1) work and O(1) pointer swap per row.
// Space Complexity: O(n) — stores only two 1D vectors of length n + 1.
class Solution {
  public:
    int longCommSubstr(string& s1, string& s2) {
        // code here - space-optimized DP using two 1D rows
        int m = s1.size();
        int n = s2.size();
        vector<int> prev(n + 1, 0); // previous row (i - 1)
        vector<int> curr(n + 1, 0); // current row (i)
        int res = 0;

        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                if (s1[i - 1] == s2[j - 1]) {
                    curr[j] = 1 + prev[j - 1]; // extend diagonal match from prev row
                    res = max(res, curr[j]);   // update longest common substring
                } else {
                    curr[j] = 0; // reset length when characters differ
                }
            }
            swap(prev, curr); // promote curr to prev in O(1) time (curr[0] stays 0)
        }

        return res;
    }
};

/*
*
* Dry Run
*
* Input: s1 = "acbc", s2 = "abc", m = 4, n = 3, res = 0
*
* Initial: prev = [0, 0, 0, 0], curr = [0, 0, 0, 0]
*
* i = 1 ('a'):
*   j = 1 ('a'): match -> curr[1] = 1 + prev[0] = 1, res = 1
*   j = 2 ('b'): mismatch -> curr[2] = 0
*   j = 3 ('c'): mismatch -> curr[3] = 0
*   swap -> prev = [0, 1, 0, 0]
*
* i = 2 ('c'):
*   j = 1 ('a'): mismatch -> curr[1] = 0
*   j = 2 ('b'): mismatch -> curr[2] = 0
*   j = 3 ('c'): match -> curr[3] = 1 + prev[2] = 1, res = 1
*   swap -> prev = [0, 0, 0, 1]
*
* i = 3 ('b'):
*   j = 1 ('a'): mismatch -> curr[1] = 0
*   j = 2 ('b'): match -> curr[2] = 1 + prev[1] = 1, res = 1
*   j = 3 ('c'): mismatch -> curr[3] = 0
*   swap -> prev = [0, 0, 1, 0]
*
* i = 4 ('c'):
*   j = 1 ('a'): mismatch -> curr[1] = 0
*   j = 2 ('b'): mismatch -> curr[2] = 0
*   j = 3 ('c'): match -> curr[3] = 1 + prev[2] = 2, res = 2
*   swap -> prev = [0, 0, 0, 2]
*
* Output: 2
*
*/
```

---

## ⚖️ Complexity Comparison

| Approach | Technique | Time Complexity | Auxiliary Space |
| :--- | :--- | :---: | :---: |
| **Approach 1** | Brute Force (nested start pairs) | $O(m \cdot n \cdot \min(m, n))$ | $O(1)$ |
| **Approach 2** | 2D Dynamic Programming | $O(m \cdot n)$ | $O(m \cdot n)$ |
| **Approach 3** | Space-Optimized DP (`prev`/`curr`) | $O(m \cdot n)$ | **$O(n)$** |

---

## 🔑 Key Insights

- **Why the Reset Rule Matters (Substring vs. Subsequence):** In **Longest Common Subsequence (LCS)**, a mismatch carries forward `max(dp[i-1][j], dp[i][j-1])` because characters can be skipped. In **Longest Common Substring**, characters must be **contiguous**, so any mismatch forces `dp[i][j] = 0`.
- **Track Global Maximum, Not `dp[m][n]`:** The longest common substring can terminate anywhere inside either string, not necessarily at the last characters.
- **Why Space Optimization Matters at Constraints `5 * 10^3`:** A full `5001 × 5001` table of 32-bit `int` values consumes `~100 MB` (`25,010,001 × 4 bytes`), whereas two 1D vectors of length `5001` consume only **`~40 KB`** (`2 × 5001 × 4 bytes`).
- **Even Tighter Space Variants:**
  - Ensure `n <= m` by swapping `s1` and `s2` if `s1.size() < s2.size()` to reduce space to `O(min(m, n))`.
  - Using a **single** 1D array `dp(n + 1, 0)` and iterating `j` from `n` down to `1` preserves `dp[j - 1]` from the previous row before overwriting it.
- **Safe Empty & Case-Sensitive Handling:** Because the loops run `1..m` and `1..n`, empty strings (`m == 0` or `n == 0`) immediately skip both loops and return `0`, while direct `char` equality (`==`) enforces case sensitivity automatically.
- **Why `swap(prev, curr)` Works Cleanly:** Every index `j` from `1` to `n` is overwritten in either the `if` or `else` branch on every iteration, and index `0` is never modified in either vector, so `curr[0]` and `prev[0]` stay `0` permanently.

---

## 🚀 Further Exploration

- **Related GeeksforGeeks Problems:**
  - [Longest Common Subsequence](https://www.geeksforgeeks.org/problems/longest-common-subsequence-1587115620/1)
  - [Longest Repeating Subsequence](https://www.geeksforgeeks.org/problems/longest-repeating-subsequence2004/1)
  - [Shortest Common Supersequence](https://www.geeksforgeeks.org/problems/shortest-common-supersequence0322/1)
  - [LCS of Three Strings](https://www.geeksforgeeks.org/problems/lcs-of-three-strings0028/1)
  - [Longest Subsequence as Substring of Other](https://www.geeksforgeeks.org/problems/substring-subsequence-problem1631/1)
- **Follow-up Questions:**
  - How would you modify Approach 2 or 3 to **print the actual longest common substring** (not just its length)? (Hint: track the ending index `endPos` whenever `res` improves, then extract `s1.substr(endPos - res, res)`.)
  - Can you solve this in **$O((m + n) \log \min(m, n))$** using **Binary Search on Answer + Rolling Hash**?
  - Can you reach **$O(m + n)$** linear time using a **Generalized Suffix Tree** or **Suffix Automaton**?

---

## 📚 References

- [GeeksforGeeks Practice — Longest Common Substring](https://www.geeksforgeeks.org/problems/longest-common-substring1452/1)
- [GeeksforGeeks Article — Longest Common Substring (DP-29)](https://www.geeksforgeeks.org/dsa/longest-common-substring-dp-29/)
- [GeeksforGeeks Article — Print the Longest Common Substring](https://www.geeksforgeeks.org/dsa/print-longest-common-substring/)
- [GeeksforGeeks Article — Longest Common Substring using Binary Search and Rolling Hash](https://www.geeksforgeeks.org/dsa/find-the-longest-common-substring-using-binary-search-and-rolling-hash/)

---

## 👨‍💻 Author

- [imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

![Strings](https://img.shields.io/badge/Strings-1f6feb?style=flat-square)
![Dynamic Programming](https://img.shields.io/badge/Dynamic%20Programming-8250df?style=flat-square)
![Medium](https://img.shields.io/badge/Difficulty-Medium-FFB800?style=flat-square)
![Morgan Stanley](https://img.shields.io/badge/Company-Morgan%20Stanley-24292f?style=flat-square)
![Amazon](https://img.shields.io/badge/Company-Amazon-FF9900?style=flat-square)
![Microsoft](https://img.shields.io/badge/Company-Microsoft-00A4EF?style=flat-square)
![GeeksforGeeks](https://img.shields.io/badge/Platform-GeeksforGeeks-2F8D46?style=flat-square)
