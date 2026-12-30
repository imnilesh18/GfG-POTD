# 🌉 Bridge and Torch

<p align="center">
  <a href="https://www.geeksforgeeks.org/problems/bridge-and-torch-problem/1">
    <img src="https://img.shields.io/badge/GeeksforGeeks-298D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white" alt="GeeksforGeeks" />
  </a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-F39C12?style=for-the-badge" alt="Difficulty: Medium" />
  <img src="https://img.shields.io/badge/Accuracy-80.22%25-2ECC71?style=for-the-badge" alt="Accuracy: 80.22%" />
  <img src="https://img.shields.io/badge/Points-4-3498DB?style=for-the-badge" alt="Points: 4" />
  <img src="https://img.shields.io/badge/License-MIT-9B59B6?style=for-the-badge" alt="License: MIT" />
</p>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 🧩 Problem Statement

Given an array `times[]` of positive distinct integers, where `times[i]` represents the time taken by the `i`-th person to cross a bridge. There are `n` people standing on one side of the bridge. They have **only one torch**, and the bridge cannot be crossed without it.

### Crossing Rules
- The bridge can hold **at most two people** at a time.
- When two people cross together, they must move at the **slower person's pace** (their crossing time is `max(times[i], times[j])`).
- The torch must be brought back whenever necessary so that the remaining people can cross the bridge.
- Find the **minimum total time** required for all people to cross the bridge.

> **Note:** A larger crossing time indicates a slower person.

---

## 📌 Examples

### Example 1
```text
Input: times[] = [1, 2, 5, 8]
Output: 15
Explanation:
First, the persons taking 1 and 2 minutes cross the bridge, taking 2 minutes.
Then, the person taking 1 minute returns with the torch, taking 1 minute.
Next, the persons taking 5 and 8 minutes cross the bridge, taking 8 minutes.
Then, the person taking 2 minutes returns with the torch, taking 2 minutes.
Finally, the persons taking 1 and 2 minutes cross again, taking 2 minutes.
Thus, the minimum total time is 2 + 1 + 8 + 2 + 2 = 15 minutes.
```

### Example 2
```text
Input: times[] = [10, 20, 30]
Output: 60
Explanation: The minimum total time is 20 + 10 + 30 = 60 minutes.
```

<details>
<summary><strong>📖 Example Breakdown — Why <code>[1, 2, 5, 8]</code> Takes 15 Minutes Instead of 19</strong></summary>

<br />

A common first instinct is to let the fastest person (`1`) escort every other person one by one:
1. `1` and `8` cross (`8` min) → `1` returns (`1` min)
2. `1` and `5` cross (`5` min) → `1` returns (`1` min)
3. `1` and `2` cross (`2` min)
- **Total = `8 + 1 + 5 + 1 + 2 = 17` minutes** (suboptimal!).

Why can we do better? Because `5` and `8` are **both slow**. If they cross **together**, the `5`-minute crossing cost is completely absorbed by the `8`-minute crossing! To avoid having `5` or `8` walk back with the torch, we send `1` and `2` across ahead of time so `2` is waiting on the far side to carry the torch back:

| Step | Action | Left Bank | Right Bank | Torch Location | Time |
| :---: | :--- | :---: | :---: | :---: | :---: |
| **Start** | Initial state | `{1, 2, 5, 8}` | `{}` | Left | `0` |
| **1** | `1` and `2` cross together | `{5, 8}` | `{1, 2}` | Right | `+2` |
| **2** | `1` returns with torch | `{1, 5, 8}` | `{2}` | Left | `+1` |
| **3** | `5` and `8` cross together | `{1}` | `{2, 5, 8}` | Right | `+8` |
| **4** | `2` returns with torch | `{1, 2}` | `{5, 8}` | Left | `+2` |
| **5** | `1` and `2` cross together | `{}` | `{1, 2, 5, 8}` | Right | `+2` |

- **Total Minimum Time:** `2 + 1 + 8 + 2 + 2 = 15` minutes.

</details>

---

## 📏 Constraints & Expected Complexities

> - `1 ≤ times.size(), times[i] ≤ 10^5`
> - All elements of `times` are **distinct**.
> - **Expected Time Complexity:** `O(n log n)`
> - **Expected Auxiliary Space:** `O(1)`

---

## 💡 Solution Approaches

### 1. Brute-Force Approach (Bitmask State-Space Search / Memoized DP)

