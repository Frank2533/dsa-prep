# Graph Valid Tree — Medium
Problem Link: https://leetcode.com/problems/graph-valid-tree/
Solved Date: 2026-03-22
Pattern Tag: graph / dfs / connected-components / tree-validation
Review Date: 2026-03-25

## SRS Tracking
- Stage: 4
- Review Date: 2026-04-26
- Last Rating: Strong
- Review Count: 1
- Graduated: No

---

# Real World Analogy
—

## Core Insight
A valid tree has exactly two properties: connected (1 component) and acyclic.
For n nodes, acyclic + connected ≡ exactly n-1 edges + 1 component — no explicit cycle detection needed.

## Approach
Check `edges.length == n-1` upfront (rules out cycles cheaply). Then DFS to count
connected components — if count == 1, the graph is fully connected. Both conditions
together guarantee a valid tree.

## Mental Model
```
┌─────────────────────────┬────────────────────────────────────────────────────┐
│ Decision                │ Why                                                │
├─────────────────────────┼────────────────────────────────────────────────────┤
│ Check n-1 edges first   │ Cheapest guard — rules out cycles and              │
│                         │ disconnected graphs with extra edges immediately   │
├─────────────────────────┼────────────────────────────────────────────────────┤
│ Count components via DFS│ If count == 1, all nodes reachable from any root   │
├─────────────────────────┼────────────────────────────────────────────────────┤
│ No explicit cycle check │ n-1 edges + connected ≡ acyclic by definition      │
├─────────────────────────┼────────────────────────────────────────────────────┤
│ defaultdict(list)       │ Isolated nodes won't appear in adjList             │
│ with no edges           │ — avoids KeyError                                  │
└─────────────────────────┴────────────────────────────────────────────────────┘
```

## Pseudocode
```
if edges.length != n - 1 → return False

build undirected adjList
count = 0, visited = {}

for i in 0..n-1:
    if not visited:
        dfs(i)
        count++

return count == 1

dfs(node):
    if visited → return
    mark visited
    for each neighbor: dfs(neighbor)
```

## Complexity
- Time: O(V + E) — every node and edge visited once
- Space: O(V + E) — adjList + visited + recursion stack

## Why this is optimal
Can't do better — must read all edges at least once to verify connectivity.

## Watch Out For
- Must check `edges.length == n-1` BEFORE DFS — a connected cyclic graph passes the component check alone
- Undirected graph → add edge both ways in adjList
- Use `defaultdict(list)` so isolated nodes return `[]` instead of raising `KeyError`

## Dry Run
```
n=5, edges=[[0,1],[0,2],[0,3],[1,4]]
edges.length=4 == n-1=4 ✓

DFS from 0 → visits 0,1,2,3,4 → count=1
return True ✓

n=5, edges=[[0,1],[1,2],[2,3],[1,3],[1,4]]
edges.length=5 != n-1=4 → return False ✓
```

## Boilerplate Template
```python
class Solution:
    def validTree(self, n: int, edges: list[list[int]]) -> bool:
        if len(edges) != n - 1:
            return False

        graph: dict[int, list[int]] = defaultdict(list)
        for a, b in edges:
            graph[a].append(b)
            graph[b].append(a)

        visited: set[int] = set()

        def dfs(node: int) -> None:
            if node in visited:
                return
            visited.add(node)
            for nbr in graph[node]:
                dfs(nbr)

        count = 0
        for i in range(n):
            if i not in visited:
                dfs(i)
                count += 1
        return count == 1
```

