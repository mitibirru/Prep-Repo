# Phase 2 — Company-Specific Hard Problems

> Start Phase 2 only after all Phase 1 patterns are marked `[x]`.
> These are problems documented on Leetcode Discuss, Glassdoor, and Blind from actual interview reports.

---

## Google

Google's coding rounds emphasize:
- Multiple solutions (brute force → optimized)
- Clean complexity analysis (time AND space)
- Edge case handling verbalized, not just coded
- Graphs, DP, and Binary Search dominate

| # | Problem | Difficulty | Pattern | Link | Status |
|---|---------|-----------|---------|------|--------|
| 1 | Word Ladder | `[H]` | Graph BFS | [LC 127](https://leetcode.com/problems/word-ladder/) | [ ] |
| 2 | Word Ladder II | `[H]` | Graph BFS + backtrack | [LC 126](https://leetcode.com/problems/word-ladder-ii/) | [ ] |
| 3 | Smallest Range Covering Elements from K Lists | `[H]` | Heap + sliding window | [LC 632](https://leetcode.com/problems/smallest-range-covering-elements-from-k-lists/) | [ ] |
| 4 | Maximum Frequency Stack | `[H]` | Design + HashMap | [LC 895](https://leetcode.com/problems/maximum-frequency-stack/) | [ ] |
| 5 | Trapping Rain Water II (3D) | `[H]` | BFS + Heap | [LC 407](https://leetcode.com/problems/trapping-rain-water-ii/) | [ ] |
| 6 | Stickers to Spell Word | `[H]` | DP + bitmask | [LC 691](https://leetcode.com/problems/stickers-to-spell-word/) | [ ] |
| 7 | Minimum Number of Refueling Stops | `[H]` | DP / Greedy + Heap | [LC 871](https://leetcode.com/problems/minimum-number-of-refueling-stops/) | [ ] |
| 8 | Longest Increasing Path in Matrix | `[H]` | DFS + memoization | [LC 329](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/) | [ ] |
| 9 | Find K-th Smallest Pair Distance | `[H]` | Binary search on answer | [LC 719](https://leetcode.com/problems/find-k-th-smallest-pair-distance/) | [ ] |
| 10 | Split Array Largest Sum | `[H]` | Binary search on answer | [LC 410](https://leetcode.com/problems/split-array-largest-sum/) | [ ] |

**Google-specific tips:**
- Interviewers often ask "can you do better?" — always think about whether there's an O(log n) or O(n) improvement.
- Explain your approach before coding. Google values communication as much as correctness.
- Practice writing clean Java with good variable names — avoid `i`, `j`, `k` everywhere.

---

## Meta / Facebook

Meta rounds are speed-focused. Two 45-minute coding rounds, back-to-back. They repeat patterns a lot.

| # | Problem | Difficulty | Pattern | Link | Status |
|---|---------|-----------|---------|------|--------|
| 1 | Binary Tree Vertical Order Traversal | `[M]` | Tree + BFS + HashMap | [LC 314](https://leetcode.com/problems/binary-tree-vertical-order-traversal/) · [GFG](https://www.geeksforgeeks.org/print-binary-tree-vertical-order/) | [ ] |
| 2 | Dot Product of Two Sparse Vectors | `[M]` | HashMap / two pointer | [LC 1570](https://leetcode.com/problems/dot-product-of-two-sparse-vectors/) | [ ] |
| 3 | Buildings With an Ocean View | `[M]` | Stack / greedy | [LC 1762](https://leetcode.com/problems/buildings-with-an-ocean-view/) | [ ] |
| 4 | Random Pick with Weight | `[M]` | Binary search + prefix sum | [LC 528](https://leetcode.com/problems/random-pick-with-weight/) | [ ] |
| 5 | Moving Average from Data Stream | `[E]` | Queue / sliding window | [LC 346](https://leetcode.com/problems/moving-average-from-data-stream/) | [ ] |
| 6 | Shortest Path in Binary Matrix | `[M]` | BFS | [LC 1091](https://leetcode.com/problems/shortest-path-in-binary-matrix/) | [ ] |
| 7 | Add Strings | `[E]` | String simulation | [LC 415](https://leetcode.com/problems/add-strings/) | [ ] |
| 8 | Minimum Remove to Make Valid Parentheses | `[M]` | Stack + string | [LC 1249](https://leetcode.com/problems/minimum-remove-to-make-valid-parentheses/) | [ ] |
| 9 | Diagonal Traverse | `[M]` | Matrix simulation | [LC 498](https://leetcode.com/problems/diagonal-traverse/) | [ ] |

**Meta-specific tips:**
- Practice timed under 20 min for mediums — Meta expects speed.
- Commonly asked: trees, graphs, arrays. Rarely: segment trees, advanced number theory.
- Behavioral is "Why Meta?" and "Tell me about a conflict" — STAR format.

---

## Amazon

Amazon has 5–6 rounds: 1 online assessment, then virtual loops. Leadership Principles are in every round alongside DSA.

| # | Problem | Difficulty | Pattern | Link | Status |
|---|---------|-----------|---------|------|--------|
| 1 | LRU Cache | `[M]` | HashMap + DLL | [LC 146](https://leetcode.com/problems/lru-cache/) | [ ] |
| 2 | Reorder Data in Log Files | `[M]` | Custom sort | [LC 937](https://leetcode.com/problems/reorder-data-in-log-files/) | [ ] |
| 3 | Top K Frequent Words | `[M]` | Heap + HashMap | [LC 692](https://leetcode.com/problems/top-k-frequent-words/) | [ ] |
| 4 | Critical Connections in a Network | `[H]` | Tarjan's / bridge finding | [LC 1192](https://leetcode.com/problems/critical-connections-in-a-network/) | [ ] |
| 5 | Two Sum III - Data Structure Design | `[E]` | HashMap | [LC 170](https://leetcode.com/problems/two-sum-iii-data-structure-design/) | [ ] |
| 6 | Number of Islands II | `[H]` | Union-Find dynamic | [LC 305](https://leetcode.com/problems/number-of-islands-ii/) | [ ] |
| 7 | Maximum Units on a Truck | `[E]` | Greedy + sort | [LC 1710](https://leetcode.com/problems/maximum-units-on-a-truck/) | [ ] |
| 8 | Minimum Difficulty of a Job Schedule | `[H]` | DP 2D | [LC 1335](https://leetcode.com/problems/minimum-difficulty-of-a-job-schedule/) | [ ] |

**Amazon-specific tips:**
- Every behavioral answer must map to a Leadership Principle (Customer Obsession, Ownership, Invent and Simplify, etc.).
- OA (Online Assessment) includes "Work Style Assessment" — don't overthink it, be consistent.
- Systems Design at senior level: design S3, DynamoDB, recommendation system.

---

## OpenAI / Anthropic

These companies care about:
- Strong CS fundamentals (no tricks, just solid understanding)
- Clean, readable code (they'll read your code carefully)
- System design at the level of distributed ML infra
- Possibly ML-adjacent coding: implement a simple neural net layer, tokenizer, etc.

| # | Problem | Difficulty | Pattern | Link | Status |
|---|---------|-----------|---------|------|--------|
| 1 | LFU Cache | `[H]` | Design + HashMap + DLL | [LC 460](https://leetcode.com/problems/lfu-cache/) | [ ] |
| 2 | Design In-Memory File System | `[H]` | Trie + HashMap | [LC 588](https://leetcode.com/problems/design-in-memory-file-system/) | [ ] |
| 3 | Serialize and Deserialize Binary Tree | `[H]` | BFS + string parsing | [LC 297](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/) | [ ] |
| 4 | Find Median from Data Stream | `[H]` | Two heaps | [LC 295](https://leetcode.com/problems/find-median-from-data-stream/) | [ ] |
| 5 | Range Module | `[H]` | Interval tree / sorted map | [LC 715](https://leetcode.com/problems/range-module/) | [ ] |

**OpenAI/Anthropic-specific tips:**
- Expect a take-home or multi-hour coding project alongside LC-style rounds.
- Be prepared to discuss algorithmic complexity in terms of real-world system constraints.
- At Anthropic especially: clean code matters more than speed. No clever one-liners — readable, maintainable code wins.

---

## Salesforce

Moderate bar relative to FAANG. More OOP-heavy, some system design, and mild DP.

| # | Problem | Difficulty | Pattern | Link | Status |
|---|---------|-----------|---------|------|--------|
| 1 | Design HashMap | `[E]` | OOP + hashing | [LC 706](https://leetcode.com/problems/design-hashmap/) | [ ] |
| 2 | Design Linked List | `[M]` | OOP | [LC 707](https://leetcode.com/problems/design-linked-list/) | [ ] |
| 3 | Spiral Matrix | `[M]` | Matrix simulation | [LC 54](https://leetcode.com/problems/spiral-matrix/) | [ ] |
| 4 | Set Matrix Zeroes | `[M]` | Matrix in-place | [LC 73](https://leetcode.com/problems/set-matrix-zeroes/) | [ ] |
| 5 | Evaluate Reverse Polish Notation | `[M]` | Stack | [LC 150](https://leetcode.com/problems/evaluate-reverse-polish-notation/) | [ ] |

---

## Resources

| Resource | Use for |
|---|---|
| [Leetcode Discuss](https://leetcode.com/discuss/interview-experience) | Company-tagged recent interview reports |
| [Glassdoor — Engineering Interviews](https://www.glassdoor.com/Interview/index.htm) | Interview question reports per company |
| [Blind (teamblind.com)](https://www.teamblind.com) | Real prep discussions, company insights |
| [Neetcode.io](https://neetcode.io) | Curated pattern-based video explanations |
| [GFG Practice](https://practice.geeksforgeeks.org) | Problems not behind LC premium |
| [Pramp](https://www.pramp.com) | Free peer mock interviews |
| [Interviewing.io](https://interviewing.io) | Anonymous mock interviews with FAANG engineers |