#### Summary & Intuition
Without exploiting any greedy ordering property, we can model the exact state of the puzzle using a bitmask `leftMask` (representing which people are still on the starting side) and a boolean `torchOnRight` indicating which side currently holds the torch.
- When the torch is on the **left**, try every single person and every pair of people on the left to cross to the right.
- When the torch is on the **right**, try sending any single person on the right back to the left with the torch (sending two people back is never helpful).
- Use memoization over `(leftMask, torchOnRight)` to avoid recomputing identical states. While exact for tiny `n` (`n <= 15`), `2^n` states exceed limits for `n = 10^5`.

```cpp
// Intuition: Model the puzzle as a shortest-path search over states defined by who is on the left bank and which side has the torch.
// Approach: Use recursion with memoization over (leftMask, torchOnRight), trying all 1- or 2-person forward trips and 1-person return trips.
// Time Complexity: O(2^n * n^2) since there are 2 * 2^n states and up to O(n^2) pairs per forward transition.
// Space Complexity: O(2^n) to store the memoization table and recursion stack.
class Solution {
  private:
    int solve(int leftMask, int torchRight, int n, vector<int>& times, vector<vector<int>>& dp) {
        if (leftMask == 0) { // Everyone has crossed to the right bank
            return 0;
        }
        if (dp[leftMask][torchRight] != -1) { // Return cached result
            return dp[leftMask][torchRight];
        }

        int ans = INT_MAX;

        if (torchRight == 0) { // Torch is on the left bank: send 1 or 2 people right
            for (int i = 0; i < n; i++) {
                if (leftMask & (1 << i)) {
                    // Single person crosses
                    int nextMask = leftMask ^ (1 << i);
                    ans = min(ans, times[i] + solve(nextMask, 1, n, times, dp));

                    // Pair of people crosses together
                    for (int j = i + 1; j < n; j++) {
                        if (leftMask & (1 << j)) {
                            int pairMask = nextMask ^ (1 << j);
                            int crossTime = max(times[i], times[j]);
                            ans = min(ans, crossTime + solve(pairMask, 1, n, times, dp));
                        }
                    }
                }
            }
        } else { // Torch is on the right bank: send 1 person back left
            for (int i = 0; i < n; i++) {
                if (!(leftMask & (1 << i))) {
                    int nextMask = leftMask | (1 << i);
                    ans = min(ans, times[i] + solve(nextMask, 0, n, times, dp));
                }
            }
        }

        return dp[leftMask][torchRight] = ans;
    }

  public:
    int minTime(vector<int>& times) {
        int n = times.size();
        int fullMask = (1 << n) - 1; // All n people start on the left bank
        vector<vector<int>> dp(1 << n, vector<int>(2, -1));
        return solve(fullMask, 0, n, times, dp);
    }
};

/*
*
* Dry Run
*
* Input: times = [10, 20, 30]
*
* n = 3, fullMask = 111 (binary)
* Forward trip: 10 and 20 cross -> time = 20, leftMask = 100, torchRight = 1
* Return trip: 10 returns -> time = 10, leftMask = 101, torchRight = 0
* Forward trip: 10 and 30 cross -> time = 30, leftMask = 000, torchRight = 1
* Base case reached: leftMask = 0 -> returns 0
* Total minimum time = 20 + 10 + 30 = 60
*
* Output: 60
*
*/
```

---

### 2. Dynamic Programming Approach (Sorting + Tabulation DP)

#### Summary & Intuition
First, sort `times` in ascending order so `times[0] < times[1] < ... < times[n - 1]`. Let `dp[i]` represent the minimum time needed for the **first `i` fastest people** to cross the bridge (and end with the torch on the right bank).

- **Base cases:**
  - `dp[1] = times[0]` (1 person crosses directly).
  - `dp[2] = times[1]` (both cross together).
  - `dp[3] = times[0] + times[1] + times[2]` (fastest escorts both others).
- **Transition for `i >= 4`:** To get the `i`-th slowest person (`times[i - 1]`) across, there are only two optimal patterns:
  1. **Escort individually (`dp[i - 1]` transition):** The first `i - 1` people cross (`dp[i - 1]`), the fastest (`times[0]`) returns with the torch (`+ times[0]`), and the fastest crosses with the `i`-th person (`+ times[i - 1]`).
  2. **Pair the two slowest together (`dp[i - 2]` transition):** The first `i - 2` people cross (`dp[i - 2]`), `times[0]` returns (`+ times[0]`), the two slowest (`times[i - 2]` and `times[i - 1]`) cross together (`+ times[i - 1]`), `times[1]` returns (`+ times[1]`), and `times[0]` and `times[1]` cross again (`+ times[1]`).

