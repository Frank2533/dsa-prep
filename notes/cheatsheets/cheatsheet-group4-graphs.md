# Group 4 — Graphs
# Patterns: Build Graph · DFS · BFS · Cycle Detection · Topological Sort · Bipartite · Dijkstra · Union-Find · MST
# Prerequisite: Group 2 (Queue for BFS, Stack for iterative DFS) · Group 3 (DFS recursive)
# Daily read: open this when working on any graph pattern (3 min)

---

## PREREQUISITE CHAIN
```
DFS recursive (Group 3)       Queue / BFS (Group 2)
        │                              │
        ▼                              ▼
  DFS on Graph              BFS on Graph (unweighted shortest path)
        │                              │
        ├──► Cycle detection           ├──► Multi-source BFS
        ├──► Connected components      └──► Bipartite check (2-coloring)
        └──► Topological Sort (DFS)
                                 Topological Sort (Kahn's BFS)
                                       │
                                       └──► Cycle detection in directed graph

Union-Find (standalone)
        │
        ├──► Cycle detection (undirected)
        └──► MST — Kruskal's

BFS + Heap (Group 2 Heap)
        │
        └──► Dijkstra (weighted shortest path)
                │
                └──► MST — Prim's
```

---

## ── BUILD ADJACENCY LIST ────────────────────────────────────────────────────

```python
from collections import defaultdict

# Undirected graph
graph: dict[int, list[int]] = defaultdict(list)
for u, v in edges:
    graph[u].append(v)
    graph[v].append(u)

# Directed graph (one direction only)
graph[u].append(v)

# Weighted graph (Dijkstra) — store (neighbor, weight) tuples
wgraph: dict[int, list[tuple[int, int]]] = defaultdict(list)
for u, v, w in edges:
    wgraph[u].append((v, w))

# Nodes are 0..n-1? A list of lists is faster and includes isolated nodes:
graph = [[] for _ in range(n)]
```

⚠️ Watch out: undirected graphs need BOTH directions added. Directed graphs get only one. Forgetting the reverse direction is the most common graph setup bug.
⚠️ With a `defaultdict`, iterate `range(n)` for "all nodes" — isolated nodes never appear as keys.

---

## ── DFS ON GRAPH ────────────────────────────────────────────────────────────
# Real world: exploring a cave system — go as deep as possible before backtracking.

```python
def dfs(node: int) -> None:
    visited[node] = True
    for neighbor in graph[node]:
        if not visited[neighbor]:
            dfs(neighbor)

# Count connected components
visited = [False] * n
components = 0
for i in range(n):
    if not visited[i]:
        dfs(i)
        components += 1
```

⚠️ Watch out: mark visited BEFORE recursing — not after. Otherwise you'll revisit nodes and potentially hit infinite recursion.
⚠️ Deep graphs (10⁴+ nodes in a chain) blow Python's recursion limit — switch to an explicit stack or BFS.

---

## ── CYCLE DETECTION ─────────────────────────────────────────────────────────
# Undirected graph — node visited AND not the parent = cycle
# Directed graph — node in current DFS path (on_path) = cycle

```python
# Undirected — DFS with parent tracking
def has_cycle(node: int, parent: int) -> bool:
    visited[node] = True
    for neighbor in graph[node]:
        if not visited[neighbor]:
            if has_cycle(neighbor, node):
                return True
        elif neighbor != parent:
            return True                                  # visited AND not parent = cycle
    return False

# Directed — DFS with recursion stack (on_path)
def has_cycle_directed(node: int) -> bool:
    visited[node] = True
    on_path[node] = True
    for neighbor in graph[node]:
        if on_path[neighbor]:
            return True                                  # back edge = cycle
        if not visited[neighbor] and has_cycle_directed(neighbor):
            return True
    on_path[node] = False                                # remove from current path
    return False
```

⚠️ Watch out: undirected uses `parent` to avoid false cycles. Directed uses `on_path` — must set it to False on backtrack.

---

## ── TOPOLOGICAL SORT ────────────────────────────────────────────────────────
# Real world: course prerequisites — you must take X before Y before Z.
# Only valid for Directed Acyclic Graphs (DAGs).

```python
from collections import deque

# Kahn's Algorithm (BFS — preferred, detects cycle naturally)
in_degree = [0] * num_courses
adj = defaultdict(list)
for course, prereq in prerequisites:
    adj[prereq].append(course)                           # prereq → course
    in_degree[course] += 1

queue = deque(i for i in range(num_courses) if in_degree[i] == 0)
processed = 0
while queue:
    curr = queue.popleft()
    processed += 1
    for nxt in adj[curr]:
        in_degree[nxt] -= 1
        if in_degree[nxt] == 0:
            queue.append(nxt)

# Cycle check: processed != num_courses → cycle exists (nodes in cycle never reach in_degree 0)
return processed == num_courses
```

