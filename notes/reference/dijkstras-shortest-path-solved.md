# Dijkstra's Shortest Path — Medium
Problem Link: https://bytebytego.com/exercises/coding-patterns/graphs/shortest-path
Solved Date: 2026-04-04
Pattern Tag: graph / dijkstra / min-heap

## SRS Tracking
- Stage: 3
- Review Date: 2026-06-22
- Last Rating: Strong
- Review Count: 3
- Graduated: No

---

# Real World Analogy
GPS navigation — you're finding the fastest route from your home to every other location in the city. At each step you always explore the nearest unvisited destination first, updating travel times as you discover faster routes.

## Core Insight
Always process the globally cheapest unvisited node next — a min-heap gives you this in O(log V), and once a node is settled its distance is final (no negative weights can improve it later).

## Approach
Build an adjacency list from the edge list. Use a min-heap seeded with the start node at cost 0. Each time you poll the cheapest entry, skip it if already visited, otherwise settle it and offer all its neighbors only if the new path is strictly shorter than what's known.

## Mental Model

╔══════════════════════════════════════════╦══════════════════════════════════════════════════════╗
║ Decision                                 ║ Why                                                  ║
╠══════════════════════════════════════════╬══════════════════════════════════════════════════════╣
║ Min-heap ordered by distance             ║ Guarantees we always settle the cheapest node next   ║
║ Check visited on POLL, not on offer      ║ Stale entries can exist in heap — skip them at poll  ║
║ Distance check before offering           ║ Prevents heap bloat — only add strictly better paths ║
║ Update distances[nbr] before offering    ║ Heap entry must match the recorded best distance     ║
║ Fill distances with MAX_VALUE            ║ Represents unreachable — return -1 for these         ║
╚══════════════════════════════════════════╩══════════════════════════════════════════════════════╝

## Pseudocode
```
build adjList from edges (both directions for undirected)
fill distances[n] with MAX_VALUE
distances[start] = 0
heappush(minHeap, (0, start))

while heap not empty:
    poll (currNode, currDist)
    if visited → skip
    mark visited

    for each neighbor (nbrNode, weight):
        if not visited:
            newDist = currDist + weight
            if newDist < distances[nbrNode]:
                distances[nbrNode] = newDist
                heappush(heap, (newDist, nbrNode))

return distances (MAX_VALUE → -1 for unreachable)
```

## Complexity

### Time: O((V + E) log V)

╔═══════════════════════╦════════════════╦══════════════════════════════════════════════╗
║ Component             ║ Cost           ║ Why                                          ║
╠═══════════════════════╬════════════════╬══════════════════════════════════════════════╣
║ Build adjacency list  ║ O(E)           ║ One pass through all edges                   ║
║ Heap poll (per node)  ║ O(V log V)     ║ Each node settled once × log V per poll      ║
║ Neighbor processing   ║ O(E log V)     ║ Each edge visited once × log V per offer     ║
║ Total                 ║ O((V+E) log V) ║ Dominated by edge processing                 ║
╚═══════════════════════╩════════════════╩══════════════════════════════════════════════╝

### Space: O(V + E)

╔══════════════════╦══════════╦══════════════════════════════════════════════╗
║ Structure        ║ Size     ║ Why                                          ║
╠══════════════════╬══════════╬══════════════════════════════════════════════╣
║ Adjacency list   ║ O(V + E) ║ V lists + E total edge entries               ║
║ distances array  ║ O(V)     ║ One entry per node                           ║
║ visited set      ║ O(V)     ║ At most V nodes settled                      ║
║ min-heap         ║ O(V)     ║ Distance check keeps heap bounded at O(V)    ║
╚══════════════════╩══════════╩══════════════════════════════════════════════╝

## Why this is optimal
You must examine every edge at least once and each heap operation costs O(log V) — O((V+E) log V) with a binary heap is the practical optimum; Fibonacci heap gives O(V log V + E) but is never used in interviews.

