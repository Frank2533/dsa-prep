# Group 2 — Linear Structures
# Patterns: Stack · Monotonic Stack · Queue · BFS · Multi-source BFS · Heap
# Prerequisite: Group 1 (HashMap for BFS visited tracking)
# Daily read: open this when working on any Group 2 pattern (3 min)

---

## PREREQUISITE CHAIN
```
Array / HashMap (Group 1)
    │
    ├──► Stack → Monotonic Stack (next greater, largest rectangle)
    │
    └──► Queue → BFS → Multi-source BFS → 0-1 BFS
                  │
                  └──► Heap (priority-ordered BFS = Dijkstra → see Group 4)
```

---

## ── STACK ───────────────────────────────────────────────────────────────────
# Real world: a stack of plates — you always add/remove from the top only.

```python
stack: list[int] = []
stack.append(x)      # push to top
stack.pop()          # remove from top (IndexError if empty)
stack[-1]            # peek top, don't remove (IndexError if empty)
not stack            # is empty
len(stack)

# Safe peek/pop
if stack:
    top = stack[-1]
```

⚠️ Watch out: a plain `list` IS the stack — `append`/`pop` are O(1) at the end. Never `pop(0)` / `insert(0, x)` (O(n)); use `collections.deque` if you need both ends.

---

## ── MONOTONIC STACK ─────────────────────────────────────────────────────────
# Real world: a bouncer line — shorter people get pushed out when a taller person arrives.
# Use when: next greater/smaller element, largest rectangle, trapping rain water.

```python
# Next Greater Element (monotonic decreasing stack — stores indices)
result = [-1] * n
stack: list[int] = []                      # stores INDICES
for i in range(n):
    while stack and arr[stack[-1]] < arr[i]:
        result[stack.pop()] = arr[i]       # i is the next greater for popped index
    stack.append(i)

# Next Smaller Element (monotonic increasing stack)
for i in range(n):
    while stack and arr[stack[-1]] > arr[i]:
        result[stack.pop()] = arr[i]
    stack.append(i)

# Circular array — iterate twice
for i in range(2 * n):
    idx = i % n
    while stack and arr[stack[-1]] < arr[idx]:
        result[stack.pop()] = arr[idx]
    if i < n:
        stack.append(i)                    # only push in first pass
```

⚠️ Watch out: always store INDICES in the stack, not values — you need the index to fill the result array. Values can be retrieved as `arr[stack[-1]]`.

---

## ── QUEUE / BFS ─────────────────────────────────────────────────────────────
# Real world: a checkout line — first person in is the first person served.
# BFS explores nodes level by level — guarantees shortest path in unweighted graphs.

```python
from collections import deque

# Standard BFS on graph
queue = deque([start])
visited = [False] * n
visited[start] = True
while queue:
    node = queue.popleft()
    for neighbor in graph[node]:
        if not visited[neighbor]:
            visited[neighbor] = True       # mark on ENQUEUE, not dequeue
            queue.append(neighbor)

# Level-order BFS — capture one full level at a time
while queue:
    for _ in range(len(queue)):            # ← range() snapshots size BEFORE loop
        node = queue.popleft()
        # process node
        for neighbor in graph[node]:
            if not visited[neighbor]:
                visited[neighbor] = True
                queue.append(neighbor)
    level += 1                             # one full level done

# BFS on grid (4-directional)
DIRS = ((0, 1), (0, -1), (1, 0), (-1, 0))
queue = deque([(start_r, start_c)])
visited = [[False] * n for _ in range(m)]
visited[start_r][start_c] = True
while queue:
    r, c = queue.popleft()
    for dr, dc in DIRS:
        nr, nc = r + dr, c + dc
        if not (0 <= nr < m and 0 <= nc < n) or visited[nr][nc]:
            continue
        visited[nr][nc] = True
        queue.append((nr, nc))
```

⚠️ Watch out: level size MUST be captured before the inner loop — `for _ in range(len(queue))` does this automatically; a `while` over `len(queue)` does NOT (queue grows as you enqueue children).
⚠️ Use `deque.popleft()` — `list.pop(0)` is O(n) and turns BFS into O(V²).

---

## ── MULTI-SOURCE BFS ────────────────────────────────────────────────────────
# Real world: multiple fires spreading simultaneously — all start at the same "distance 0".
# Use when: distance from multiple sources (Walls & Gates, Rotting Oranges).

