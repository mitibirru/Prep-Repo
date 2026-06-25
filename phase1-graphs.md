# Phase 1 — Group C: Graphs

> Graph problems are the most common differentiator at Google and senior+ levels. Know BFS, DFS, Union-Find, Dijkstra, and Topological Sort cold.

---

## Pattern 11: Graphs — BFS / DFS / Union-Find / Topological Sort

**Core Idea:**
- **BFS** → shortest path in unweighted graphs, multi-source spread (fire, water)
- **DFS** → connectivity, cycle detection, path existence, backtracking on graph
- **Union-Find (DSU)** → dynamic connectivity, detect cycle in undirected graph
- **Topological Sort** → dependency ordering (Kahn's BFS or DFS-based)

**Java Template — BFS (Shortest Path Unweighted):**
```java
Queue<Integer> queue = new LinkedList<>();
boolean[] visited = new boolean[n];
queue.offer(start);
visited[start] = true;
int steps = 0;
while (!queue.isEmpty()) {
    int size = queue.size();
    for (int i = 0; i < size; i++) {
        int node = queue.poll();
        if (node == target) return steps;
        for (int neighbor : graph.get(node)) {
            if (!visited[neighbor]) {
                visited[neighbor] = true;
                queue.offer(neighbor);
            }
        }
    }
    steps++;
}
```

**Java Template — DFS (Visited Array):**
```java
boolean[] visited = new boolean[n];

void dfs(int node, List<List<Integer>> graph) {
    visited[node] = true;
    for (int neighbor : graph.get(node)) {
        if (!visited[neighbor]) dfs(neighbor, graph);
    }
}
```

**Java Template — Union-Find (DSU):**
```java
int[] parent, rank;

void init(int n) {
    parent = new int[n]; rank = new int[n];
    for (int i = 0; i < n; i++) parent[i] = i;
}

int find(int x) {
    if (parent[x] != x) parent[x] = find(parent[x]); // path compression
    return parent[x];
}

boolean union(int x, int y) {
    int px = find(x), py = find(y);
    if (px == py) return false; // already connected (cycle!)
    if (rank[px] < rank[py]) { int t = px; px = py; py = t; }
    parent[py] = px;
    if (rank[px] == rank[py]) rank[px]++;
    return true;
}
```

**Java Template — Topological Sort (Kahn's BFS):**
```java
int[] inDegree = new int[n];
for (int[] edge : prerequisites) inDegree[edge[0]]++;

Queue<Integer> queue = new LinkedList<>();
for (int i = 0; i < n; i++) if (inDegree[i] == 0) queue.offer(i);

List<Integer> order = new ArrayList<>();
while (!queue.isEmpty()) {
    int node = queue.poll();
    order.add(node);
    for (int neighbor : graph.get(node)) {
        if (--inDegree[neighbor] == 0) queue.offer(neighbor);
    }
}
// if order.size() != n → cycle exists
```

### Problems

| # | Problem | Difficulty | Company | Link | Status |
|---|---------|-----------|---------|------|--------|
| 1 | Number of Islands | `[M]` | `[G]` `[Meta]` `[A]` | [LC 200](https://leetcode.com/problems/number-of-islands/) | [ ] |
| 2 | Clone Graph | `[M]` | `[G]` `[Meta]` | [LC 133](https://leetcode.com/problems/clone-graph/) | [ ] |
| 3 | Max Area of Island | `[M]` | `[G]` `[A]` | [LC 695](https://leetcode.com/problems/max-area-of-island/) | [ ] |
| 4 | Pacific Atlantic Water Flow | `[M]` | `[G]` | [LC 417](https://leetcode.com/problems/pacific-atlantic-water-flow/) | [ ] |
| 5 | Surrounded Regions | `[M]` | `[G]` | [LC 130](https://leetcode.com/problems/surrounded-regions/) | [ ] |
| 6 | Rotting Oranges | `[M]` | `[G]` `[Meta]` `[A]` | [LC 994](https://leetcode.com/problems/rotting-oranges/) | [ ] |
| 7 | Course Schedule | `[M]` | `[G]` `[Meta]` `[A]` | [LC 207](https://leetcode.com/problems/course-schedule/) | [ ] |
| 8 | Course Schedule II | `[M]` | `[G]` `[Meta]` | [LC 210](https://leetcode.com/problems/course-schedule-ii/) | [ ] |
| 9 | Redundant Connection | `[M]` | `[G]` | [LC 684](https://leetcode.com/problems/redundant-connection/) | [ ] |
| 10 | Number of Connected Components | `[M]` | `[G]` `[Meta]` | [LC 323](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/) · [GFG](https://www.geeksforgeeks.org/connected-components-in-an-undirected-graph/) | [ ] |
| 11 | Graph Valid Tree | `[M]` | `[G]` | [LC 261](https://leetcode.com/problems/graph-valid-tree/) · [GFG](https://www.geeksforgeeks.org/check-given-graph-tree/) | [ ] |
| 12 | Walls and Gates | `[M]` | `[G]` `[Meta]` | [LC 286](https://leetcode.com/problems/walls-and-gates/) · [GFG](https://www.geeksforgeeks.org/multi-source-bfs/) | [ ] |
| 13 | Word Ladder | `[H]` | `[G]` `[Meta]` | [LC 127](https://leetcode.com/problems/word-ladder/) | [ ] |

---

## Pattern 12: Advanced Graphs — Weighted Shortest Path & MST

**Core Idea:**
- **Dijkstra** → single-source shortest path, non-negative weights. O((V + E) log V) with min-heap.
- **Bellman-Ford** → handles negative weights, detect negative cycles. O(V·E).
- **Floyd-Warshall** → all-pairs shortest path. O(V³). Use when V is small.
- **Prim's / Kruskal's** → Minimum Spanning Tree (MST).

**Java Template — Dijkstra:**
```java
// graph: adjacency list of int[]{neighbor, weight}
int[] dist = new int[n];
Arrays.fill(dist, Integer.MAX_VALUE);
dist[src] = 0;

// PQ: [distance, node]
PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[0] - b[0]);
pq.offer(new int[]{0, src});

while (!pq.isEmpty()) {
    int[] curr = pq.poll();
    int d = curr[0], node = curr[1];
    if (d > dist[node]) continue; // stale entry
    for (int[] edge : graph[node]) {
        int next = edge[0], weight = edge[1];
        if (dist[node] + weight < dist[next]) {
            dist[next] = dist[node] + weight;
            pq.offer(new int[]{dist[next], next});
        }
    }
}
```

**Java Template — Bellman-Ford:**
```java
int[] dist = new int[n];
Arrays.fill(dist, Integer.MAX_VALUE);
dist[src] = 0;

for (int i = 0; i < n - 1; i++) { // relax n-1 times
    for (int[] edge : edges) {
        int u = edge[0], v = edge[1], w = edge[2];
        if (dist[u] != Integer.MAX_VALUE && dist[u] + w < dist[v]) {
            dist[v] = dist[u] + w;
        }
    }
}
// n-th relaxation → negative cycle if any dist changes
```

**Java Template — Kruskal's MST (Union-Find):**
```java
// Sort edges by weight ascending
Arrays.sort(edges, (a, b) -> a[2] - b[2]);
int cost = 0;
for (int[] edge : edges) {
    if (union(edge[0], edge[1])) { // not same component
        cost += edge[2];
    }
}
```

### Problems

| # | Problem | Difficulty | Company | Link | Status |
|---|---------|-----------|---------|------|--------|
| 1 | Network Delay Time | `[M]` | `[G]` `[OAI]` | [LC 743](https://leetcode.com/problems/network-delay-time/) | [ ] |
| 2 | Cheapest Flights Within K Stops | `[M]` | `[G]` `[A]` | [LC 787](https://leetcode.com/problems/cheapest-flights-within-k-stops/) | [ ] |
| 3 | Path With Minimum Effort | `[M]` | `[G]` | [LC 1631](https://leetcode.com/problems/path-with-minimum-effort/) | [ ] |
| 4 | Min Cost to Connect All Points | `[M]` | `[G]` | [LC 1584](https://leetcode.com/problems/min-cost-to-connect-all-points/) | [ ] |
| 5 | Swim in Rising Water | `[H]` | `[G]` | [LC 778](https://leetcode.com/problems/swim-in-rising-water/) | [ ] |
| 6 | Reconstruct Itinerary | `[H]` | `[G]` | [LC 332](https://leetcode.com/problems/reconstruct-itinerary/) | [ ] |
| 7 | Alien Dictionary | `[H]` | `[G]` `[Meta]` `[A]` | [LC 269](https://leetcode.com/problems/alien-dictionary/) · [GFG](https://www.geeksforgeeks.org/given-sorted-dictionary-find-precedence-characters/) | [ ] |
| 8 | Shortest Path in Binary Matrix | `[M]` | `[Meta]` `[A]` | [LC 1091](https://leetcode.com/problems/shortest-path-in-binary-matrix/) | [ ] |
| 9 | Find the City With the Smallest Number of Neighbors | `[M]` | `[G]` | [LC 1334](https://leetcode.com/problems/find-the-city-with-the-smallest-number-of-neighbors-at-a-threshold-distance/) | [ ] |

---

## Graph Interview Tips

1. **Always clarify**: directed or undirected? weighted or unweighted? Can there be cycles?
2. **Grid = Graph**: every `(row, col)` cell is a node; 4-directional neighbors are edges.
3. **Multi-source BFS**: when multiple starting points exist (e.g., all rotten oranges, all gates), add ALL sources to the queue before the BFS loop.
4. **Cycle detection in directed graph**: use DFS with 3-color marking (`0 = unvisited`, `1 = in-stack`, `2 = done`). Union-Find works for undirected only.
5. **Topological sort fails** (cycle present) when not all nodes appear in the final order — check `order.size() == numNodes`.
