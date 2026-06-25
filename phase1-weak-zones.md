# Phase 1 — Group D: Weak Zones

> These are your self-identified weak areas: **Backtracking, Greedy, 1D DP, 2D DP, and Math/Bit Manipulation**.
> Spend 2x time here compared to other groups. Internalize the templates before touching problems.

---

## Pattern 13: Backtracking ⚠️

**Core Idea:** Explore all possibilities, prune early when a constraint is violated. The universal template is: **choose → recurse → unchoose (undo)**.

**The Master Template (memorize this cold):**
```java
void backtrack(/* state */, List<List<Integer>> result, List<Integer> current, /* choices */) {
    // Base case: valid complete solution
    if (/* goal reached */) {
        result.add(new ArrayList<>(current)); // COPY, not reference
        return;
    }

    for (int i = start; i < choices.length; i++) {
        // Pruning: skip invalid choices early
        if (/* should skip */) continue;

        // Choose
        current.add(choices[i]);

        // Recurse (move to next decision)
        backtrack(/* updated state */, result, current, /* next start */);

        // Unchoose (undo)
        current.remove(current.size() - 1);
    }
}
```

**Key Insight for Duplicates:** Sort first, then skip `nums[i] == nums[i-1]` when `i > start`.

### Problems

| # | Problem | Difficulty | Company | Link | Status |
|---|---------|-----------|---------|------|--------|
| 1 | Subsets | `[M]` | `[G]` `[Meta]` `[A]` | [LC 78](https://leetcode.com/problems/subsets/) | [ ] |
| 2 | Subsets II (with duplicates) | `[M]` | `[G]` | [LC 90](https://leetcode.com/problems/subsets-ii/) | [ ] |
| 3 | Permutations | `[M]` | `[G]` `[Meta]` `[A]` | [LC 46](https://leetcode.com/problems/permutations/) | [ ] |
| 4 | Permutations II (with duplicates) | `[M]` | `[G]` | [LC 47](https://leetcode.com/problems/permutations-ii/) | [ ] |
| 5 | Combination Sum | `[M]` | `[G]` `[Meta]` `[A]` | [LC 39](https://leetcode.com/problems/combination-sum/) | [ ] |
| 6 | Combination Sum II | `[M]` | `[G]` | [LC 40](https://leetcode.com/problems/combination-sum-ii/) | [ ] |
| 7 | Letter Combinations of a Phone Number | `[M]` | `[G]` `[Meta]` `[A]` | [LC 17](https://leetcode.com/problems/letter-combinations-of-a-phone-number/) | [ ] |
| 8 | Generate Parentheses | `[M]` | `[G]` `[Meta]` | [LC 22](https://leetcode.com/problems/generate-parentheses/) | [ ] |
| 9 | Word Search (grid) | `[M]` | `[G]` `[Meta]` `[A]` | [LC 79](https://leetcode.com/problems/word-search/) | [ ] |
| 10 | Palindrome Partitioning | `[M]` | `[G]` `[Meta]` | [LC 131](https://leetcode.com/problems/palindrome-partitioning/) | [ ] |
| 11 | N-Queens | `[H]` | `[G]` | [LC 51](https://leetcode.com/problems/n-queens/) | [ ] |
| 12 | Sudoku Solver | `[H]` | `[G]` | [LC 37](https://leetcode.com/problems/sudoku-solver/) | [ ] |
| 13 | Expression Add Operators | `[H]` | `[G]` | [LC 282](https://leetcode.com/problems/expression-add-operators/) | [ ] |

---

## Pattern 14: Greedy

**Core Idea:** Make the locally optimal choice at each step and prove it leads to a global optimum. The proof is often "exchange argument" — if you swap to any other choice, it's never better.

**When to use:** Interval scheduling, jump games, task ordering, string manipulation where a greedy swap clearly works.

### Problems

| # | Problem | Difficulty | Company | Link | Status |
|---|---------|-----------|---------|------|--------|
| 1 | Jump Game | `[M]` | `[G]` `[Meta]` `[A]` | [LC 55](https://leetcode.com/problems/jump-game/) | [ ] |
| 2 | Jump Game II | `[M]` | `[G]` `[Meta]` | [LC 45](https://leetcode.com/problems/jump-game-ii/) | [ ] |
| 3 | Gas Station | `[M]` | `[G]` `[A]` | [LC 134](https://leetcode.com/problems/gas-station/) | [ ] |
| 4 | Hand of Straights | `[M]` | `[G]` | [LC 846](https://leetcode.com/problems/hand-of-straights/) | [ ] |
| 5 | Partition Labels | `[M]` | `[G]` `[Meta]` | [LC 763](https://leetcode.com/problems/partition-labels/) | [ ] |
| 6 | Valid Parenthesis String | `[M]` | `[G]` | [LC 678](https://leetcode.com/problems/valid-parenthesis-string/) | [ ] |
| 7 | Merge Triplets to Form Target | `[M]` | `[G]` | [LC 1899](https://leetcode.com/problems/merge-triplets-to-form-target-triplet/) | [ ] |

---

## Pattern 15: Dynamic Programming — 1D ⚠️

**Core Idea:** Break problem into overlapping subproblems. Define state → write recurrence → add memoization or convert to bottom-up.

**Step-by-step process:**
1. Define `dp[i]` in English first (e.g., "minimum cost to reach step i")
2. Write the recurrence (how does `dp[i]` depend on smaller `dp[...]`?)
3. Set base cases
4. Fill bottom-up OR memoize top-down

**Java Template — 1D Bottom-Up:**
```java
int[] dp = new int[n + 1];
dp[0] = /* base case */;
dp[1] = /* base case */;
for (int i = 2; i <= n; i++) {
    dp[i] = /* recurrence using dp[i-1], dp[i-2], etc. */;
}
return dp[n];
```

**Java Template — 0/1 Knapsack:**
```java
// dp[i][w] = max value using first i items with capacity w
// Optimized to 1D:
int[] dp = new int[capacity + 1];
for (int[] item : items) {         // for each item
    for (int w = capacity; w >= item[0]; w--) {  // iterate backwards
        dp[w] = Math.max(dp[w], dp[w - item[0]] + item[1]);
    }
}
```

**Java Template — Unbounded Knapsack (Coin Change):**
```java
int[] dp = new int[amount + 1];
Arrays.fill(dp, Integer.MAX_VALUE);
dp[0] = 0;
for (int coin : coins) {
    for (int i = coin; i <= amount; i++) {  // iterate forwards (unbounded)
        if (dp[i - coin] != Integer.MAX_VALUE)
            dp[i] = Math.min(dp[i], dp[i - coin] + 1);
    }
}
```

### Problems

| # | Problem | Difficulty | Company | Link | Status |
|---|---------|-----------|---------|------|--------|
| 1 | Climbing Stairs | `[E]` | `[G]` `[A]` | [LC 70](https://leetcode.com/problems/climbing-stairs/) | [ ] |
| 2 | Min Cost Climbing Stairs | `[E]` | `[G]` | [LC 746](https://leetcode.com/problems/min-cost-climbing-stairs/) | [ ] |
| 3 | House Robber | `[M]` | `[G]` `[Meta]` `[A]` | [LC 198](https://leetcode.com/problems/house-robber/) | [ ] |
| 4 | House Robber II (circular) | `[M]` | `[G]` `[Meta]` | [LC 213](https://leetcode.com/problems/house-robber-ii/) | [ ] |
| 5 | Longest Increasing Subsequence | `[M]` | `[G]` `[Meta]` `[A]` | [LC 300](https://leetcode.com/problems/longest-increasing-subsequence/) | [ ] |
| 6 | Partition Equal Subset Sum | `[M]` | `[G]` `[Meta]` | [LC 416](https://leetcode.com/problems/partition-equal-subset-sum/) | [ ] |
| 7 | Coin Change | `[M]` | `[G]` `[Meta]` `[A]` | [LC 322](https://leetcode.com/problems/coin-change/) | [ ] |
| 8 | Coin Change II (count ways) | `[M]` | `[G]` | [LC 518](https://leetcode.com/problems/coin-change-ii/) | [ ] |
| 9 | Word Break | `[M]` | `[G]` `[Meta]` `[A]` | [LC 139](https://leetcode.com/problems/word-break/) | [ ] |
| 10 | Decode Ways | `[M]` | `[G]` `[Meta]` `[A]` | [LC 91](https://leetcode.com/problems/decode-ways/) | [ ] |
| 11 | Maximum Product Subarray | `[M]` | `[G]` `[Meta]` | [LC 152](https://leetcode.com/problems/maximum-product-subarray/) | [ ] |

---

## Pattern 16: Dynamic Programming — 2D / Sequences ⚠️

**Java Template — LCS (2D):**
```java
int[][] dp = new int[m + 1][n + 1];
for (int i = 1; i <= m; i++) {
    for (int j = 1; j <= n; j++) {
        if (s1.charAt(i - 1) == s2.charAt(j - 1)) dp[i][j] = dp[i-1][j-1] + 1;
        else dp[i][j] = Math.max(dp[i-1][j], dp[i][j-1]);
    }
}
return dp[m][n];
```

**Java Template — Stock State Machine (Hold/NotHold):**
```java
int hold = -prices[0], notHold = 0;
for (int i = 1; i < prices.length; i++) {
    int prevHold = hold, prevNotHold = notHold;
    hold = Math.max(prevHold, prevNotHold - prices[i]);
    notHold = Math.max(prevNotHold, prevHold + prices[i]);
}
return notHold;
```

### Problems

| # | Problem | Difficulty | Company | Link | Status |
|---|---------|-----------|---------|------|--------|
| 1 | Unique Paths | `[M]` | `[G]` `[Meta]` `[A]` | [LC 62](https://leetcode.com/problems/unique-paths/) | [ ] |
| 2 | Unique Paths II (obstacles) | `[M]` | `[G]` | [LC 63](https://leetcode.com/problems/unique-paths-ii/) | [ ] |
| 3 | Longest Common Subsequence | `[M]` | `[G]` `[Meta]` `[A]` | [LC 1143](https://leetcode.com/problems/longest-common-subsequence/) | [ ] |
| 4 | Edit Distance | `[H]` | `[G]` `[Meta]` | [LC 72](https://leetcode.com/problems/edit-distance/) | [ ] |
| 5 | Longest Palindromic Substring | `[M]` | `[G]` `[Meta]` `[A]` | [LC 5](https://leetcode.com/problems/longest-palindromic-substring/) | [ ] |
| 6 | Longest Palindromic Subsequence | `[M]` | `[G]` | [LC 516](https://leetcode.com/problems/longest-palindromic-subsequence/) | [ ] |
| 7 | Regular Expression Matching | `[H]` | `[G]` | [LC 10](https://leetcode.com/problems/regular-expression-matching/) | [ ] |
| 8 | Wildcard Matching | `[H]` | `[G]` `[A]` | [LC 44](https://leetcode.com/problems/wildcard-matching/) | [ ] |
| 9 | Distinct Subsequences | `[H]` | `[G]` | [LC 115](https://leetcode.com/problems/distinct-subsequences/) | [ ] |
| 10 | Burst Balloons (Interval DP) | `[H]` | `[G]` | [LC 312](https://leetcode.com/problems/burst-balloons/) | [ ] |
| 11 | Buy and Sell Stock I | `[E]` | `[G]` `[Meta]` `[A]` | [LC 121](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) | [ ] |
| 12 | Buy and Sell Stock II (unlimited) | `[M]` | `[G]` `[Meta]` | [LC 122](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/) | [ ] |
| 13 | Buy and Sell Stock III (at most 2 tx) | `[H]` | `[G]` | [LC 123](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/) | [ ] |
| 14 | Buy and Sell Stock IV (at most k tx) | `[H]` | `[G]` | [LC 188](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iv/) | [ ] |
| 15 | Buy and Sell Stock with Cooldown | `[M]` | `[G]` | [LC 309](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/) | [ ] |

---

## Pattern 17: Math & Bit Manipulation ⚠️

**Core Ideas:**
- **GCD/LCM:** `gcd(a, b) = gcd(b, a % b)`; `lcm(a, b) = a / gcd(a, b) * b`
- **Sieve of Eratosthenes:** find all primes up to N in O(N log log N)
- **Fast exponentiation:** `pow(x, n)` in O(log n) via halving
- **XOR tricks:** `a ^ a = 0`, `a ^ 0 = a`, `a ^ b ^ a = b` — use for "find the single element"
- **Bit manipulation:** `n & (n-1)` clears lowest set bit; `n & (-n)` isolates lowest set bit

**Java Template — GCD:**
```java
int gcd(int a, int b) { return b == 0 ? a : gcd(b, a % b); }
```

**Java Template — Fast Power:**
```java
double myPow(double x, long n) {
    if (n < 0) { x = 1 / x; n = -n; }
    double result = 1;
    while (n > 0) {
        if ((n & 1) == 1) result *= x;
        x *= x;
        n >>= 1;
    }
    return result;
}
```

**Java Template — Sieve of Eratosthenes:**
```java
boolean[] isComposite = new boolean[n + 1];
for (int i = 2; i * i <= n; i++) {
    if (!isComposite[i]) {
        for (int j = i * i; j <= n; j += i) isComposite[j] = true;
    }
}
// primes are all i where !isComposite[i]
```

**Java Template — Count Set Bits:**
```java
int count = 0;
while (n != 0) { n &= (n - 1); count++; } // Brian Kernighan's algorithm
```

### Problems

| # | Problem | Difficulty | Company | Link | Status |
|---|---------|-----------|---------|------|--------|
| 1 | Reverse Integer | `[M]` | `[G]` `[Meta]` | [LC 7](https://leetcode.com/problems/reverse-integer/) | [ ] |
| 2 | Palindrome Number | `[E]` | `[G]` | [LC 9](https://leetcode.com/problems/palindrome-number/) | [ ] |
| 3 | Count Primes | `[M]` | `[G]` `[Meta]` | [LC 204](https://leetcode.com/problems/count-primes/) | [ ] |
| 4 | Pow(x, n) | `[M]` | `[G]` `[Meta]` `[A]` | [LC 50](https://leetcode.com/problems/powx-n/) | [ ] |
| 5 | Sqrt(x) | `[E]` | `[G]` | [LC 69](https://leetcode.com/problems/sqrtx/) | [ ] |
| 6 | Happy Number | `[E]` | `[G]` | [LC 202](https://leetcode.com/problems/happy-number/) | [ ] |
| 7 | Factorial Trailing Zeroes | `[M]` | `[G]` | [LC 172](https://leetcode.com/problems/factorial-trailing-zeroes/) | [ ] |
| 8 | Missing Number | `[E]` | `[G]` `[Meta]` `[A]` | [LC 268](https://leetcode.com/problems/missing-number/) | [ ] |
| 9 | Single Number | `[E]` | `[G]` `[Meta]` `[A]` | [LC 136](https://leetcode.com/problems/single-number/) | [ ] |
| 10 | Single Number II (appears 3x) | `[M]` | `[G]` | [LC 137](https://leetcode.com/problems/single-number-ii/) | [ ] |
| 11 | Number of 1 Bits | `[E]` | `[G]` `[Meta]` | [LC 191](https://leetcode.com/problems/number-of-1-bits/) | [ ] |
| 12 | Counting Bits | `[E]` | `[G]` `[Meta]` | [LC 338](https://leetcode.com/problems/counting-bits/) | [ ] |
| 13 | Reverse Bits | `[E]` | `[G]` | [LC 190](https://leetcode.com/problems/reverse-bits/) | [ ] |
| 14 | Sum of Two Integers (no + operator) | `[M]` | `[G]` `[Meta]` | [LC 371](https://leetcode.com/problems/sum-of-two-integers/) | [ ] |
| 15 | Excel Sheet Column Number | `[E]` | `[G]` | [LC 171](https://leetcode.com/problems/excel-sheet-column-number/) | [ ] |

---

## Pattern 18: Advanced — Segment Tree / BIT (Google+ Tier)

> Only needed for top-of-bar Google / competitive roles. Skip if not targeting Google specifically.

**Java Template — Binary Indexed Tree (BIT / Fenwick Tree):**
```java
int[] bit = new int[n + 1];

void update(int i, int delta) {
    for (i++; i < bit.length; i += i & (-i)) bit[i] += delta;
}

int query(int i) { // prefix sum [0..i]
    int sum = 0;
    for (i++; i > 0; i -= i & (-i)) sum += bit[i];
    return sum;
}
```

### Problems

| # | Problem | Difficulty | Company | Link | Status |
|---|---------|-----------|---------|------|--------|
| 1 | Range Sum Query - Mutable | `[M]` | `[G]` | [LC 307](https://leetcode.com/problems/range-sum-query-mutable/) | [ ] |
| 2 | Count of Smaller Numbers After Self | `[H]` | `[G]` | [LC 315](https://leetcode.com/problems/count-of-smaller-numbers-after-self/) | [ ] |
| 3 | Maximum Sum of 3 Non-Overlapping Subarrays | `[H]` | `[G]` | [LC 689](https://leetcode.com/problems/maximum-sum-of-3-non-overlapping-subarrays/) | [ ] |
| 4 | Strange Printer (Interval DP) | `[H]` | `[G]` | [LC 664](https://leetcode.com/problems/strange-printer/) | [ ] |