```cpp
// Intuition: Sorting lets us express the minimum time for the first i people using optimal subproblems for i - 1 and i - 2 people.
// Approach: Sort times ascending, initialize dp[1..3], and compute dp[i] = min(dp[i-1] + t[0] + t[i-1], dp[i-2] + t[0] + 2*t[1] + t[i-1]).
// Time Complexity: O(n log n) due to sorting the array, followed by an O(n) dynamic programming loop.
// Space Complexity: O(n) to store the 1D dynamic programming array of size n + 1.
class Solution {
  public:
    int minTime(vector<int>& times) {
        int n = times.size();
        sort(times.begin(), times.end()); // Sort people from fastest to slowest

        if (n == 1) return times[0]; // Single person crosses directly
        if (n == 2) return times[1]; // Two people cross together

        vector<int> dp(n + 1, 0);
        dp[1] = times[0];
        dp[2] = times[1];
        dp[3] = times[0] + times[1] + times[2]; // Fastest escorts both remaining people

        for (int i = 4; i <= n; i++) {
            int oneByOne = dp[i - 1] + times[0] + times[i - 1]; // Fastest escorts ith person alone
            int pairSlowest = dp[i - 2] + times[0] + 2 * times[1] + times[i - 1]; // Two slowest cross together
            dp[i] = min(oneByOne, pairSlowest);
        }

        return dp[n];
    }
};

/*
*
* Dry Run
*
* Input: times = [1, 2, 5, 8]
*
* Sorted times = [1, 2, 5, 8], n = 4
* dp[1] = 1
* dp[2] = 2
* dp[3] = 1 + 2 + 5 = 8
* i = 4:
* oneByOne = dp[3] + times[0] + times[3] = 8 + 1 + 8 = 17
* pairSlowest = dp[2] + times[0] + 2 * times[1] + times[3] = 2 + 1 + 4 + 8 = 15
* dp[4] = min(17, 15) = 15
*
* Output: 15
*
*/
```

---

### 3. Space-Optimized Greedy / DP Approach (Optimal — `O(n log n)` Time, `O(1)` Space)

#### Summary & Intuition
Notice that in the DP recurrence above, moving the two slowest remaining people (`times[n - 2]` and `times[n - 1]`) across the bridge always reduces the problem from `n` people to `n - 2` people using the cheaper of two fixed strategies:
1. **Strategy 1 (Two fastest shuttle the two slowest):**
   - `times[0]` and `times[1]` cross (`times[1]`)
   - `times[0]` returns (`times[0]`)
   - `times[n - 2]` and `times[n - 1]` cross (`times[n - 1]`)
   - `times[1]` returns (`times[1]`)
   - **Cost:** `times[0] + 2 * times[1] + times[n - 1]`
2. **Strategy 2 (Fastest escorts each slow person individually):**
   - `times[0]` and `times[n - 1]` cross (`times[n - 1]`)
   - `times[0]` returns (`times[0]`)
   - `times[0]` and `times[n - 2]` cross (`times[n - 2]`)
   - `times[0]` returns (`times[0]`)
   - **Cost:** `2 * times[0] + times[n - 2] + times[n - 1]`

We repeatedly pick `min(strategy1, strategy2)` and decrement `n` by `2` until `n <= 3`, then handle the remaining `1`, `2`, or `3` fastest people in `O(1)` time without any auxiliary array!

```cpp
// Intuition: Always eliminate the two slowest remaining people using the cheaper of two shuttle strategies until at most 3 people remain.
// Approach: Sort times ascending, repeatedly add min(t[0] + 2*t[1] + t[n-1], 2*t[0] + t[n-2] + t[n-1]) while n > 3 reducing n by 2, then resolve the remaining 1 to 3 people.
// Time Complexity: O(n log n) for sorting the array; the greedy reduction loop runs in O(n) time.
// Space Complexity: O(1) auxiliary space since no extra data structures are allocated.
class Solution {
  public:
    int minTime(vector<int>& times) {
        sort(times.begin(), times.end()); // Sort crossing times in ascending order
        int n = times.size();
        int totalTime = 0;

        while (n > 3) { // Move the two slowest remaining people across in each iteration
            int shuttleTwoFastest = times[0] + 2 * times[1] + times[n - 1]; // Strategy 1: 1 & 2 shuttle n-2 & n-1
            int escortByFastest = 2 * times[0] + times[n - 2] + times[n - 1]; // Strategy 2: 1 escorts both individually

            totalTime += min(shuttleTwoFastest, escortByFastest);
            n -= 2; // Two slowest people have now crossed
        }

        if (n == 3) { // Fastest person escorts the other two
            totalTime += times[0] + times[1] + times[2];
        } else if (n == 2) { // Both remaining people cross together
            totalTime += times[1];
        } else { // Only one person exists
            totalTime += times[0];
        }

        return totalTime;
    }
};

/*
*
* Dry Run
*
* Input: times = [1, 2, 5, 8]
*
* Sorted times = [1, 2, 5, 8], n = 4, totalTime = 0
* Iteration 1 (n = 4 > 3):
* shuttleTwoFastest = 1 + 2 * 2 + 8 = 13
* escortByFastest = 2 * 1 + 5 + 8 = 15
* totalTime += min(13, 15) -> totalTime = 13
* n becomes 4 - 2 = 2
* Loop terminates since n = 2 <= 3
* Remaining n == 2: totalTime += times[1] -> 13 + 2 = 15
*
* Output: 15
*
*/
```

