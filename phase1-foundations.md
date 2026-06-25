# Phase 1 — Group A: Foundations

> Even if you know these — the goal here is **speed**. Mediums must fall in < 15 min.

---

## Pattern 1: Arrays & Hashing

**Core Idea:** Use `HashMap` / `HashSet` for O(1) lookup, frequency counting, anagram detection, prefix sums.

**Java Template — Frequency Map:**
```java
Map<Character, Integer> freq = new HashMap<>();
for (char c : s.toCharArray()) freq.merge(c, 1, Integer::sum);
```

**Java Template — Prefix Sum + Hash:**
```java
Map<Integer, Integer> prefixCount = new HashMap<>();
prefixCount.put(0, 1);
int sum = 0;
for (int num : nums) {
    sum += num;
    count += prefixCount.getOrDefault(sum - k, 0);
    prefixCount.merge(sum, 1, Integer::sum);
}
```

### Problems

| # | Problem | Difficulty | Company | Link | Status |
|---|---------|-----------|---------|------|--------|
| 1 | Two Sum | `[E]` | `[G]` `[Meta]` `[A]` | [LC 1](https://leetcode.com/problems/two-sum/) | [ ] |
| 2 | Group Anagrams | `[M]` | `[G]` `[Meta]` `[A]` | [LC 49](https://leetcode.com/problems/group-anagrams/) | [ ] |
| 3 | Top K Frequent Elements | `[M]` | `[G]` `[Meta]` | [LC 347](https://leetcode.com/problems/top-k-frequent-elements/) | [ ] |
| 4 | Product of Array Except Self | `[M]` | `[G]` `[Meta]` `[A]` | [LC 238](https://leetcode.com/problems/product-of-array-except-self/) | [ ] |
| 5 | Longest Consecutive Sequence | `[M]` | `[G]` `[Meta]` | [LC 128](https://leetcode.com/problems/longest-consecutive-sequence/) | [ ] |
| 6 | Subarray Sum Equals K | `[M]` | `[G]` `[A]` | [LC 560](https://leetcode.com/problems/subarray-sum-equals-k/) | [ ] |

---

## Pattern 2: Two Pointers

**Core Idea:** Reduce O(n²) brute force to O(n) on sorted or structured data. One pointer from each end, or slow/fast pointers.

**Java Template — Two-End Pointers:**
```java
int left = 0, right = nums.length - 1;
while (left < right) {
    int sum = nums[left] + nums[right];
    if (sum == target) { /* found */ }
    else if (sum < target) left++;
    else right--;
}
```

**Java Template — Slow/Fast Pointer (Cycle Detection):**
```java
int slow = nums[0], fast = nums[nums[0]];
while (slow != fast) {
    slow = nums[slow];
    fast = nums[nums[fast]];
}
```

### Problems

| # | Problem | Difficulty | Company | Link | Status |
|---|---------|-----------|---------|------|--------|
| 1 | Valid Palindrome | `[E]` | `[Meta]` | [LC 125](https://leetcode.com/problems/valid-palindrome/) | [ ] |
| 2 | 3Sum | `[M]` | `[G]` `[Meta]` `[A]` | [LC 15](https://leetcode.com/problems/3sum/) | [ ] |
| 3 | Container With Most Water | `[M]` | `[G]` `[Meta]` | [LC 11](https://leetcode.com/problems/container-with-most-water/) | [ ] |
| 4 | Trapping Rain Water | `[H]` | `[G]` `[Meta]` `[A]` | [LC 42](https://leetcode.com/problems/trapping-rain-water/) | [ ] |
| 5 | 4Sum | `[M]` | `[G]` | [LC 18](https://leetcode.com/problems/4sum/) | [ ] |
| 6 | Find Duplicate Number | `[M]` | `[G]` `[Meta]` | [LC 287](https://leetcode.com/problems/find-the-duplicate-number/) | [ ] |

---

## Pattern 3: Sliding Window

**Core Idea:** Maintain a window over an array/string. Expand right pointer, shrink left when constraint is violated.

**Java Template — Variable Window:**
```java
Map<Character, Integer> window = new HashMap<>();
int left = 0, result = 0;
for (int right = 0; right < s.length(); right++) {
    window.merge(s.charAt(right), 1, Integer::sum);
    while (/* constraint violated */) {
        char lc = s.charAt(left++);
        window.merge(lc, -1, Integer::sum);
        if (window.get(lc) == 0) window.remove(lc);
    }
    result = Math.max(result, right - left + 1);
}
```

**Java Template — Fixed Window:**
```java
for (int i = 0; i < k; i++) window.merge(s.charAt(i), 1, Integer::sum);
for (int i = k; i < s.length(); i++) {
    // add s[i], remove s[i-k]
}
```

### Problems

| # | Problem | Difficulty | Company | Link | Status |
|---|---------|-----------|---------|------|--------|
| 1 | Longest Substring Without Repeating Characters | `[M]` | `[G]` `[Meta]` `[A]` | [LC 3](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | [ ] |
| 2 | Minimum Window Substring | `[H]` | `[G]` `[Meta]` | [LC 76](https://leetcode.com/problems/minimum-window-substring/) | [ ] |
| 3 | Sliding Window Maximum | `[H]` | `[G]` `[A]` | [LC 239](https://leetcode.com/problems/sliding-window-maximum/) | [ ] |
| 4 | Permutation in String | `[M]` | `[G]` `[Meta]` | [LC 567](https://leetcode.com/problems/permutation-in-string/) | [ ] |
| 5 | Longest Repeating Character Replacement | `[M]` | `[G]` | [LC 424](https://leetcode.com/problems/longest-repeating-character-replacement/) | [ ] |
| 6 | Best Time to Buy and Sell Stock | `[E]` | `[G]` `[Meta]` `[A]` | [LC 121](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) | [ ] |

---

## Pattern 4: Stack & Monotonic Stack

**Core Idea:** Use LIFO for "next greater/smaller" problems. Monotonic stack maintains elements in sorted order as you push.

**Java Template — Monotonic Decreasing Stack (Next Greater Element):**
```java
Deque<Integer> stack = new ArrayDeque<>(); // stores indices
int[] result = new int[nums.length];
Arrays.fill(result, -1);
for (int i = 0; i < nums.length; i++) {
    while (!stack.isEmpty() && nums[i] > nums[stack.peek()]) {
        result[stack.pop()] = nums[i];
    }
    stack.push(i);
}
```

### Problems

| # | Problem | Difficulty | Company | Link | Status |
|---|---------|-----------|---------|------|--------|
| 1 | Valid Parentheses | `[E]` | `[G]` `[Meta]` `[A]` | [LC 20](https://leetcode.com/problems/valid-parentheses/) | [ ] |
| 2 | Min Stack | `[M]` | `[G]` `[Meta]` `[A]` | [LC 155](https://leetcode.com/problems/min-stack/) | [ ] |
| 3 | Daily Temperatures | `[M]` | `[G]` `[Meta]` | [LC 739](https://leetcode.com/problems/daily-temperatures/) | [ ] |
| 4 | Largest Rectangle in Histogram | `[H]` | `[G]` `[Meta]` | [LC 84](https://leetcode.com/problems/largest-rectangle-in-histogram/) | [ ] |
| 5 | Car Fleet | `[M]` | `[G]` | [LC 853](https://leetcode.com/problems/car-fleet/) | [ ] |
| 6 | Decode String | `[M]` | `[G]` `[A]` | [LC 394](https://leetcode.com/problems/decode-string/) | [ ] |
| 7 | Asteroid Collision | `[M]` | `[G]` | [LC 735](https://leetcode.com/problems/asteroid-collision/) | [ ] |

---

## Pattern 5: Binary Search

**Core Idea:** Not just "search in sorted array." Senior-level usage is **search on answer** — binary search over the result space.

**Java Template — Classic:**
```java
int left = 0, right = nums.length - 1;
while (left <= right) {
    int mid = left + (right - left) / 2; // avoid overflow
    if (nums[mid] == target) return mid;
    else if (nums[mid] < target) left = mid + 1;
    else right = mid - 1;
}
```

**Java Template — Search on Answer:**
```java
int left = minPossibleAnswer, right = maxPossibleAnswer;
while (left < right) {
    int mid = left + (right - left) / 2;
    if (feasible(mid)) right = mid;   // or left = mid + 1 depending on direction
    else left = mid + 1;
}
return left;
```

### Problems

| # | Problem | Difficulty | Company | Link | Status |
|---|---------|-----------|---------|------|--------|
| 1 | Binary Search | `[E]` | `[G]` `[A]` | [LC 704](https://leetcode.com/problems/binary-search/) | [ ] |
| 2 | Search in Rotated Sorted Array | `[M]` | `[G]` `[Meta]` `[A]` | [LC 33](https://leetcode.com/problems/search-in-rotated-sorted-array/) | [ ] |
| 3 | Find Minimum in Rotated Sorted Array | `[M]` | `[G]` `[Meta]` | [LC 153](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) | [ ] |
| 4 | Koko Eating Bananas | `[M]` | `[G]` | [LC 875](https://leetcode.com/problems/koko-eating-bananas/) | [ ] |
| 5 | Median of Two Sorted Arrays | `[H]` | `[G]` `[Meta]` | [LC 4](https://leetcode.com/problems/median-of-two-sorted-arrays/) | [ ] |
| 6 | Find Peak Element | `[M]` | `[G]` | [LC 162](https://leetcode.com/problems/find-peak-element/) | [ ] |
| 7 | Split Array Largest Sum | `[H]` | `[G]` `[A]` | [LC 410](https://leetcode.com/problems/split-array-largest-sum/) | [ ] |
| 8 | Time Based Key-Value Store | `[M]` | `[G]` | [LC 981](https://leetcode.com/problems/time-based-key-value-store/) | [ ] |
