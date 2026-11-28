# Binary Tree Right Side View — Medium
Problem Link: https://leetcode.com/problems/binary-tree-right-side-view/description/
Solved Date: 2026-03-11
Pattern Tag: bfs / level-order / dfs / reverse-preorder / right-side-view
Review Date: 2026-03-18

## SRS Tracking
- Stage: 5
- Review Date: 2026-04-22
- Last Rating: —
- Review Count: 0
- Graduated: No

## Real World Analogy
Standing to the right of a building and looking at each floor — you only see
the rightmost room on each floor, even if the right wing is shorter than the left.

## Core Insight
At every level of the tree, only the rightmost node is visible — either capture
it last in BFS, or visit right-before-left in DFS and take the first node seen
at each new depth.

## Approach
**BFS:** Level-order traversal; snapshot `len(queue)` before processing each
level, then record the last node polled in that batch.

**DFS (Reverse Pre-order):** Recurse right-first. The first time `level == len(res)`,
you're seeing a new depth for the first time — and since right was visited first,
it's always the rightmost node.

## Mental Model
┌─────────────────────────┬─────────────────────────────────────────────┐
│ Decision                │ Why                                         │
├─────────────────────────┼─────────────────────────────────────────────┤
│ BFS: snapshot levelSize │ queue grows as children are added; must     │
│ before the for-loop     │ freeze the count before processing begins   │
├─────────────────────────┼─────────────────────────────────────────────┤
│ BFS: check i==levelSize-│ Last node polled in the level = rightmost   │
│ 1 to add to result      │ visible node from the right side            │
├─────────────────────────┼─────────────────────────────────────────────┤
│ DFS: visit right child  │ Right-first guarantees that at any new      │
│ before left child       │ depth, the first node seen is rightmost     │
├─────────────────────────┼─────────────────────────────────────────────┤
│ DFS: level == len(res)  │ len(res) == number of levels seen so far;   │
│ as the "first visit"    │ equality means this depth is brand new      │
└─────────────────────────┴─────────────────────────────────────────────┘

## Pseudocode
### BFS
```
queue = [root]
while queue not empty:
  levelSize = len(queue)
  for i in 0..levelSize:
    node = queue.popleft()
    add node.left, node.right if not None
    if i == levelSize - 1: res.append(node.val)
```

### DFS (Reverse Pre-order)
```
dfs(node, level):
  if node is None: return
  if level == len(res): res.append(node.val)  # first visit at this depth
  dfs(node.right, level + 1)
  dfs(node.left,  level + 1)
```

## Complexity
- Time: O(n) — every node visited exactly once in both approaches
- Space: O(n) — BFS queue holds up to n/2 nodes (last level); DFS stack is O(h) ≤ O(n)

## Watch Out For
- BFS: snapshot `len(queue)` BEFORE the for-loop (`for _ in range(len(queue))` does it for you), not inside it
- DFS: recurse right BEFORE left — reversing this gives left-side view
- Both: single-node tree and null root are handled naturally

## Dry Run
Tree:
        1
       / \
      2   3
       \   \
        5   4

**BFS:**
Level 0: poll 1 → add 2, 3 → last = 1 ✓
Level 1: poll 2, 3 → add 5, 4 → last = 3 ✓
Level 2: poll 5, 4 → last = 4 ✓
Result: [1, 3, 4]

**DFS (right-first):**
visit(1, 0) → res=[1]
  visit(3, 1) → res=[1,3]
    visit(4, 2) → res=[1,3,4]
    visit(null, 3) → return
  visit(2, 1) → level 1 already seen, skip
    visit(null, 2) → return
    visit(5, 2) → level 2 already seen, skip
Result: [1, 3, 4]

## Boilerplate Template
```python
# BFS Level-Order Template
def level_order_result(self, root: TreeNode | None) -> list[int]:
    res: list[int] = []
    if not root:
        return res
    queue = deque([root])
    while queue:
        level_size = len(queue)                 # snapshot BEFORE the loop
        for i in range(level_size):
            node = queue.popleft()
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
            if i == level_size - 1:
                res.append(node.val)            # ← swap condition for your goal
    return res


# DFS Right-First Template
def dfs_right_first(self, root: TreeNode | None) -> list[int]:
    res: list[int] = []

    def dfs(node: TreeNode | None, level: int) -> None:
        if not node:
            return
        if level == len(res):
            res.append(node.val)                # first visit at this depth
        dfs(node.right, level + 1)              # right before left
        dfs(node.left, level + 1)

    dfs(root, 0)
    return res
```
