# 🟧 Initial Arrangement of Cards

<p align="left">
  <a href="https://www.geeksforgeeks.org/problems/card-rotation5834/1"><img src="https://img.shields.io/badge/GeeksforGeeks-Card%20Rotation-2F8D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white" alt="GeeksforGeeks" /></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-FFB800?style=for-the-badge" alt="Difficulty: Medium" />
  <img src="https://img.shields.io/badge/Accuracy-52.56%25-4C9AFF?style=for-the-badge" alt="Accuracy: 52.56%" />
  <img src="https://img.shields.io/badge/Submissions-15K%2B-6F42C1?style=for-the-badge" alt="Submissions: 15K+" />
  <img src="https://img.shields.io/badge/Points-4-00B8A3?style=for-the-badge" alt="Points: 4" />
  <img src="https://img.shields.io/badge/Language-C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="Language: C++" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License: MIT" />
</p>

> ⚠️ **Educational Use Only:** This repository and its content are intended solely for educational purposes. Solutions are provided for learning, practice, and reference only. Problem statement and test cases are based on the GeeksforGeeks problem.

---

## 📑 Table of Contents

- [Problem Statement](#-problem-statement)
- [Examples](#-examples)
- [Constraints](#-constraints)
- [Solution Approaches](#-solution-approaches)
  - [Approach 1: Brute Force — Try All Permutations](#approach-1-brute-force--try-all-permutations-on--n2-time-on-space)
  - [Approach 2: Better — Simulate Empty Slots with Queue](#approach-2-better--simulate-empty-slots-with-queue-on2-time-on-space)
  - [Approach 3: Expected / Optimal — Fenwick Tree with Binary Lifting](#approach-3-expected--optimal--fenwick-tree-with-binary-lifting-on-log-n-time-on-space)
- [Complexity Comparison](#-complexity-comparison)
- [Key Insights](#-key-insights)
- [Further Exploration](#-further-exploration)
- [References](#-references)
- [Author](#-author)
- [Tags](#-tags)
- [License](#-license)

---

## 📝 Problem Statement

Given `n` cards numbered from `1` to `n`, find an **initial arrangement** of these cards such that the following process removes the cards in the exact order `1, 2, 3, …, n`.

Do the following for every number `k` from `1` to `n`:

1. **Move** the first `k` cards one at a time. Each time, take the card from the front and place it at the back of the deck.
2. After performing these `k` moves, **remove** the card at the front of the deck.
3. The removed card **must be equal to `k`**. If it is, continue to the next value of `k`. Otherwise, the arrangement is invalid.

Return the **initial arrangement** of the cards.

> **Note:** **Exactly one** valid arrangement exists for every `n`.

---

## 📊 Examples

### Example 1

```text
Input:  n = 4
Output: [2, 1, 4, 3]
```

### Example 2

```text
Input:  n = 3
Output: [3, 1, 2]
```

<details>
<summary><b>📖 Example Breakdown (Click to Expand)</b></summary>

<br>

#### Walkthrough — Example 1 (`n = 4`, Initial Deck: `[2, 1, 4, 3]`)

```text
Initial Deck: [2, 1, 4, 3]

k = 1:
  Rotate 1 card front -> back : [1, 4, 3, 2]
  Remove front card (1 == 1)  : [4, 3, 2]       ✓ Removed 1

k = 2:
  Rotate 2 cards front -> back: [4, 3, 2] -> [3, 2, 4] -> [2, 4, 3]
  Remove front card (2 == 2)  : [4, 3]          ✓ Removed 2

k = 3:
  Rotate 3 cards front -> back: [4, 3] -> [3, 4] -> [4, 3] -> [3, 4]
  Remove front card (3 == 3)  : [4]             ✓ Removed 3

k = 4 (last card remaining):
  Only 1 card left ([4]), which is removed as 4 ✓ Removed 4
```

#### Walkthrough — Example 2 (`n = 3`, Initial Deck: `[3, 1, 2]`)

```text
Initial Deck: [3, 1, 2]

k = 1:
  Rotate 1 card front -> back : [1, 2, 3]
  Remove front card (1 == 1)  : [2, 3]          ✓ Removed 1

k = 2:
  Rotate 2 cards front -> back: [2, 3] -> [3, 2] -> [2, 3]
  Remove front card (2 == 2)  : [3]             ✓ Removed 2

k = 3 (last card remaining):
  Only 1 card left ([3]), which is removed as 3 ✓ Removed 3
```

</details>

---

## 🔒 Constraints

> - `1 ≤ n ≤ 10^5`
>
> **Expected Complexities**
> - **Time Complexity:** `O(n log n)`
> - **Auxiliary Space:** `O(n)`

---

## 💡 Solution Approaches

Instead of guessing card values up front, the core trick behind the better and optimal solutions is to **simulate empty slots** indexed `0` to `n - 1` (or `1` to `n`). Each time the rules dictate rotating `k` cards and removing the front card, whichever empty slot lands at the front **must** initially hold card `k`.

---

### Approach 1: Brute Force — Try All Permutations (`O(n! * n^2)` Time, `O(n)` Space)

Generate every permutation of `[1, 2, ..., n]` using `std::next_permutation`, simulate the exact card-rotation process using a `deque<int>`, and return the first permutation that removes cards in the order `1, 2, ..., n`. This directly follows the problem definition, though it becomes unusable beyond very small values of `n` (roughly `n ≤ 9`).

```cpp
// Intuition: Directly test every possible ordering of cards [1..n] until finding the unique arrangement that yields 1, 2, ..., n under the rotation rules.
// Approach: Initialize perm as [1..n], iterate over all permutations via next_permutation, copy into a deque to simulate moving k front cards to the back and removing k, and return the first valid permutation.
// Time Complexity: O(n! * n^2) - Up to n! permutations are tested, and each simulation takes up to O(1 + 2 + ... + n) = O(n^2) deque operations.
// Space Complexity: O(n) - Stores the current permutation vector and simulation deque of size n.

class Solution {
  public:
    vector<int> rotation(int n) {
        vector<int> perm(n); // initial permutation [1, 2, ..., n]
        for (int i = 0; i < n; i++) {
            perm[i] = i + 1; // populate cards 1..n
        }

        do {
            deque<int> deck(perm.begin(), perm.end()); // copy candidate deck
            bool valid = true; // assume valid until mismatch

            for (int k = 1; k <= n && valid; k++) {
                for (int move = 0; move < k; move++) {
                    int card = deck.front(); // take front card
                    deck.pop_front(); // remove from front
                    deck.push_back(card); // place at back
                }

                if (deck.front() != k) { // check front card equals k
                    valid = false; // mismatch found
                } else {
                    deck.pop_front(); // remove matched card k
                }
            }

            if (valid) {
                return perm; // unique valid arrangement found
            }
        } while (next_permutation(perm.begin(), perm.end()));

        return {}; // unreachable since valid arrangement always exists
    }
};

/*
*
* Dry Run
*
* Input: n = 3
* Initial perm = [1, 2, 3]
* Try [1, 2, 3]: k=1 rotates to [2, 3, 1], front is 2 != 1 -> invalid
* Try [1, 3, 2]: k=1 rotates to [3, 2, 1], front is 3 != 1 -> invalid
* Try [2, 1, 3]: k=1 rotates to [1, 3, 2], remove 1 -> [3, 2]; k=2 rotates to [3, 2], front is 3 != 2 -> invalid
* Try [2, 3, 1]: k=1 rotates to [3, 1, 2], front is 3 != 1 -> invalid
* Try [3, 1, 2]: k=1 rotates to [1, 2, 3], remove 1 -> [2, 3]; k=2 rotates to [2, 3], remove 2 -> [3]; k=3 rotates to [3], remove 3 -> valid
* Output: [3, 1, 2]
*
*/
```

---

### Approach 2: Better — Simulate Empty Slots with Queue (`O(n^2)` Time, `O(n)` Space)

Rather than testing unknown permutations, track the **positions** (`0` to `n - 1`) of the cards in a `queue<int>`. For each `k` from `1` to `n`, rotate the queue `k % q.size()` times (since rotating a full cycle leaves the queue unchanged). The index now at the front is the exact slot where card `k` must have started, so assign `ans[idx] = k` and pop `idx`.

```cpp
// Intuition: Simulate the rotation process on empty slot indices [0..n-1] instead of guessing values; whichever slot lands at the front on step k must hold card k initially.
// Approach: Push indices 0..n-1 into a queue. For each k from 1 to n, rotate the queue by (k % q.size()) positions, pop the front index idx, and assign ans[idx] = k.
// Time Complexity: O(n^2) - Across all k from 1 to n, (k % q.size()) can still be O(k) for the first half of steps, leading to O(n^2) total queue operations.
// Space Complexity: O(n) - The queue and result vector each store n integers.

class Solution {
  public:
    vector<int> rotation(int n) {
        queue<int> q; // stores indices of remaining empty slots
        for (int i = 0; i < n; i++) {
            q.push(i); // initially all slots 0..n-1 are empty
        }

        vector<int> ans(n, 0); // final card arrangement

        for (int k = 1; k <= n; k++) {
            int moves = k % q.size(); // skip redundant full rotations
            for (int i = 0; i < moves; i++) {
                q.push(q.front()); // move front slot to back
                q.pop(); // remove from front
            }

            int idx = q.front(); // target empty slot for card k
            q.pop(); // occupy and remove slot from queue
            ans[idx] = k; // assign card k to its initial position
        }

        return ans; // return valid initial arrangement
    }
};

/*
*
* Dry Run
*
* Input: n = 4
* Initial queue q = [0, 1, 2, 3], ans = [0, 0, 0, 0]
* k = 1: moves = 1 % 4 = 1 -> rotate to [1, 2, 3, 0], pop idx = 1, ans[1] = 1, q = [2, 3, 0]
* k = 2: moves = 2 % 3 = 2 -> rotate to [0, 2, 3], pop idx = 0, ans[0] = 2, q = [2, 3]
* k = 3: moves = 3 % 2 = 1 -> rotate to [3, 2], pop idx = 3, ans[3] = 3, q = [2]
* k = 4: moves = 4 % 1 = 0 -> front is 2, pop idx = 2, ans[2] = 4, q = []
* Output: [2, 1, 4, 3]
*
*/
```

> **Why this fails for `n = 10^5`:** When `k ≤ n / 2`, we have `q.size() = n - k + 1 > k`, so `k % q.size() == k`. The inner loop executes `1 + 2 + … + n/2 ≈ n² / 8` operations (~`1.25 × 10⁹` for `n = 10⁵`), causing **Time Limit Exceeded (TLE)**.

---

### Approach 3: Expected / Optimal — Fenwick Tree with Binary Lifting (`O(n log n)` Time, `O(n)` Space)

To meet the `O(n log n)` requirement for `n ≤ 10^5`, we replace the linear queue rotation with direct **order-statistic jumps** over the remaining empty slots using a **1-indexed Fenwick Tree (Binary Indexed Tree)**:

1. Represent every slot `1..n` as `1` (empty) in the BIT. Initialize the tree in `O(n)` time by propagating each node's value to its parent (`i + (i & -i)`).
2. Maintain `pos` — the **0-based rank** of the current front card among the `rem = n - k + 1` remaining empty slots (initially `pos = 0`).
3. Moving `k` cards front-to-back simply updates the front rank to `pos = (pos + k) % rem` in `O(1)` time.
4. Use **binary lifting** on the BIT (`findKth(pos + 1)`) to locate the exact 1-based slot index `slot` whose prefix sum reaches `pos + 1` in **`O(log n)`** time (avoiding the extra `log n` factor of binary search + prefix sum!).
5. Place card `k` at `ans[slot - 1] = k` and mark `slot` as occupied with `update(slot, -1)` in `O(log n)` time.
6. After removing the `(pos + 1)`-th empty slot, the very next card in cyclic order naturally sits at 0-based rank `pos` (modulo the new remaining count `rem - 1`), so the next step directly computes `(pos + k + 1) % (rem - 1)`.

```cpp
// Intuition: Replace O(k) queue rotations with O(1) cyclic rank math, then use a Fenwick Tree with binary lifting to find and remove the (pos + 1)-th empty slot in O(log n) time.
// Approach: Build a 1-indexed BIT initialized with 1 for every empty slot. For k = 1..n, advance cyclic rank pos = (pos + k) % rem, locate the (pos + 1)-th empty slot via binary lifting, store k in ans[slot - 1], and decrement that slot by 1 in the BIT.
// Time Complexity: O(n log n) - Building the BIT takes O(n), and each of the n iterations runs one O(log n) binary-lifting query and one O(log n) point update.
// Space Complexity: O(n) - Uses the 1-indexed Fenwick Tree array of size n + 1 and the output vector of size n.

class Solution {
  public:
    vector<int> rotation(int n) {
        vector<int> bit(n + 1, 0); // 1-indexed Fenwick Tree tracking empty slots

        // Initialize all n slots as empty (value 1) in O(n)
        for (int i = 1; i <= n; i++) {
            bit[i] += 1; // include slot i itself
            int parent = i + (i & -i); // parent node in BIT
            if (parent <= n) {
                bit[parent] += bit[i]; // propagate count to parent
            }
        }

        // Helper: add delta at index idx in O(log n)
        auto update = [&](int idx, int delta) {
            while (idx <= n) {
                bit[idx] += delta; // update current BIT node
                idx += (idx & -idx); // move to next responsible node
            }
        };

        // Largest power of 2 <= n for binary lifting
        int maxBit = 1;
        while ((maxBit << 1) <= n) {
            maxBit <<= 1; // double until exceeding n
        }

        // Helper: find smallest 1-based index with prefix sum >= target in O(log n)
        auto findKth = [&](int target) {
            int idx = 0; // current position before target
            for (int step = maxBit; step > 0; step >>= 1) {
                int next = idx + step; // candidate jump index
                if (next <= n && bit[next] < target) {
                    target -= bit[next]; // skip empty slots in this block
                    idx = next; // commit jump
                }
            }
            return idx + 1; // first index reaching target
        };

        vector<int> ans(n, 0); // stores final card arrangement
        int pos = 0; // 0-based rank of current front empty slot

        for (int k = 1; k <= n; k++) {
            int rem = n - k + 1; // remaining empty slots
            pos = (pos + k) % rem; // cyclic rank after moving k cards back
            int slot = findKth(pos + 1); // 1-based index of (pos + 1)-th empty slot
            ans[slot - 1] = k; // place card k at this slot
            update(slot, -1); // mark slot as occupied
        }

        return ans; // return valid initial arrangement
    }
};

/*
*
* Dry Run
*
* Input: n = 4
* BIT init: bit[1..4] = [1, 2, 1, 4], maxBit = 4, ans = [0, 0, 0, 0], pos = 0
* k = 1: rem = 4, pos = (0 + 1) % 4 = 1, target = 2
*   findKth(2): step=4 (4<2 false), step=2 (2<2 false), step=1 (1<2 true -> target=1, idx=1) -> slot = 2
*   ans[1] = 1 -> ans = [0, 1, 0, 0]; update(2, -1) -> bit[1..4] = [1, 1, 1, 3]
* k = 2: rem = 3, pos = (1 + 2) % 3 = 0, target = 1
*   findKth(1): step=4 (3<1 false), step=2 (1<1 false), step=1 (1<1 false) -> slot = 1
*   ans[0] = 2 -> ans = [2, 1, 0, 0]; update(1, -1) -> bit[1..4] = [0, 0, 1, 2]
* k = 3: rem = 2, pos = (0 + 3) % 2 = 1, target = 2
*   findKth(2): step=4 (2<2 false), step=2 (0<2 true -> target=2, idx=2), step=1 (1<2 true -> target=1, idx=3) -> slot = 4
*   ans[3] = 3 -> ans = [2, 1, 0, 3]; update(4, -1) -> bit[1..4] = [0, 0, 1, 1]
* k = 4: rem = 1, pos = (1 + 4) % 1 = 0, target = 1
*   findKth(1): step=4 (1<1 false), step=2 (0<1 true -> target=1, idx=2), step=1 (1<1 false) -> slot = 3
*   ans[2] = 4 -> ans = [2, 1, 4, 3]; update(3, -1) -> bit[1..4] = [0, 0, 0, 0]
* Output: [2, 1, 4, 3]
*
*/
```

---

## ⚖️ Complexity Comparison

| Approach | Technique | Time Complexity | Auxiliary Space | Verdict for `n = 10^5` |
| :--- | :--- | :-: | :-: | :-: |
| **Approach 1** | All Permutations (`deque`) | `O(n! * n^2)` | `O(n)` | TLE (exponential/factorial) |
| **Approach 2** | Queue Slot Simulation | `O(n^2)` | `O(n)` | TLE |
| **Approach 3** | **Fenwick Tree + Binary Lifting** | **`O(n log n)`** | **`O(n)`** | **Accepted (Optimal)** |

---

## 🔑 Key Insights

1. **Invert the Problem Using Empty Slots:** Instead of trying to guess which card starts at each position, place indices into the deck simulation — the slot removed at step `k` uniquely determines where card `k` started.
2. **Cyclic Rank Needs No Extra Reset:** After removing the empty slot at 0-based rank `pos`, the immediately following empty slot inherits rank `pos` (modulo the decremented size `rem - 1`). Even if `pos` equals `rem - 1` (the last slot), computing `(pos + (k + 1)) % (rem - 1)` on the next iteration automatically wraps around identically to `(0 + k + 1) % (rem - 1)` because `(pos % m + x) % m == (pos + x) % m`.
3. **Binary Lifting Beats Binary Search + Query:** Using standard binary search with `prefixSum()` on a Fenwick Tree takes `O(log^2 n)` per card (`O(n log^2 n)` overall). Binary lifting steps down powers of two from `maxBit` directly across BIT nodes — because `idx` is always aligned to a multiple of `step << 1`, `bit[idx + step]` holds the exact sum of `(idx, idx + step]`, achieving a tight **`O(log n)`** per query!
4. **Linear-Time BIT Construction:** Propagating `bit[i]` directly into `bit[i + (i & -i)]` builds the entire Fenwick Tree in `O(n)` rather than `O(n log n)`.
5. **Uniqueness Guarantee:** Every step maps a distinct card `k` to a distinct remaining empty slot, which directly proves why **exactly one** valid initial arrangement exists for every `n ≥ 1`.

---

## 🚀 Further Exploration

- [Josephus Problem — GeeksforGeeks Practice](https://www.geeksforgeeks.org/problems/josephus-problem/1) — classic circular elimination recurrence and modular arithmetic.
- [Josephus Circle using List — GeeksforGeeks Practice](https://www.geeksforgeeks.org/problems/josephus-circle-using-list/1) — circular elimination simulation with variable `k`.
- [Interleave the First Half of the Queue with Second Half — GeeksforGeeks Practice](https://www.geeksforgeeks.org/problems/interleave-the-first-half-of-the-queue-with-second-half/1) — queue rearrangement patterns.
- **Alternative `O(n log n)` Data Structures:** Try implementing `findKth` using a **Segment Tree** (walking down left/right child sums) or GNU PBDS **`ordered_set`** (`find_by_order`), and compare runtime and memory overhead against the Fenwick Tree.

---

## 📚 References

- [Initial Arrangement of Cards — GeeksforGeeks Practice](https://www.geeksforgeeks.org/problems/card-rotation5834/1)
- [Initial Arrangement of Cards — GeeksforGeeks DSA Article](https://www.geeksforgeeks.org/dsa/card-rotation-1/)
- [Binary Indexed Tree / Fenwick Tree Meaning in DSA — GeeksforGeeks](https://www.geeksforgeeks.org/dsa/binary-indexed-tree-fenwick-tree-meaning-in-dsa/)
- [Searching in Binary Indexed Tree using Binary Lifting in O(log N) — GeeksforGeeks](https://www.geeksforgeeks.org/dsa/searching-in-binary-indexed-tree-using-binary-lifting-in-ologn/)
- [Comparison between Fenwick Tree vs Segment Tree — GeeksforGeeks](https://www.geeksforgeeks.org/dsa/fenwick-tree-vs-segment-tree/)

---

## 👨‍💻 Author

- [imnilesh18](https://github.com/imnilesh18)

---

## 🏷️ Tags

<p align="left">
  <img src="https://img.shields.io/badge/Permutation-informational?style=flat-square" alt="permutation" />
  <img src="https://img.shields.io/badge/Combinatorial-informational?style=flat-square" alt="Combinatorial" />
  <img src="https://img.shields.io/badge/Queue-informational?style=flat-square" alt="Queue" />
  <img src="https://img.shields.io/badge/Fenwick%20Tree-2F8D46?style=flat-square" alt="Fenwick Tree" />
  <img src="https://img.shields.io/badge/Binary%20Lifting-6F42C1?style=flat-square" alt="Binary Lifting" />
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square" alt="C++" />
  <img src="https://img.shields.io/badge/GeeksforGeeks-2F8D46?style=flat-square" alt="GeeksforGeeks" />
</p>