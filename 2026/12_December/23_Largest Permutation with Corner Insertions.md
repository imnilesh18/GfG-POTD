# 🟩 Largest Permutation with Corner Insertions

<div align="center">

[![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-Problem-2F8D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white)](https://www.geeksforgeeks.org/problems/lexicographically-largest-permutation/1)
[![Difficulty](https://img.shields.io/badge/Difficulty-Easy-2CBB5D?style=for-the-badge)](https://www.geeksforgeeks.org/problems/lexicographically-largest-permutation/1)
[![Accuracy](https://img.shields.io/badge/Accuracy-74.2%25-blue?style=for-the-badge)](https://www.geeksforgeeks.org/problems/lexicographically-largest-permutation/1)
[![Points](https://img.shields.io/badge/Points-2-orange?style=for-the-badge)](https://www.geeksforgeeks.org/problems/lexicographically-largest-permutation/1)
[![Submissions](https://img.shields.io/badge/Submissions-5K%2B-purple?style=for-the-badge)](https://www.geeksforgeeks.org/problems/lexicographically-largest-permutation/1)
[![License](https://img.shields.io/badge/License-MIT-lightgrey?style=for-the-badge)](./LICENSE)

</div>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 📋 Problem Statement

Given an array `arr[]` of positive integers, construct a result array representing the **lexicographically largest possible permutation** subject to the following rules:

1. The result array is initially **empty**.
2. Process the elements of `arr[]` strictly from **left to right**.
3. For each processed element of `arr[]`, insert it either at the **beginning** (front) or at the **end** (back) of the result array.

*(Remember: with `arr.size()` up to $10^5$, an $O(n)$ solution with $O(n)$ auxiliary space is expected.)*

---

## 🧪 Examples

### Example 1
```text
Input:  arr[] = [3, 1, 2, 4]
Output: [4, 3, 1, 2]
Explanation: Insert 3 into the empty array. Append 1 and 2 at the end, then
insert 4 at the beginning to obtain the lexicographically largest permutation.
```

### Example 2
```text
Input:  arr[] = [2, 5, 1, 7, 3]
Output: [7, 5, 2, 1, 3]
Explanation: Insert 2 at the beginning, followed by 5 and 7 at the beginning.
Append 1 and 3 at the end to obtain the lexicographically largest permutation.
```

### Example 3
```text
Input:  arr[] = [1, 2, 3, 4]
Output: [4, 3, 2, 1]
Explanation: Insert each element at the beginning to obtain the lexicographically
largest permutation.
```

<details>
<summary><strong>📖 Example Breakdown (<code>arr[] = [3, 1, 2, 4]</code>)</strong></summary>

<br>

Out of all $2^{4-1} = 8$ valid permutations formed by corner insertions:
`[3, 1, 2, 4]`, `[1, 3, 2, 4]`, `[2, 3, 1, 4]`, `[2, 1, 3, 4]`, `[4, 1, 3, 2]`, `[4, 2, 3, 1]`, `[4, 2, 1, 3]`, and **`[4, 3, 1, 2]`** — the largest is `[4, 3, 1, 2]`.

| Step | Index `i` | Element `arr[i]` | Current `dq.front()` | Condition (`arr[i] >= dq.front()`) | Action | Deque State |
| :-: | :-: | :-: | :-: | :-: | :--- | :--- |
| 1 | `0` | `3` | *(empty)* | — | Insert first element | `[3]` |
| 2 | `1` | `1` | `3` | `1 >= 3` (False) | `push_back(1)` | `[3, 1]` |
| 3 | `2` | `2` | `3` | `2 >= 3` (False) | `push_back(2)` | `[3, 1, 2]` |
| 4 | `3` | `4` | `3` | `4 >= 3` (True) | `push_front(4)` | **`[4, 3, 1, 2]`** |

</details>

---

## 🔒 Constraints

> - $1 \le \text{arr.size()} \le 10^5$
> - $1 \le \text{arr}[i] \le 10^9$
>
> **Expected Complexities:**
> - **Time Complexity:** $O(n)$
> - **Auxiliary Space:** $O(n)$

---

## 🧠 Solution Approaches

### 1. Brute Force — Recursion / Backtracking (TLE)

**Summary & Intuition:**
After placing `arr[0]` into the empty deque (inserting at the front or back produces the exact same 1-element deque), every subsequent element `arr[i]` has exactly two choices: push to the front or push to the back. Exploring all $2^{n-1}$ branches and keeping the lexicographically maximum array guarantees the right answer, but exponential time makes it infeasible for $n = 10^5$.

```cpp
// Intuition: Every element after arr[0] has only two legal positions (front or back), so exploring all 2^(n-1) arrangements guarantees finding the lexicographically largest permutation.
// Approach: Insert arr[0] into a deque, then recursively try push_front and push_back for each remaining index i. At i == n, convert the deque to a vector and update best if the new permutation is lexicographically greater.
// Time Complexity: O(n * 2^n) — explores 2^(n-1) branches and spends O(n) at each leaf to copy and compare vectors.
// Space Complexity: O(n) — recursion stack depth is n, plus deque and best vector of size n.
class Solution {
  public:
    void solve(int i, vector<int> &arr, deque<int> &dq, vector<int> &best) {
        if (i == arr.size()) {
            vector<int> curr(dq.begin(), dq.end()); // convert current state to vector
            if (best.empty() || curr > best) {
                best = curr;                         // keep lexicographically largest array
            }
            return;
        }

        dq.push_front(arr[i]);                       // choice 1: insert at beginning
        solve(i + 1, arr, dq, best);
        dq.pop_front();                              // undo front insertion

        dq.push_back(arr[i]);                        // choice 2: insert at end
        solve(i + 1, arr, dq, best);
        dq.pop_back();                               // undo back insertion
    }

    vector<int> largestPermutation(vector<int> &arr) {
        // code here: explore all front/back insertion choices recursively
        deque<int> dq;
        vector<int> best;
        dq.push_back(arr[0]);                        // place first element into empty deque
        solve(1, arr, dq, best);
        return best;
    }
};

/*
*
* Dry Run
*
* Input: arr = [3, 1, 2], n = 3
* Start: dq = [3], best = []
*
* i = 1, arr[1] = 1, try push_front -> dq = [1, 3]
*   i = 2, arr[2] = 2, push_front -> [2, 1, 3] -> best = [2, 1, 3]
*   i = 2, arr[2] = 2, push_back  -> [1, 3, 2] -> smaller than best
*
* i = 1, arr[1] = 1, try push_back -> dq = [3, 1]
*   i = 2, arr[2] = 2, push_front -> [2, 3, 1] -> smaller than best? no, larger -> best = [2, 3, 1]
*   i = 2, arr[2] = 2, push_back  -> [3, 1, 2] -> larger than best -> best = [3, 1, 2]
*
* Output: [3, 1, 2]
*
*/
```

---

### 2. Optimized — Greedy + Deque (`O(n)`)

**Summary & Intuition:**
Lexicographical order is dominated from left to right: maximizing the **first element** beats every possible arrangement of the remaining elements. As we scan `arr[]` from left to right, `dq.front()` always holds the largest element seen so far. If `arr[i] >= dq.front()`, inserting it at the front improves (or matches and improves at the next position) the leading prefix; otherwise, inserting it at the back protects the larger element already at the front. Using a `std::deque` gives $O(1)$ insertion at both ends instead of the $O(n)$ shift cost of `vector::insert(begin())`.

```cpp
// Intuition: Lexicographical order depends first and foremost on the leftmost element, so greedily placing any element >= the current front at the beginning always produces the largest possible leading prefix.
// Approach: Push arr[0] into a deque. For each remaining element arr[i], if arr[i] >= dq.front(), push it to the front; otherwise, push it to the back. Finally, return a vector built from the deque.
// Time Complexity: O(n) — single linear scan over arr[] with O(1) push_front/push_back operations, followed by O(n) conversion to vector.
// Space Complexity: O(n) — deque and returned vector each store n elements.
class Solution {
  public:
    vector<int> largestPermutation(vector<int> &arr) {
        // code here: greedily insert at front when arr[i] >= dq.front(), else at back
        int n = arr.size();                       // total number of elements
        deque<int> dq;                            // O(1) insertions at both ends

        dq.push_back(arr[0]);                     // seed deque with the first element

        for (int i = 1; i < n; i++) {
            if (arr[i] >= dq.front()) {
                dq.push_front(arr[i]);            // maximize leading element (handles ties too)
            } else {
                dq.push_back(arr[i]);             // keep larger element at the front
            }
        }

        return vector<int>(dq.begin(), dq.end()); // copy deque elements into result vector
    }
};

/*
*
* Dry Run
*
* Input: arr = [2, 5, 1, 7, 3], n = 5
* Start: dq = [2]
*
* i = 1, arr[1] = 5, dq.front() = 2 -> 5 >= 2 is true  -> push_front(5) -> dq = [5, 2]
* i = 2, arr[2] = 1, dq.front() = 5 -> 1 >= 5 is false -> push_back(1)  -> dq = [5, 2, 1]
* i = 3, arr[3] = 7, dq.front() = 5 -> 7 >= 5 is true  -> push_front(7) -> dq = [7, 5, 2, 1]
* i = 4, arr[4] = 3, dq.front() = 7 -> 3 >= 7 is false -> push_back(3)  -> dq = [7, 5, 2, 1, 3]
*
* Output: [7, 5, 2, 1, 3]
*
*/
```

---

## 📊 Complexity Comparison

| Approach | Time Complexity | Auxiliary Space | Verdict (`n = 10^5`) |
| :--- | :---: | :---: | :---: |
| **Brute Force (Backtracking)** | $O(n \cdot 2^n)$ | $O(n)$ | TLE |
| **Greedy + `vector::insert(begin())`** | $O(n^2)$ | $O(n)$ | TLE |
| **Greedy + `std::deque`** | **$O(n)$** | **$O(n)$** | **Accepted** |

---

## 💡 Key Insights

- **Front-Maximum Invariant:** By induction, `dq.front()` is always the **maximum** element among `arr[0..i-1]`. Putting any `arr[i] < dq.front()` at the front would strictly lower index `0` and permanently lose lexicographical priority, while putting `arr[i] >= dq.front()` at the front strictly maintains or improves the front prefix.
- **Why `>=` Instead of `>` (Tie Handling):** Suppose `dq = [3, 1, 2]` and the next element is `3`. Pushing to the front gives `[3, 3, 1, 2]`, while pushing to the back gives `[3, 1, 2, 3]`. Because every element after `dq.front()` is $\le$ `dq.front()`, placing a tied maximum at index `1` (via `push_front`) always equals or beats placing it at the end.
- **Why `std::deque` Matters:** Inserting at index `0` of a `std::vector` shifts all existing elements in $O(n)$ time, turning the loop into $O(n^2)$. A `std::deque` supports both `push_front` and `push_back` in $O(1)$ time, keeping total runtime strictly linear.
- **Corner Case (`n = 1`):** Initializing `dq` with `arr[0]` and starting the loop at `i = 1` handles single-element arrays cleanly without accessing `dq.front()` on an empty deque.

---

## 🚀 Further Exploration

- [Lexicographically largest permutation transformation — GeeksforGeeks](https://www.geeksforgeeks.org/dsa/lexicographically-largest-permutation-transformation/)
- [Lexicographically largest permutation possible by a swap that is smaller than a given array — GeeksforGeeks](https://www.geeksforgeeks.org/dsa/lexicographically-largest-permutation-possible-by-a-swap-that-is-smaller-than-a-given-array/)
- [Lexicographically largest permutation of array possible by reversing suffix subarrays — GeeksforGeeks](https://www.geeksforgeeks.org/dsa/lexicographically-largest-permutation-of-array-possible-by-reversing-suffix-subarrays/)
- **Follow-Up:** How would the greedy rule change if we wanted the **lexicographically smallest** permutation instead? *(Flip the condition to `arr[i] <= dq.front()`!)*

---

## 📚 References

- [GeeksforGeeks Practice — Largest Permutation with Corner Insertions](https://www.geeksforgeeks.org/problems/lexicographically-largest-permutation/1)
- [GeeksforGeeks Editorial — Lexicographically largest permutation by sequentially inserting Array](https://www.geeksforgeeks.org/dsa/lexicographically-largest-permutation-by-sequentially-inserting-array-elements-at-ends/)

---

## 👨‍💻 Author

- [imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

`#GeeksforGeeks` `#GFG` `#Easy` `#Greedy` `#Deque` `#Arrays` `#Algorithms` `#CPlusPlus` `#DSA`