⚠️ Watch out: if `processed < num_courses` after BFS, a cycle exists — nodes in the cycle never reach in_degree 0 so they're never enqueued.

---

## ── BIPARTITE CHECK ─────────────────────────────────────────────────────────
# Real world: split people into two teams so no two teammates dislike each other.
# 2-coloring: if you can color all nodes with 2 colors (no adjacent same color) → bipartite.

```python
color = [-1] * n

def is_bipartite(start: int) -> bool:
    queue = deque([start])
    color[start] = 0
    while queue:
        node = queue.popleft()
        for neighbor in graph[node]:
            if color[neighbor] == -1:
                color[neighbor] = 1 - color[node]        # flip color
                queue.append(neighbor)
            elif color[neighbor] == color[node]:
                return False                             # same color = not bipartite
    return True

return all(color[i] != -1 or is_bipartite(i) for i in range(n))
```

⚠️ Watch out: run bipartite check from EVERY uncolored node — graph may be disconnected.

---

## ── DIJKSTRA — SHORTEST PATH ────────────────────────────────────────────────
# Real world: Google Maps finding the fastest route — always extend the cheapest known path first.
# Prerequisite: BFS (Group 2) + Heap (Group 2) — Dijkstra IS a BFS with a priority queue.

```python
import heapq, math

dist = [math.inf] * n
dist[src] = 0
pq = [(0, src)]                                          # (cost, node) — cost FIRST so heap orders by it

while pq:
    cost, node = heapq.heappop(pq)
    if cost > dist[node]:
        continue                                         # stale entry — skip
    for next_node, weight in wgraph[node]:
        new_cost = cost + weight
        if new_cost < dist[next_node]:
            dist[next_node] = new_cost
            heapq.heappush(pq, (new_cost, next_node))
```

⚠️ Watch out: `if cost > dist[node]: continue` — the heap may have stale entries from before we found a shorter path. This single line prevents reprocessing them. Without it, Dijkstra is wrong.
⚠️ Tuple order matters: `(cost, node)` — putting node first sorts by node id, not distance.

---

## ── UNION-FIND ──────────────────────────────────────────────────────────────
# Real world: friend groups — find which group someone belongs to, merge groups together.
# Use when: dynamic connectivity, cycle detection, MST (Kruskal).

```python
class UnionFind:
    def __init__(self, n: int):
        self.parent = list(range(n))
        self.rank = [0] * n

    def find(self, x: int) -> int:
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])   # path compression
        return self.parent[x]

    def union(self, x: int, y: int) -> bool:
        px, py = self.find(x), self.find(y)
        if px == py:
            return False                                 # already connected = cycle
        if self.rank[px] < self.rank[py]:
            px, py = py, px
        self.parent[py] = px                             # union by rank
        if self.rank[px] == self.rank[py]:
            self.rank[px] += 1
        return True
```

⚠️ Watch out: `union()` returning `False` = they were already connected = adding this edge creates a cycle. This is the key signal for Redundant Connection problems.

---

## ── MST — KRUSKAL'S (Union-Find) ───────────────────────────────────────────
# Real world: connecting cities with minimum total road cost — always pick cheapest safe road.
# Prerequisite: Union-Find (above)

```python
# Sort all edges by weight, greedily pick if it doesn't form a cycle
edges.sort(key=lambda e: e[2])                           # edges = [u, v, weight]
uf = UnionFind(n)
total_cost = edges_used = 0
for u, v, w in edges:
    if uf.union(u, v):                                   # False = would form cycle, skip
        total_cost += w
        edges_used += 1
        if edges_used == n - 1:
            break                                        # MST complete (n-1 edges)
```

---

## ── MST — PRIM'S (Min-Heap) ────────────────────────────────────────────────
# Real world: growing a tree from one city, always connecting the nearest unvisited city.
# Prerequisite: Dijkstra pattern — same heap structure.
# Best for dense graphs (many edges) like Min Cost to Connect All Points.

