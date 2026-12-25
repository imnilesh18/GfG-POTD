# 🟧 Nth Term of Product Sequence

<div align="center">

[![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-Nth%20Term%20of%20Product%20Sequence-2F8D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white)](https://www.geeksforgeeks.org/problems/nth-term-in-product-of-previous-k-terms-series/1)
[![Difficulty](https://img.shields.io/badge/Difficulty-Medium-FFB800?style=for-the-badge)](#)
[![Accuracy](https://img.shields.io/badge/Accuracy-54.15%25-2ECC71?style=for-the-badge)](#)
[![Points](https://img.shields.io/badge/Points-4-007ACC?style=for-the-badge)](#)
[![Language](https://img.shields.io/badge/Language-C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](#)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](./LICENSE)

</div>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 📝 Problem Statement

Given an integer `n` and an array `arr[]` of size `k`, representing the first `k` terms of a sequence, find the term **`F(n)`**. Each subsequent term is defined as the **product of the previous `k` terms**.

The sequence is defined using **zero-based indexing** as follows:

- `F(i) = arr[i]`, for `0 ≤ i < k`
- `F(i) = F(i - 1) × F(i - 2) × ... × F(i - k)`, for `i ≥ k`

Here, `F(i)` represents the term at index `i`. Since the answer can be very large, return it modulo **`10⁹ + 7`**.

---

## 📊 Examples

### Example 1
```text
Input:  n = 5, arr[] = [1, 2]
Output: 32
Explanation: Each term is the product of the previous 2 terms.
             Sequence = [1, 2, 2, 4, 8, 32] -> F(5) = 32
```

### Example 2
```text
Input:  n = 5, arr[] = [1, 2, 3]
Output: 648
Explanation: Each term is the product of the previous 3 terms.
             Sequence = [1, 2, 3, 6, 36, 648] -> F(5) = 648
```

### Example 3
```text
Input:  n = 7, arr[] = [2, 3]
Output: 408146688
Explanation: Sequence = [2, 3, 6, 18, 108, 1944, 209952, 408146688] -> F(7) = 408146688
```

<details>
<summary><b>📖 Example Breakdown (Walkthrough of Examples 2 & 3)</b></summary>

<br>

#### Example 2: `n = 5, arr[] = [1, 2, 3]` (`k = 3`)

| Index `i` | Computation | Previous Window (`k = 3`) | Value `F(i)` |
| :---: | :--- | :---: | :---: |
| `0` | Given initial term `arr[0]` | — | `1` |
| `1` | Given initial term `arr[1]` | — | `2` |
| `2` | Given initial term `arr[2]` | — | `3` |
| `3` | `F(0) × F(1) × F(2)` = `1 × 2 × 3` | `[1, 2, 3]` | `6` |
| `4` | `F(1) × F(2) × F(3)` = `2 × 3 × 6` | `[2, 3, 6]` | `36` |
| `5` | `F(2) × F(3) × F(4)` = `3 × 6 × 36` | `[3, 6, 36]` | **`648`** |

---

#### Example 3: `n = 7, arr[] = [2, 3]` (`k = 2`)

| Index `i` | Computation | Previous Window (`k = 2`) | Value `F(i)` |
| :---: | :--- | :---: | :---: |
| `0` | `arr[0]` | — | `2` |
| `1` | `arr[1]` | — | `3` |
| `2` | `2 × 3` | `[2, 3]` | `6` |
| `3` | `3 × 6` | `[3, 6]` | `18` |
| `4` | `6 × 18` | `[6, 18]` | `108` |
| `5` | `18 × 108` | `[18, 108]` | `1944` |
| `6` | `108 × 1944` | `[108, 1944]` | `209952` |
| `7` | `1944 × 209952` | `[1944, 209952]` | **`408146688`** |

</details>

---

## 🔒 Constraints

> - `2 ≤ n, arr.size() ≤ 10⁵`
> - `1 ≤ arr[i] ≤ 10⁹`
> - `n ≥ arr.size()`
>
> **Expected Complexities**
> - **Time Complexity:** `O(n)`
> - **Auxiliary Space:** `O(k)`

---

## 🧠 Solution Approaches

> **Note:** Since only the starter function template (`Solution::findNthTerm`) was provided, all solutions below keep that exact class and method signature intact and implement the full progression from brute force to the exact `O(n)` time, `O(k)` space optimal solution.

### 1. Brute-Force Approach (Direct DP)

Directly compute each `F(i)` from `i = k` to `n` by looping over the previous `k` elements and multiplying them modulo `10⁹ + 7`. While straightforward, nested loops take **`O(n × k)`** time, which times out when both `n` and `k` reach `10⁵` (`~10¹⁰` operations).

```cpp
// Intuition: Directly follow the recurrence by storing every term and multiplying the previous k terms at each index from k to n.
// Approach: 1. Create a dp array of size n + 1 and copy the first k terms modulo MOD.
//           2. For each i from k to n, loop through the previous k indices to compute their product modulo MOD.
//           3. Return dp[n] as an integer.
// Time Complexity: O(n * k) - Each of the (n - k + 1) new terms multiplies k previous values.
// Space Complexity: O(n) - Stores all sequence values from F(0) to F(n).
class Solution {
  public:
    int findNthTerm(int n, vector<int>& arr) {
        // code here: directly multiply the previous k terms for each F(i)
        const long long MOD = 1e9 + 7;
        int k = arr.size();              // Window size
        vector<long long> dp(n + 1, 0);  // Store computed terms F(0..n)

        for (int i = 0; i < k; i++) {
            dp[i] = arr[i] % MOD;        // Initialize first k terms
        }

        for (int i = k; i <= n; i++) {
            long long prod = 1;
            for (int j = i - k; j < i; j++) {
                prod = (prod * dp[j]) % MOD; // Multiply previous k terms
            }
            dp[i] = prod;                // Save F(i)
        }

        return (int)dp[n];               // Return F(n) mod (10^9 + 7)
    }
};

/*
*
* Dry Run
*
* Input: n = 5, arr = [1, 2], k = 2
* Initialize dp = [1, 2, 0, 0, 0, 0]
* i = 2 -> prod = dp[0] * dp[1] = 1 * 2 = 2 -> dp[2] = 2
* i = 3 -> prod = dp[1] * dp[2] = 2 * 2 = 4 -> dp[3] = 4
* i = 4 -> prod = dp[2] * dp[3] = 2 * 4 = 8 -> dp[4] = 8
* i = 5 -> prod = dp[3] * dp[4] = 4 * 8 = 32 -> dp[5] = 32
* Return dp[5] = 32
*
*/
```

---

### 2. Sliding Window with Deque & Modular Inverse (Fermat's Little Theorem)

Maintain a **deque** of the last `k` terms along with their running product `winProd` modulo `MOD = 10⁹ + 7`. Because `MOD` is prime and constraints guarantee `1 ≤ arr[i] ≤ 10⁹ < MOD`, **no term is ever `0 mod MOD`**. Thus, sliding the window forward simply removes the outgoing element by multiplying with its modular inverse (`oldest^(MOD - 2) mod MOD` via binary exponentiation) and multiplies in the new term `cur`.

```cpp
// Intuition: Maintain a sliding window of size k using a deque and its running product; divide out the outgoing element using Fermat's modular inverse since 1 <= arr[i] < MOD guarantees nonzero terms.
// Approach: 1. Push the first k terms modulo MOD into a deque while accumulating winProd.
//           2. For each i from k to n, the current term cur equals winProd.
//           3. If i == n, stop early and return cur.
//           4. Otherwise, pop the oldest element, multiply winProd by its modular inverse (oldest^(MOD-2) % MOD).
//           5. Multiply winProd by cur and push cur to the back of the deque.
// Time Complexity: O(n * log(MOD)) - Each step from k to n computes one modular inverse via binary exponentiation.
// Space Complexity: O(k) - The deque holds exactly k elements at any time.
class Solution {
  public:
    // Binary exponentiation to compute (base^exp) % mod
    long long modPow(long long base, long long exp, long long mod) {
        long long res = 1;
        base %= mod;
        while (exp > 0) {
            if (exp & 1)
                res = (res * base) % mod; // Multiply when current bit is 1
            base = (base * base) % mod;   // Square base for next bit
            exp >>= 1;
        }
        return res;
    }

    int findNthTerm(int n, vector<int>& arr) {
        // code here: slide a window of size k using a deque and modular inverse
        const long long MOD = 1e9 + 7;
        int k = arr.size();              // Window size
        deque<long long> dq;             // Stores previous k terms
        long long winProd = 1;           // Product of elements in dq

        for (int i = 0; i < k; i++) {
            long long val = arr[i] % MOD;
            dq.push_back(val);           // Add initial term
            winProd = (winProd * val) % MOD;
        }

        long long cur = winProd;
        for (int i = k; i <= n; i++) {
            cur = winProd;               // F(i) = product of current window
            if (i == n)
                break;                   // Reached target index n

            long long oldest = dq.front();
            dq.pop_front();              // Remove outgoing F(i - k)

            long long inv = modPow(oldest, MOD - 2, MOD); // Inverse via Fermat's theorem
            winProd = (winProd * inv) % MOD;              // Remove oldest from product
            winProd = (winProd * cur) % MOD;              // Include new term cur
            dq.push_back(cur);                            // Push F(i) to window
        }

        return (int)cur;
    }
};

/*
*
* Dry Run
*
* Input: n = 5, arr = [1, 2], k = 2
* Initial dq = [1, 2], winProd = 2
* i = 2 -> cur = 2, pop oldest = 1, inv(1) = 1, winProd = 2 * 1 * 2 = 4, dq = [2, 2]
* i = 3 -> cur = 4, pop oldest = 2, inv(2) = 500000004, winProd = (4 * 500000004 % MOD) * 4 = 8, dq = [2, 4]
* i = 4 -> cur = 8, pop oldest = 2, inv(2) = 500000004, winProd = (8 * 500000004 % MOD) * 8 = 32, dq = [4, 8]
* i = 5 -> cur = 32, i == n so break
* Return 32
*
*/
```

---

### 3. Optimal Approach — Block Prefix/Suffix Sliding Window (No Division, True `O(n)`)

To eliminate the `log(MOD)` factor from binary exponentiation and achieve the exact expected **`O(n)` time** and **`O(k)` auxiliary space** (while also safely working even if zeros appear!), partition indices into blocks of size `k`:

- Any sliding window of size `k` covering `[i - k, i - 1]` splits cleanly across a single block boundary at `j = i % k`:
  - **Old block suffix:** `suf[j]` = product of elements at block positions `[j .. k - 1]` from the previous block.
  - **New block prefix:** `pref` = running product of elements at block positions `[0 .. j - 1]` written in the current block.
- Therefore, `F(i) = (suf[j] × pref) % MOD` in **`O(1)` time**!
- Once `suf[j]` is read to compute `cur`, it is no longer needed for the rest of the current block, so we overwrite **`suf[j] = cur` in-place**. When `j == k - 1` completes the block, we run one backward pass over `suf` to convert the stored block values into suffix products and reset `pref = 1`.
- Total rebuild work across all `n` terms is `⌊(n - k) / k⌋ × k ≤ n`, keeping overall time strictly **`O(n)`** with just **one vector of size `k`**.

```cpp
// Intuition: Every size-k window spans a suffix of the previous k-block and a prefix of the current k-block, letting us compute each product in O(1) without division or modular inverses.
// Approach: 1. Fill suf[0..k-1] with suffix products of the initial array arr[0..k-1] modulo MOD and set pref = 1.
//           2. For i from k to n, let j = i % k and compute cur = (suf[j] * pref) % MOD.
//           3. If i == n, break and return cur.
//           4. Overwrite suf[j] = cur (in-place) and update pref = (pref * cur) % MOD.
//           5. Whenever j == k - 1 (current block is full), recompute suffix products backwards in-place and reset pref = 1.
// Time Complexity: O(n) - Initial suffix build is O(k), each step is O(1), and rebuilding happens every k steps for O(n) total work.
// Space Complexity: O(k) - Uses only a single vector suf of size k.
class Solution {
  public:
    int findNthTerm(int n, vector<int>& arr) {
        // code here: true O(n) time, O(k) space sliding window via block suffix/prefix products
        const long long MOD = 1e9 + 7;
        int k = arr.size();              // Block / window size
        vector<long long> suf(k);        // Stores previous block suffixes (reused for new block)

        suf[k - 1] = arr[k - 1] % MOD;
        for (int j = k - 2; j >= 0; j--) {
            suf[j] = (suf[j + 1] * (arr[j] % MOD)) % MOD; // Build initial suffix products
        }

        long long pref = 1;              // Running prefix product of current block
        long long cur = 0;               // Current term F(i)

        for (int i = k; i <= n; i++) {
            int j = i % k;               // Position within the k-sized block
            cur = (suf[j] * pref) % MOD; // Previous suffix * current prefix

            if (i == n)
                break;                   // Reached target term F(n)

            suf[j] = cur;                // Store F(i) in-place (old suf[j] no longer needed)
            pref = (pref * cur) % MOD;   // Extend current block prefix product

            if (j == k - 1) {            // Full block filled; rebuild suffix products
                for (int t = k - 2; t >= 0; t--) {
                    suf[t] = (suf[t + 1] * suf[t]) % MOD;
                }
                pref = 1;                // Reset prefix product for next block
            }
        }

        return (int)cur;
    }
};

/*
*
* Dry Run
*
* Input: n = 7, arr = [2, 3], k = 2
* Initial suf = [6, 3], pref = 1
* i = 2, j = 0 -> cur = (6 * 1) = 6, suf[0] = 6 (suf = [6, 3]), pref = 6
* i = 3, j = 1 -> cur = (3 * 6) = 18, suf[1] = 18 (suf = [6, 18]), pref = 108
* j == 1 rebuilds suf -> suf[0] = 18 * 6 = 108 (suf = [108, 18]), pref = 1
* i = 4, j = 0 -> cur = (108 * 1) = 108, suf[0] = 108 (suf = [108, 18]), pref = 108
* i = 5, j = 1 -> cur = (18 * 108) = 1944, suf[1] = 1944 (suf = [108, 1944]), pref = 209952
* j == 1 rebuilds suf -> suf[0] = 1944 * 108 = 209952 (suf = [209952, 1944]), pref = 1
* i = 6, j = 0 -> cur = (209952 * 1) = 209952, suf[0] = 209952, pref = 209952
* i = 7, j = 1 -> cur = (1944 * 209952) = 408146688, i == n so break
* Return 408146688
*
*/
```

---

### Complexity Comparison

| Approach | Time Complexity | Auxiliary Space | Handles `0 mod M`? |
| :--- | :---: | :---: | :---: |
| **Brute Force (DP)** | `O(n × k)` | `O(n)` | ✅ Yes |
| **Deque + Modular Inverse** | `O(n log MOD)` | `O(k)` | ❌ No (needs `arr[i] % MOD != 0`) |
| **Block Prefix/Suffix Window** | **`O(n)`** | **`O(k)`** | ✅ Yes |

---

## 💡 Key Insights

1. **Prevent Overflow with `long long`:** Since `MOD = 10⁹ + 7`, multiplying two values modulo `MOD` can reach `(10⁹ + 6)² ≈ 1.0 × 10¹⁸`, which safely fits inside a 64-bit signed `long long` (max `≈ 9.22 × 10¹⁸`) but overflows 32-bit `int`.
2. **Why Modular Inverse Works in Approach 2:** `10⁹ + 7` is prime, and the constraint `1 ≤ arr[i] ≤ 10⁹` guarantees `arr[i] % MOD ≠ 0`. Thus every term in the sequence is invertible mod `MOD` via Fermat's Little Theorem (`a⁻¹ ≡ a^(MOD - 2) mod MOD`). However, computing it costs `O(log MOD)` per step.
3. **Eliminating Division Completely (SWAG / Block Prefix-Suffix):** Rebuilding suffix products once every `k` steps amortizes to `O(1)` per element—turning multiplication into a pure **monoid sliding window** (matching the exact `O(n)` time and `O(k)` space expectations, and even handling zero terms cleanly).
4. **Alternative Mathematical View:** Notice that for `i > k`, dividing `F(i)` by `F(i - 1)` yields `F(i) = F(i - 1)² / F(i - k - 1) mod MOD` (equivalent to the deque + modular inverse step without tracking a separate running product).

---

## 🚀 Further Exploration

- **Sliding Window Aggregation (Two-Stack Queue):** Implement the same `O(n)` time, `O(k)` space sliding window product using two stacks storing running aggregates—a classic technique for any associative operator (product, GCD, min/max, matrix multiplication).
- **Nth Term of Sum Sequence (k-step Fibonacci):** Compare how addition replaces multiplication and subtraction eliminates the need for inverses entirely.
- **Matrix Exponentiation (for huge `n`):** If `n` were `10¹⁸` with small `k`, take discrete logs (modulo `φ(10⁹ + 7) = 10⁹ + 6`) on the exponent vector to reduce multiplication to linear recurrence exponentiation.

---

## 📚 References

- [GeeksforGeeks — Nth Term of Product Sequence](https://www.geeksforgeeks.org/problems/nth-term-in-product-of-previous-k-terms-series/1)
- Fermat's Little Theorem & Modular Multiplicative Inverse
- Sliding Window Aggregation (Prefix/Suffix Block Decomposition)

---

## 👨‍💻 Author

- [imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

![Dynamic Programming](https://img.shields.io/badge/Dynamic%20Programming-2E3440?style=flat-square)
![Deque](https://img.shields.io/badge/Deque-3B4252?style=flat-square)
![Modular Arithmetic](https://img.shields.io/badge/Modular%20Arithmetic-434C5E?style=flat-square)
![Sliding Window](https://img.shields.io/badge/Sliding%20Window-4C566A?style=flat-square)
![Arrays](https://img.shields.io/badge/Arrays-5E81AC?style=flat-square)