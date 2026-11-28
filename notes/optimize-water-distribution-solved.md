# Optimize Water Distribution in a Village — Hard
Problem Link: https://leetcode.com/problems/optimize-water-distribution-in-a-village/
Solved Date: 2026-06-28
Pattern Tag: graph / mst / virtual-node / prim's

## SRS Tracking
- Stage: 1
- Review Date: 2026-07-03
- Last Rating: Weak
- Review Count: 1
- Graduated: No

---

# Real World Analogy
Setting up water supply for a village — each house can drill its own well (fixed cost) or receive water via a pipe from a neighbor. You want all houses supplied at minimum total cost. "Drilling a well" = connecting to a virtual water tower node.

## Core Insight
Add a virtual node 0 (water source) with edges to every house i at cost wells[i-1], then find MST of this augmented graph — Prim's naturally picks wells vs pipes optimally.

## Approach
Build adjacency list with virtual node 0 connected to every house via well cost. Add all pipe edges bidirectionally. Run Prim's from node 0. Because node 0 connects to every house, the graph is always fully connected — no disconnection check needed.

## Mental Model

╔══════════════════════════════════════════╦══════════════════════════════════════════════════════╗
║ Decision                                 ║ Why                                                  ║
╠══════════════════════════════════════════╬══════════════════════════════════════════════════════╣
║ Virtual node 0                           ║ Converts "build well" into an edge — MST handles it  ║
║ Start Prim's from node 0                 ║ Node 0 is the universal connector                    ║
║ No connected check                       ║ Node 0 guarantees all houses always reachable        ║
║ Mark visited only on poll                ║ Lazy deletion — allows cheaper path to win           ║
╚══════════════════════════════════════════╩══════════════════════════════════════════════════════╝

## Pseudocode
```
for i = 1..n: add edges 0↔i with cost wells[i-1]
for each pipe [a,b,c]: add edges a↔b with cost c
heappush(minHeap, (0, 0))  # (cost, node)
while heap not empty:
  poll (node, cost)
  if visited: skip
  mark visited, total += cost
  push unvisited neighbors
return total
```

## Complexity

### Time: O((V + E) log E)

╔═══════════════════════╦════════════════╦══════════════════════════════════════════════╗
║ Component             ║ Cost           ║ Why                                          ║
╠═══════════════════════╬════════════════╬══════════════════════════════════════════════╣
║ Build graph           ║ O(V + E)       ║ n well edges + |pipes| pipe edges            ║
║ Prim's heap ops       ║ O(E log E)     ║ each edge pushed/popped once                 ║
║ Total                 ║ O((V+E) log E) ║ heap dominates                               ║
╚═══════════════════════╩════════════════╩══════════════════════════════════════════════╝

### Space: O(V + E)

╔══════════════════╦══════════╦══════════════════════════════════════════════╗
║ Structure        ║ Size     ║ Why                                          ║
╠══════════════════╬══════════╬══════════════════════════════════════════════╣
║ Graph            ║ O(V+E)   ║ n+1 nodes, n well edges + |pipes|           ║
║ Heap             ║ O(E)     ║ at most all edges queued                     ║
║ Visited set      ║ O(V)     ║ n+1 nodes                                   ║
╚══════════════════╩══════════╩══════════════════════════════════════════════╝

### Why Optimal
Must touch every edge at least once to find MST — O(E log E) is the theoretical floor for comparison-based MST.

╔══════════════════════╦══════════════╦════════════════════════════════════════════╗
║ Algorithm / Approach ║ Time         ║ Note                                       ║
╠══════════════════════╬══════════════╬════════════════════════════════════════════╣
║ Prim's + virtual 0   ║ O(E log E)   ║ This solution                              ║
╠══════════════════════╬══════════════╬════════════════════════════════════════════╣
║ Kruskal's + DSU      ║ O(E log E)   ║ Same complexity, sort all edges then union ║
╚══════════════════════╩══════════════╩══════════════════════════════════════════════╝

## Watch Out For
- Do NOT mark visited when pushing to heap — only on poll (lazy deletion)
- wells[] is 0-indexed but houses are 1-indexed — use `wells[i-1]`
- Virtual node is node 0, so total nodes = n+1 in your mental model
- No connected check needed — virtual node 0 guarantees every house is reachable

## Dry Run
`n=2, wells=[5,1], pipes=[[1,2,10]]`
```
Graph: 0→[(1,5),(2,1)], 1→[(0,5),(2,10)], 2→[(0,1),(1,10)]
Heap: [(0,0)]
Poll (0,0): visited={0}, total=0. Push (1,5),(2,1)
Poll (2,1): visited={0,2}, total=1. Push (1,10), skip 0
Poll (1,5): visited={0,1,2}, total=6. Done.
Return 6 ✅  (well house2=1 + well house1=5, pipe too expensive at 10)
```

## Boiler Plate Template

```python
import heapq
from collections import defaultdict


class Solution:
    def minCostToSupplyWater(self, n: int, wells: list[int], pipes: list[list[int]]) -> int:
        total = 0
        graph: dict[int, list[tuple[int, int]]] = defaultdict(list)  # node -> [(cost, nbr)]

        for i in range(1, n + 1):
            graph[0].append((wells[i - 1], i))
            graph[i].append((wells[i - 1], 0))
        for a, b, c in pipes:
            graph[a].append((c, b))
            graph[b].append((c, a))

        min_heap = [(0, 0)]  # (cost, node)
        visited: set[int] = set()

        while min_heap:
            curr_cost, curr_node = heapq.heappop(min_heap)
            if curr_node in visited:
                continue
            visited.add(curr_node)
            total += curr_cost
            for cost, nbr in graph[curr_node]:
                if nbr not in visited:
                    heapq.heappush(min_heap, (cost, nbr))

        return total
```