```python
in_mst = [False] * n
pq = [(0, 0)]                                            # (cost, node) — start from node 0
total_cost = nodes_added = 0

while pq and nodes_added < n:
    cost, node = heapq.heappop(pq)
    if in_mst[node]:
        continue                                         # already in MST — skip
    in_mst[node] = True
    total_cost += cost
    nodes_added += 1
    for neighbor, weight in wgraph[node]:
        if not in_mst[neighbor]:
            heapq.heappush(pq, (weight, neighbor))
```

⚠️ Watch out: `if in_mst[node]: continue` — same stale entry guard as Dijkstra. Without it you'll add nodes to MST multiple times.

### Variant — Implicit Graph (no adjacency list, compute distances on the fly)
# Use when: every point connects to every other point (e.g. Min Cost to Connect All Points)
# node index → look up coordinates via points[node][0], points[node][1]

```python
min_heap = [(0, 0)]                                      # (cost, node)
visited: set[int] = set()
total = connected = 0

while min_heap:
    cost, node = heapq.heappop(min_heap)
    if node in visited:
        continue
    visited.add(node)
    total += cost
    connected += 1
    x1, y1 = points[node]
    for j in range(n):
        if j not in visited:
            x2, y2 = points[j]
            heapq.heappush(min_heap, (abs(x1 - x2) + abs(y1 - y2), j))
return total if connected == n else -1
```

⚠️ `node` is an index — never use it as a coordinate. Always unpack `points[node]`.
⚠️ Visited check inside inner loop is on `j` (the neighbor), not `node` (already visited).
⚠️ Manhattan distance needs two separate `abs()` calls — one wrapping `dx + dy` is wrong.
⚠️ Space is O(n²) — heap accumulates up to n² entries across all pushes.

### Variant — Virtual Node (well + pipe problems)
# Use when: some nodes can self-source (e.g. build a well) AND connect via edges (pipes).
# Trick: add virtual node 0 → every real node with cost = self-source cost. Run Prim's from 0.
# Card: reference/optimize-water-distribution-solved.md

```python
# add virtual node 0 connected to each house via well cost
for i in range(1, n + 1):
    wgraph[0].append((i, wells[i - 1]))
    wgraph[i].append((0, wells[i - 1]))
# add pipes normally, then run Prim's from node 0 with cost 0
min_heap = [(0, 0)]
```

⚠️ wells[] is 0-indexed, houses are 1-indexed — always use wells[i-1].
⚠️ No connected check needed — virtual node 0 guarantees every house is reachable by construction.

### When to use `connected == n` check in Prim's

╔══════════════════════════════════════════╦════════════════════════════════════════════════════╗
║ Situation                                ║ Connected check?                                   ║
╠══════════════════════════════════════════╬════════════════════════════════════════════════════╣
║ Virtual node added (universal connector) ║ Drop it — always connected by construction         ║
║ All-pairs edges computed (implicit graph)║ Drop it — every node reachable                     ║
║ Problem says "guaranteed connected"      ║ Drop it — trust the constraint                     ║
║ Raw edges only, no synthetic edges       ║ Keep it — graph may be disconnected                ║
║ Problem says "return -1 if impossible"   ║ Keep it — that IS the impossible case              ║
╚══════════════════════════════════════════╩════════════════════════════════════════════════════╝

---

## Common Mistakes — Group 4
# (from the original author's history — add your own as reviews surface them)
- **Graph setup**: forgetting both directions for undirected graphs
- **DFS**: marking visited AFTER recursing instead of before
- **Cycle directed**: not resetting `on_path[node] = False` on backtrack
- **Topological sort**: not checking `processed == n` for cycle detection
- **Dijkstra**: missing `if cost > dist[node]: continue` stale entry guard
- **Union-Find**: not using path compression — find becomes O(n) instead of O(α(n))
- **Prim's / Dijkstra**: forgetting `if in_mst[node]: continue` / stale check

---

## Reference Card Examples (notes/reference/)
- DFS / BFS: `reference/number-of-islands-solved.md` · `reference/clone-graph-solved.md`
- Cycle + Components: `reference/graph-valid-tree-solved.md` · `reference/number-of-connected-components-solved.md`
- Topological Sort: `reference/course-schedule-solved.md`
- Bipartite: `reference/is-graph-bipartite-solved.md` · `reference/possible-bipartition-solved.md`
- Dijkstra: `reference/dijkstras-shortest-path-solved.md`
- Union-Find: `reference/redundant-connection-solved.md`
- MST Prim's Virtual Node: `reference/optimize-water-distribution-solved.md`
- BFS shortest path: `reference/word-ladder-solved.md`
- Multi-source: `reference/pacific-atlantic-water-flow-solved.md` · `reference/surrounded-regions-solved.md`
