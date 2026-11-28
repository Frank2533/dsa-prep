# Vertical Order Traversal of Binary Tree — Hard
Problem Link: https://leetcode.com/problems/vertical-order-traversal-of-a-binary-tree/description/
Solved Date: 2026-03-04
Pattern Tag: bfs / level-order / column-tracking / treemap / vertical-traversal
Review Date: 2026-03-11

## SRS Tracking
- Stage: 3
- Review Date: 2026-04-08
- Last Rating: Okay
- Review Count: 3
- Graduated: No

## Real World Analogy
Imagine taking a photo of a tree and dropping vertical curtains between columns. All nodes behind the same curtain belong together, ordered top-to-bottom, left-to-right in value when tied.

## Core Insight
BFS gives you row order for free — you just need to track column IDs and sort ties within the same (row, col) by value.

## Approach
Run BFS level by level. For each level, group nodes by column into a local `defaultdict(list)` and sort values within each column bucket. After each level, merge into the global column map. Sorting the global column map's keys once at the end gives left-to-right column order.

## Mental Model
```
┌─────────────────────────────────────────────────────────────┐
│ Decision                  │ Why                             │
├───────────────────────────┼─────────────────────────────────┤
│ BFS (not DFS)             │ Gives row ordering for free     │
├───────────────────────────┼─────────────────────────────────┤
│ Local levelMap per level  │ Isolates same-position tie sort │
├───────────────────────────┼─────────────────────────────────┤
│ TreeMap for colMap        │ Auto column order (left→right)  │
├───────────────────────────┼─────────────────────────────────┤
│ Sort within level bucket  │ Same row+col → sort by value    │
├───────────────────────────┼─────────────────────────────────┤
│ Merge after each level    │ Preserves top-row-first order   │
└───────────────────────────┴─────────────────────────────────┘
```

## Pseudocode
```
colMap = TreeMap<col, List<Integer>>
queue = [(root, col=0)]

while queue not empty:
    levelMap = TreeMap<col, List<Integer>>
    process all nodes at this level:
        add node.val to levelMap[col]
        enqueue left child at (col-1), right at (col+1)

    for each col in levelMap:
        sort values
        colMap[col].addAll(values)

return colMap.values()
```

## Complexity
- Time: O(N log N)
- Space: O(N)

## Watch Out For
- `levelMap` must be **local** to each BFS iteration — shared state breaks tie-breaking
- Sort values **before** merging into colMap, not after
- Python has no TreeMap — use `defaultdict(list)` and `sorted(col_map)` once at the end (or track min/max col and walk the range)

## Dry Run
Tree: [3,9,20,null,null,15,7]

```
       3 (col=0)
      / \
     9   20 (col=-1, col=1)
        /  \
       15   7 (col=0, col=2)
```

Level 0: {0: [3]}
Level 1: {-1: [9], 1: [20]}
Level 2: {0: [15], 2: [7]}

colMap after merge:
-1 → [9]
 0 → [3, 15]   ← 15 comes after 3 because it's a lower row
 1 → [20]
 2 → [7]

Result: [[9],[3,15],[20],[7]] ✓

## Boilerplate Template
```python
# Vertical/Column-based BFS traversal template
col_map: dict[int, list[int]] = defaultdict(list)
queue = deque([(root, 0)])  # (node, col)

while queue:
    level_map: dict[int, list[int]] = defaultdict(list)

    for _ in range(len(queue)):
        node, col = queue.popleft()
        level_map[col].append(node.val)
        if node.left:
            queue.append((node.left, col - 1))
        if node.right:
            queue.append((node.right, col + 1))

    for col, vals in level_map.items():
        col_map[col].extend(sorted(vals))  # same row + same col → sort by value

return [col_map[c] for c in sorted(col_map)]  # no TreeMap — sort the keys once at the end
```