## Watch Out For
- `distances[start] = 0` not `distances[0]` — easy to hardcode wrong
- Visited check fires on **poll**, not on offer — stale entries are discarded lazily
  - Why: marking visited on *offer* settles a node before processing it. A→B(10), A→C(1), C→B(1): offering B marks it visited immediately, so when C is polled and tries to update B via path=2, B is already "settled" at 10. Result: B=10 instead of 2.
  - Rule: a node is only settled when *polled* — that's when you know no shorter path can arrive.
- Distance check before offering — without it heap grows to O(E) and you get O(E log E)
- Unreachable nodes stay at `MAX_VALUE` — return `-1` for these in the result
- Heap entries must be `(dist, node)` — distance FIRST, or the heap orders by node id

## Dry Run
Graph: n=6, edges=[[0,1,5],[0,2,3],[1,2,1],[1,3,4],[2,3,4],[2,4,5]], start=0

```
Poll (0,0)  → offer (1,5) (2,3)          distances=[0,5,3,∞,∞,∞]
Poll (2,3)  → offer (1,4✅) (3,7) (4,8)  distances=[0,4,3,7,8,∞]  ← beats old (1,5)
Poll (1,4)  → 3: 4+4=8 > 7 ❌ skip       distances unchanged
Poll (1,5)  → already visited, skip (stale)
Poll (3,7)  → all neighbors visited
Poll (4,8)  → all neighbors visited
Result: [0, 4, 3, 7, 8, -1]
```

## Variant — Network Delay Time (LeetCode 743)
Problem Link: https://leetcode.com/problems/network-delay-time/

**Differences from base:**
- Directed graph → one-way edges only (drop the reverse `adj_list[b].append(...)` line)
- 1-indexed nodes → `distances = [math.inf] * (n + 1)`
- Return `max(distances[1..n])` — "all nodes received" = last node to be reached
- Stale-check without visited set: `if (currTime > distances[currNode]) continue;`

```python
class Solution:
    def networkDelayTime(self, times: list[list[int]], n: int, k: int) -> int:
        graph: dict[int, list[tuple[int, int]]] = defaultdict(list)
        for a, b, c in times:
            graph[a].append((b, c))

        distances = [math.inf] * (n + 1)
        distances[k] = 0

        min_heap = [(0, k)]  # (time, node) — time first so heap orders by it

        while min_heap:
            curr_time, curr_node = heapq.heappop(min_heap)
            if curr_time > distances[curr_node]:
                continue  # stale check — no visited set needed

            for nbr, w in graph[curr_node]:
                new_time = curr_time + w
                if new_time < distances[nbr]:
                    distances[nbr] = new_time
                    heapq.heappush(min_heap, (new_time, nbr))

        result = max(distances[1:])
        return -1 if result == math.inf else result
```

**Stale-check vs visited set:** Both are correct. `currTime > distances[currNode]` skips a poll if a shorter path already settled this node. The visited set does the same via explicit membership tracking. Stale-check is slightly leaner — no set allocation.

## Boiler Plate Template

```python
import heapq
import math
from collections import defaultdict


def shortest_path(n: int, edges: list[list[int]], start: int) -> list[int]:
    adj_list: dict[int, list[tuple[int, int]]] = defaultdict(list)
    for a, b, c in edges:
        adj_list[a].append((b, c))
        adj_list[b].append((a, c))  # remove for directed

    distances = [math.inf] * n
    distances[start] = 0

    visited: set[int] = set()
    min_heap = [(0, start)]  # (dist, node)

    while min_heap:
        curr_dist, curr_node = heapq.heappop(min_heap)
        if curr_node in visited:
            continue
        visited.add(curr_node)

        for nbr, w in adj_list[curr_node]:
            if nbr not in visited:
                new_dist = curr_dist + w
                if new_dist < distances[nbr]:
                    distances[nbr] = new_dist
                    heapq.heappush(min_heap, (new_dist, nbr))

    return [-1 if d == math.inf else d for d in distances]
```