---

## 📊 Complexity Comparison

| Approach | Technique | Time Complexity | Auxiliary Space | Verdict |
| :--- | :--- | :---: | :---: | :--- |
| **Brute Force** | Bitmask Memoized DP | `O(2^n · n²)` | `O(2^n)` | TLE for `n > 15` |
| **Tabulation DP** | Sorting + 1D DP | `O(n log n)` | `O(n)` | Passes time, uses extra `O(n)` space |
| **Space-Optimized Greedy/DP** | Sorting + Two-Strategy Reduction | **`O(n log n)`** | **`O(1)`** | **Optimal** |

---

## 🔑 Key Insights

1. **When is Strategy 1 better than Strategy 2?**
   Comparing the two formulas:
   $$\text{Strategy 1: } t_0 + 2t_1 + t_{n-1} \quad \text{vs.} \quad \text{Strategy 2: } 2t_0 + t_{n-2} + t_{n-1}$$
   Subtracting $(t_0 + t_{n-1})$ from both sides reveals the exact decision threshold:
   $$2t_1 < t_0 + t_{n-2}$$
   - Whenever the second-fastest person is **fast enough** (`2 * times[1] < times[0] + times[n - 2]`), pairing the two slowest people together saves time (e.g., `[1, 2, 5, 8]` → `2*2 < 1 + 5`).
   - Whenever the second-fastest person is **relatively slow** (`2 * times[1] >= times[0] + times[n - 2]`), having the single fastest person escort everyone individually is cheaper (e.g., `[1, 10, 11, 12]` → `2*10 >= 1 + 11`, so Strategy 2 wins with `35` instead of `43`).
2. **Why no other crossing order can beat these two strategies:**
   The slowest person (`times[n - 1]`) must cross at some point. Either they cross paired with the second-slowest (`times[n - 2]`)—which requires two fast shuttles (`times[0]` and `times[1]`) already on the destination side—or they cross paired with `times[0]`. Any other pairing strictly wastes time.
3. **In-place reduction achieves `O(1)` space:**
   Because `dp[i]` only depends on `dp[i - 2]` once we unroll the `dp[i - 1]` choice into Strategy 2, shrinking `n` by `2` from the right end of the sorted array eliminates the DP table completely.

---

## 🚀 Further Exploration

- **Reconstruct the Crossing Sequence:** Modify the optimal solution to print the exact sequence of forward and return crossings (who crosses at each step), not just the minimum total time.
- **Bridge Capacity `k` (`k > 2`):** How does the recurrence generalize if the bridge can hold up to `k` people at once instead of `2`?
- **Related GeeksforGeeks Problems:**
  - [Minimum Cost of Ropes](https://www.geeksforgeeks.org/problems/minimum-cost-of-ropes-1587115620/1) (Greedy pairing optimization)
  - [Activity Selection](https://www.geeksforgeeks.org/problems/activity-selection-1587115620/1) (Sorting + Greedy decision making)
  - [Maximize Toys](https://www.geeksforgeeks.org/problems/maximize-toys0331/1) (Sorting + Greedy)

---

## 📚 References

- [GeeksforGeeks Problem — Bridge and Torch](https://www.geeksforgeeks.org/problems/bridge-and-torch-problem/1)
- [Bridge and Torch Problem — Wikipedia](https://en.wikipedia.org/wiki/Bridge_and_torch_problem)

---

## 🏷️ Tags

`#GeeksforGeeks` `#BridgeAndTorch` `#Medium` `#DynamicProgramming` `#Greedy` `#Sorting` `#C++` `#DSA`

---

## 👨‍💻 Author

- [imnilesh18](https://github.com/imnilesh18)