```python
queue = deque()

# Seed ALL sources first before starting BFS
for r in range(m):
    for c in range(n):
        if grid[r][c] == SOURCE:
            queue.append((r, c))
            visited[r][c] = True

# Then standard BFS from here — all sources expand simultaneously
while queue:
    r, c = queue.popleft()
    for dr, dc in DIRS:
        nr, nc = r + dr, c + dc
        if not (0 <= nr < m and 0 <= nc < n) or visited[nr][nc]:
            continue
        # process and enqueue
```

⚠️ Watch out: seed ALL sources BEFORE starting the BFS loop. If you BFS from one source, then add the next, distances will be wrong.

---

## ── HEAP / PRIORITY QUEUE ───────────────────────────────────────────────────
# Real world: a hospital emergency room — most critical patient always seen next.
# `heapq` = functions on a plain list, MIN-heap only.

```python
import heapq

# Min-heap (default)
heap: list[int] = []
heapq.heappush(heap, x)      # add
heapq.heappop(heap)          # remove and return min
heap[0]                      # view min without removing
len(heap); not heap
heapq.heapify(nums)          # O(n) build in place
heapq.heappushpop(heap, x)   # push then pop — faster than both separately

# Max-heap — negate on the way in AND out
heapq.heappush(max_heap, -x)
largest = -heapq.heappop(max_heap)
largest = -max_heap[0]

# Custom ordering — push tuples; compared element by element
heapq.heappush(pq, (dist, node))                  # min by dist, ties broken by node
heapq.heappush(pq, (-freq, word))                 # max freq, then lex ASC on ties
# ⚠️ ties fall through to the next tuple element — if it's not comparable
#    (ListNode, custom object), add a unique counter: (val, i, node)

# Custom — K most frequent strings (freq desc, then lex asc), keep heap of size K
# Lex-desc inside a min-heap needs a wrapper with __lt__:
class Item:
    def __init__(self, word: str, freq: int):
        self.word, self.freq = word, freq
    def __lt__(self, other: "Item") -> bool:      # "smaller" = evicted first
        if self.freq != other.freq:
            return self.freq < other.freq
        return self.word > other.word             # lex-larger word is evicted first

# K largest elements — min-heap of size K (evict smallest)
heap = []
for num in nums:
    heapq.heappush(heap, num)
    if len(heap) > k:
        heapq.heappop(heap)                       # remove smallest → keeps K largest
# heap[0] = Kth largest     (one-liner: heapq.nlargest(k, nums))

# K smallest elements — max-heap of size K (evict largest), via negation
heap = []
for num in nums:
    heapq.heappush(heap, -num)
    if len(heap) > k:
        heapq.heappop(heap)                       # remove largest → keeps K smallest

# Merge K sorted lists / arrays — heap of (value, list index, element index)
pq = [(lst[0], i, 0) for i, lst in enumerate(lists) if lst]
heapq.heapify(pq)
# pop min, then push next element from the same list

# Two-heap pattern (find median)
lo: list[int] = []   # max-heap (negated) — lower half
hi: list[int] = []   # min-heap — upper half
# invariant: len(lo) == len(hi) OR len(lo) == len(hi) + 1
```

⚠️ Watch out: `heapq` is min-heap only — forgetting to negate BOTH on push and on pop/peek is the #1 max-heap bug.
⚠️ Tuple ties compare the next field — `(5, ListNode)` vs `(5, ListNode)` raises `TypeError`. Insert an index/counter as a tiebreaker.

---

## Common Mistakes — Group 2
# (from the original author's history — add your own as reviews surface them)
- **Queue type**: using `list.pop(0)` instead of `deque.popleft()` — silent O(n) per pop
- **Monotonic stack**: storing values instead of indices — can't fill result array
- **Level-order BFS**: reading `len(queue)` inside the loop instead of snapshotting it before
- **Multi-source BFS**: seeding sources one at a time instead of all upfront
- **Heap ordering**: forgetting to negate for max-heap, or non-comparable tuple tiebreakers

---

## Reference Card Examples (notes/reference/)
- Stack: `reference/evaluate-reverse-polish-notation-solved.md` · `reference/valid-parentheses-solved.md`
- Monotonic Stack: `reference/next-greater-element-i-solved.md` · `reference/sliding-window-maximum-solved.md`
- BFS level-order: `reference/maximum-width-binary-tree-solved.md` · `reference/binary-tree-right-side-view-solved.md`
- Multi-source BFS: `reference/rotting-oranges-solved.md` · `reference/walls-and-gates-solved.md`
- Heap: `reference/merge-k-sorted-lists-solved.md` · `reference/find-median-data-stream-solved.md`
- BFS trick (carry-forward): `reference/nested-list-weight-sum-ii-solved.md`
