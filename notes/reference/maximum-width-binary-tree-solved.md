# Maximum Width of Binary Tree — Medium
Problem Link: https://leetcode.com/problems/maximum-width-of-binary-tree/
Solved Date: 2026-03-24
Pattern Tag: bfs / level-order / index-tracking / width-calculation

## SRS Tracking
- Stage: 4
- Review Date: 2026-04-07
- Last Rating: Strong
- Review Count: 4
- Graduated: No

---

# Real World Analogy
Like measuring the width of a family tree diagram where empty spots in a generation still count — the width is the distance between the leftmost and rightmost non-null members of any generation.

## Core Insight
Assign indices to nodes (root=0, left child=2i+1, right child=2i+2). Width of each level = last_index - first_index + 1. Normalize by subtracting first index to prevent overflow.

## Approach
BFS level by level. Each BFS entry is (node, index). At each level: width = last.index - first.index + 1. When enqueueing children, use normalized indices relative to current level's first node.

## Mental Model
```
┌──────────────────────────────────────┬───────────────────────────────────────┐
│ Decision                             │ Why                                   │
├──────────────────────────────────────┼───────────────────────────────────────┤
│ Normalize: subtract level's first    │ Indices grow exponentially (2^depth)  │
│ index from all indices at that level │ → overflow without normalization      │
├──────────────────────────────────────┼───────────────────────────────────────┤
│ left child = 2*i+1 (before norm)     │ Standard 0-indexed binary tree index  │
│ → normalized: 2*(i-offset)           │ mapping                               │
├──────────────────────────────────────┼───────────────────────────────────────┤
│ Width = last - first + 1             │ Includes both endpoints and all null  │
│                                      │ nodes between them                    │
└──────────────────────────────────────┴───────────────────────────────────────┘
```

## Pseudocode
```
queue = [(root, 0)]
maxWidth = 0
while queue not empty:
    levelSize = len(queue)
    firstIndex = queue.front().index
    for i in 0..levelSize-1:
        (node, idx) = queue.dequeue()
        normalizedIdx = idx - firstIndex     # prevent overflow
        if i == levelSize-1:
            maxWidth = max(maxWidth, normalizedIdx + 1)
        if node.left: queue.enqueue((node.left, 2*normalizedIdx))
        if node.right: queue.enqueue((node.right, 2*normalizedIdx+1))
return maxWidth
```

## Complexity
- Time: O(n) — visit each node once
- Space: O(n) — BFS queue

## Watch Out For
- Normalize at each level — Python ints won't overflow, but un-normalized indices reach 2^depth and get slow (in Java even `long` overflows)
- Width includes null gaps between leftmost and rightmost nodes
- Track first index of each level BEFORE the inner loop

## Dry Run
```
    1(idx=0)
   / \
  3   2
(1)   (2)

Level 0: first=0, last=0, width=1
Level 1: first=1, normalize: 3→0, 2→1; last=1, width=2 ✓
maxWidth = 2
```

## Boilerplate Template
```python
from collections import deque


class Solution:
    def widthOfBinaryTree(self, root: TreeNode | None) -> int:
        max_width = 0
        queue = deque([(root, 0)])  # (node, position index)

        while queue:
            size = len(queue)
            first_idx = queue[0][1]
            last_idx = 0

            for i in range(size):
                node, idx = queue.popleft()
                idx -= first_idx  # normalize — keeps numbers small (Python won't overflow, but stay fast)
                if i == size - 1:
                    last_idx = idx

                if node.left:
                    queue.append((node.left, 2 * idx))
                if node.right:
                    queue.append((node.right, 2 * idx + 1))
            max_width = max(max_width, last_idx + 1)
        return max_width
```
