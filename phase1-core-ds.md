# Phase 1 — Group B: Core Data Structures

---

## Pattern 6: Linked Lists

**Core Idea:** Most LL problems use runner technique (fast/slow pointers) or dummy head node to simplify edge cases.

**Java Template — Dummy Head:**
```java
ListNode dummy = new ListNode(0);
dummy.next = head;
ListNode prev = dummy, curr = head;
// ... manipulate
return dummy.next;
```

**Java Template — Fast/Slow Pointers (Middle of List):**
```java
ListNode slow = head, fast = head;
while (fast != null && fast.next != null) {
    slow = slow.next;
    fast = fast.next.next;
}
// slow is now at middle
```

### Problems

| # | Problem | Difficulty | Company | Link | Status |
|---|---------|-----------|---------|------|--------|
| 1 | Reverse Linked List | `[E]` | `[G]` `[Meta]` `[A]` | [LC 206](https://leetcode.com/problems/reverse-linked-list/) | [ ] |
| 2 | Merge Two Sorted Lists | `[E]` | `[G]` `[Meta]` `[A]` | [LC 21](https://leetcode.com/problems/merge-two-sorted-lists/) | [ ] |
| 3 | Linked List Cycle | `[E]` | `[G]` `[Meta]` `[A]` | [LC 141](https://leetcode.com/problems/linked-list-cycle/) | [ ] |
| 4 | Reorder List | `[M]` | `[G]` `[Meta]` | [LC 143](https://leetcode.com/problems/reorder-list/) | [ ] |
| 5 | Remove Nth Node From End | `[M]` | `[G]` `[Meta]` | [LC 19](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) | [ ] |
| 6 | Copy List With Random Pointer | `[M]` | `[G]` `[Meta]` `[A]` | [LC 138](https://leetcode.com/problems/copy-list-with-random-pointer/) | [ ] |
| 7 | Merge K Sorted Lists | `[H]` | `[G]` `[Meta]` `[A]` | [LC 23](https://leetcode.com/problems/merge-k-sorted-lists/) | [ ] |
| 8 | LRU Cache | `[M]` | `[G]` `[Meta]` `[A]` | [LC 146](https://leetcode.com/problems/lru-cache/) | [ ] |
| 9 | Reverse Nodes in K-Group | `[H]` | `[G]` `[Meta]` | [LC 25](https://leetcode.com/problems/reverse-nodes-in-k-group/) | [ ] |

---

## Pattern 7: Trees — BFS / DFS / BST

**Core Idea:** Recursive DFS owns 80% of tree problems. BFS (level-order via queue) for anything layer-by-layer. For BST, in-order traversal = sorted order.

**Java Template — DFS Recursive:**
```java
int dfs(TreeNode node) {
    if (node == null) return 0; // base case
    int left = dfs(node.left);
    int right = dfs(node.right);
    // process current node
    return /* combined result */;
}
```

**Java Template — BFS Level Order:**
```java
Queue<TreeNode> queue = new LinkedList<>();
queue.offer(root);
while (!queue.isEmpty()) {
    int size = queue.size(); // process one level
    for (int i = 0; i < size; i++) {
        TreeNode node = queue.poll();
        if (node.left != null) queue.offer(node.left);
        if (node.right != null) queue.offer(node.right);
    }
}
```

**Java Template — Iterative Inorder (BST):**
```java
Deque<TreeNode> stack = new ArrayDeque<>();
TreeNode curr = root;
while (curr != null || !stack.isEmpty()) {
    while (curr != null) { stack.push(curr); curr = curr.left; }
    curr = stack.pop();
    // process curr
    curr = curr.right;
}
```

### Problems

| # | Problem | Difficulty | Company | Link | Status |
|---|---------|-----------|---------|------|--------|
| 1 | Invert Binary Tree | `[E]` | `[G]` `[Meta]` | [LC 226](https://leetcode.com/problems/invert-binary-tree/) | [ ] |
| 2 | Maximum Depth of Binary Tree | `[E]` | `[G]` `[Meta]` `[A]` | [LC 104](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | [ ] |
| 3 | Diameter of Binary Tree | `[E]` | `[G]` `[Meta]` | [LC 543](https://leetcode.com/problems/diameter-of-binary-tree/) | [ ] |
| 4 | Balanced Binary Tree | `[E]` | `[G]` `[A]` | [LC 110](https://leetcode.com/problems/balanced-binary-tree/) | [ ] |
| 5 | Same Tree | `[E]` | `[G]` `[Meta]` | [LC 100](https://leetcode.com/problems/same-tree/) | [ ] |
| 6 | Subtree of Another Tree | `[E]` | `[A]` | [LC 572](https://leetcode.com/problems/subtree-of-another-tree/) | [ ] |
| 7 | Binary Tree Level Order Traversal | `[M]` | `[G]` `[Meta]` `[A]` | [LC 102](https://leetcode.com/problems/binary-tree-level-order-traversal/) | [ ] |
| 8 | Binary Tree Right Side View | `[M]` | `[G]` `[Meta]` | [LC 199](https://leetcode.com/problems/binary-tree-right-side-view/) | [ ] |
| 9 | Count Good Nodes in Binary Tree | `[M]` | `[G]` | [LC 1448](https://leetcode.com/problems/count-good-nodes-in-binary-tree/) | [ ] |
| 10 | Validate Binary Search Tree | `[M]` | `[G]` `[Meta]` `[A]` | [LC 98](https://leetcode.com/problems/validate-binary-search-tree/) | [ ] |
| 11 | Kth Smallest Element in BST | `[M]` | `[G]` `[Meta]` | [LC 230](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) | [ ] |
| 12 | Lowest Common Ancestor of BST | `[M]` | `[G]` `[Meta]` `[A]` | [LC 235](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/) | [ ] |
| 13 | Binary Tree Maximum Path Sum | `[H]` | `[G]` `[Meta]` | [LC 124](https://leetcode.com/problems/binary-tree-maximum-path-sum/) | [ ] |
| 14 | Serialize and Deserialize Binary Tree | `[H]` | `[G]` `[Meta]` | [LC 297](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/) | [ ] |

---

## Pattern 8: Heap / Priority Queue

**Core Idea:** `PriorityQueue` in Java is a min-heap by default. For max-heap: `new PriorityQueue<>(Collections.reverseOrder())`. Use for K-th largest/smallest, streaming data, merging sorted sequences.

**Java Template — Min-Heap (K Largest Elements):**
```java
PriorityQueue<Integer> minHeap = new PriorityQueue<>();
for (int num : nums) {
    minHeap.offer(num);
    if (minHeap.size() > k) minHeap.poll(); // eject smallest
}
// minHeap now contains k largest elements
```

**Java Template — Max-Heap:**
```java
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());
```

**Java Template — Custom Comparator:**
```java
PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[0] - b[0]); // sort by first element
```

### Problems

| # | Problem | Difficulty | Company | Link | Status |
|---|---------|-----------|---------|------|--------|
| 1 | Kth Largest Element in Array | `[M]` | `[G]` `[Meta]` `[A]` | [LC 215](https://leetcode.com/problems/kth-largest-element-in-an-array/) | [ ] |
| 2 | K Closest Points to Origin | `[M]` | `[G]` `[Meta]` `[A]` | [LC 973](https://leetcode.com/problems/k-closest-points-to-origin/) | [ ] |
| 3 | Last Stone Weight | `[E]` | `[A]` | [LC 1046](https://leetcode.com/problems/last-stone-weight/) | [ ] |
| 4 | Task Scheduler | `[M]` | `[G]` `[Meta]` | [LC 621](https://leetcode.com/problems/task-scheduler/) | [ ] |
| 5 | Find Median from Data Stream | `[H]` | `[G]` `[Meta]` `[A]` | [LC 295](https://leetcode.com/problems/find-median-from-data-stream/) | [ ] |
| 6 | Design Twitter | `[M]` | `[Meta]` | [LC 355](https://leetcode.com/problems/design-twitter/) | [ ] |

---

## Pattern 9: Intervals

**Core Idea:** Sort by start time first. Then either merge overlapping intervals or use a heap to track ongoing intervals.

**Java Template — Merge Intervals:**
```java
Arrays.sort(intervals, (a, b) -> a[0] - b[0]);
List<int[]> merged = new ArrayList<>();
for (int[] interval : intervals) {
    if (merged.isEmpty() || merged.get(merged.size() - 1)[1] < interval[0]) {
        merged.add(interval);
    } else {
        merged.get(merged.size() - 1)[1] = Math.max(merged.get(merged.size() - 1)[1], interval[1]);
    }
}
```

**Java Template — Meeting Rooms (Min-Heap on end times):**
```java
Arrays.sort(intervals, (a, b) -> a[0] - b[0]);
PriorityQueue<Integer> heap = new PriorityQueue<>(); // min-heap of end times
for (int[] interval : intervals) {
    if (!heap.isEmpty() && heap.peek() <= interval[0]) heap.poll();
    heap.offer(interval[1]);
}
return heap.size(); // max rooms needed at any point
```

### Problems

| # | Problem | Difficulty | Company | Link | Status |
|---|---------|-----------|---------|------|--------|
| 1 | Merge Intervals | `[M]` | `[G]` `[Meta]` `[A]` | [LC 56](https://leetcode.com/problems/merge-intervals/) | [ ] |
| 2 | Insert Interval | `[M]` | `[G]` `[Meta]` | [LC 57](https://leetcode.com/problems/insert-interval/) | [ ] |
| 3 | Non-Overlapping Intervals | `[M]` | `[G]` | [LC 435](https://leetcode.com/problems/non-overlapping-intervals/) | [ ] |
| 4 | Meeting Rooms II | `[M]` | `[G]` `[Meta]` `[A]` | [LC 253](https://leetcode.com/problems/meeting-rooms-ii/) · [GFG](https://www.geeksforgeeks.org/find-minimum-platforms-required-for-a-railway-station/) | [ ] |
| 5 | Minimum Interval to Include Each Query | `[H]` | `[G]` | [LC 1851](https://leetcode.com/problems/minimum-interval-to-include-each-query/) | [ ] |
| 6 | Interval List Intersections | `[M]` | `[Meta]` | [LC 986](https://leetcode.com/problems/interval-list-intersections/) | [ ] |

---

## Pattern 10: Tries (Prefix Trees)

**Core Idea:** Build from scratch in Java every time — this is what interviewers check. Trie enables O(m) prefix lookup instead of O(m·n) with a list.

**Java Template — Trie Implementation:**
```java
class TrieNode {
    TrieNode[] children = new TrieNode[26];
    boolean isEnd = false;
}

class Trie {
    TrieNode root = new TrieNode();

    void insert(String word) {
        TrieNode node = root;
        for (char c : word.toCharArray()) {
            int idx = c - 'a';
            if (node.children[idx] == null) node.children[idx] = new TrieNode();
            node = node.children[idx];
        }
        node.isEnd = true;
    }

    boolean search(String word) {
        TrieNode node = root;
        for (char c : word.toCharArray()) {
            int idx = c - 'a';
            if (node.children[idx] == null) return false;
            node = node.children[idx];
        }
        return node.isEnd;
    }

    boolean startsWith(String prefix) {
        TrieNode node = root;
        for (char c : prefix.toCharArray()) {
            int idx = c - 'a';
            if (node.children[idx] == null) return false;
            node = node.children[idx];
        }
        return true;
    }
}
```

### Problems

| # | Problem | Difficulty | Company | Link | Status |
|---|---------|-----------|---------|------|--------|
| 1 | Implement Trie | `[M]` | `[G]` `[Meta]` `[A]` | [LC 208](https://leetcode.com/problems/implement-trie-prefix-tree/) | [ ] |
| 2 | Design Add and Search Words | `[M]` | `[G]` `[Meta]` | [LC 211](https://leetcode.com/problems/design-add-and-search-words-data-structure/) | [ ] |
| 3 | Word Search II | `[H]` | `[G]` `[Meta]` | [LC 212](https://leetcode.com/problems/word-search-ii/) | [ ] |
| 4 | Replace Words | `[M]` | `[G]` | [LC 648](https://leetcode.com/problems/replace-words/) | [ ] |
| 5 | Longest Word in Dictionary | `[M]` | `[G]` | [LC 720](https://leetcode.com/problems/longest-word-in-dictionary/) | [ ] |
