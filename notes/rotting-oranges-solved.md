# Rotting Oranges — Medium
Problem Link: https://leetcode.com/problems/rotting-oranges/
Solved Date: 2026-03-24
Pattern Tag: graph / multi-source-bfs / matrix / time-simulation

## SRS Tracking
- Stage: 4
- Review Date: 2026-04-07
- Last Rating: Strong
- Review Count: 4
- Graduated: No

---

# Real World Analogy
Like a disease spreading through a population simultaneously from multiple infected patients — each minute, every infected person infects all adjacent healthy ones. Count minutes until all are infected (or detect if some are unreachable).

## Core Insight
Multi-source BFS from all initially rotten oranges simultaneously. Each BFS level = 1 minute. After BFS, if any fresh oranges remain, return -1. Otherwise return the number of levels processed.

## Approach
Enqueue all initially rotten oranges. Count fresh oranges. BFS level by level: at each level, spread rot to 4-directional fresh neighbors, decrement fresh count. Return minutes when fresh count hits 0 (or -1 if not).

## Mental Model
```
┌──────────────────────────────────────┬───────────────────────────────────────┐
│ Decision                             │ Why                                   │
├──────────────────────────────────────┼───────────────────────────────────────┤
│ Multi-source BFS (not single-source) │ All rotten oranges spread at the same │
│                                      │ time — simulate simultaneity          │
├──────────────────────────────────────┼───────────────────────────────────────┤
│ Count fresh oranges separately       │ After BFS, check if any are left over │
│                                      │ (isolated from all rotten ones)       │
├──────────────────────────────────────┼───────────────────────────────────────┤
│ minutes++ only when level non-empty  │ Don't count time for the last empty   │
│                                      │ level — increment per BFS wave        │
└──────────────────────────────────────┴───────────────────────────────────────┘
```

## Pseudocode
```
queue = [], fresh = 0
for each cell:
    if cell == 2: queue.add(cell)
    if cell == 1: fresh++

minutes = 0
while queue not empty AND fresh > 0:
    for each in current level:
        for each valid fresh neighbor:
            mark as 2, fresh--, queue.add
    minutes++

return fresh == 0 ? minutes : -1
```

## Complexity
- Time: O(m*n) — each cell enqueued/processed at most once
- Space: O(m*n) — queue

## Watch Out For
- Start with ALL rotten oranges in queue (multi-source, not single)
- Increment `minutes` per BFS level, not per cell
- If no fresh oranges initially, return 0 (already done)
- Isolated fresh oranges (not reachable from any rotten) → return -1

## Dry Run
```
[[2,1,1],[1,1,0],[0,1,1]]
Initial queue: [(0,0)], fresh=6

Minute 1: rot (0,1),(1,0) → fresh=4, queue=[(0,1),(1,0)]
Minute 2: rot (0,2),(1,1) → fresh=2, queue=[(0,2),(1,1)]
Minute 3: rot (2,1) → fresh=1, queue=[(2,1)]
Minute 4: rot (2,2) → fresh=0, queue=[(2,2)]
Return 4 ✓
```

## Boilerplate Template
```python
from collections import deque


class Solution:
    def orangesRotting(self, grid: list[list[int]]) -> int:
        rows, cols = len(grid), len(grid[0])
        queue: deque[tuple[int, int]] = deque()
        fresh = 0

        for r in range(rows):
            for c in range(cols):
                if grid[r][c] == 2:
                    queue.append((r, c))
                elif grid[r][c] == 1:
                    fresh += 1

        minutes = 0
        dirs = ((1, 0), (-1, 0), (0, 1), (0, -1))
        while queue and fresh > 0:
            for _ in range(len(queue)):
                r, c = queue.popleft()
                for dr, dc in dirs:
                    nr, nc = r + dr, c + dc
                    if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 1:
                        grid[nr][nc] = 2
                        fresh -= 1
                        queue.append((nr, nc))
            minutes += 1
        return minutes if fresh == 0 else -1
```
