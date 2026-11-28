# Lowest Common Ancestor of a Binary Tree — Medium
Problem Link: [LeetCode](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/description/)
Solved Date: 2026-02-28
Pattern Tag: binary-tree / recursion / postorder / lca
Review Date: 2026-03-24

## SRS Tracking
- Stage: 6
- Review Date: 2026-08-08
- Last Rating: Strong
- Review Count: 2
- Graduated: Yes

---

# Real World Analogy
—

## Core Insight
If you find p or q, return it immediately — if the other node is a descendant, the found node IS the LCA. If they're on opposite sides, the current node is the LCA.

## Approach
Recurse through the tree. Return a node the moment you find p or q. After recursing left and right, if both sides returned something, current node is the LCA. If only one side returned something, bubble it up — the answer lives in that subtree.

## Pseudocode
```
lca(node, p, q):
    if node is None → return None
    if node == p or node == q → return node

    left  = lca(node.left, p, q)
    right = lca(node.right, p, q)

    if left is not None and right is not None → return node  (p and q on opposite sides)
    return left or right               (one side has both)
```

## Boilerplate Template
```python
def lca(self, node: TreeNode | None, p: TreeNode, q: TreeNode) -> TreeNode | None:
    if not node:
        return None
    if node is p or node is q:
        return node

    left = self.lca(node.left, p, q)
    right = self.lca(node.right, p, q)

    if left and right:
        return node
    return left or right
```

## Complexity
- Time: O(N) — visit every node once in the worst case
- Space: O(H) — recursion stack depth, H = height of tree (O(log N) balanced, O(N) skewed)

## Watch Out For
- Missing null check inside the recursive helper — `node.left/right` can be null, must handle it
- p and q are guaranteed to exist in the tree — no need to validate
- A node can be a descendant of itself — returning p/q immediately handles this correctly

## Dry Run

**Tree:**
```
          3
        /   \
       5     1
      / \   / \
     6   2 0   8
        / \
       7   4
```

**Case 1: p=5, q=4 (one is ancestor of the other)**
```
lca(3) → lca(5) → finds p=5, returns 5 immediately (never searches under 5)
       → lca(1) → searches entire right subtree, returns None
left=5, right=None → return 5 ✓
```
4 is never explicitly found — but since 5 is returned and 4 lives under 5, 5 IS the LCA.

**Case 2: p=5, q=1 (on opposite sides)**
```
lca(3) → lca(5) → returns 5
       → lca(1) → returns 1
left=5, right=1 → both non-None → return 3 ✓
```

## Mental Model — Why return early when you find p or q?

```
┌────────────────────────────────────┬───────────────────────────────────────────────────────────────┐
│ Scenario                           │ What happens                                                  │
├────────────────────────────────────┼───────────────────────────────────────────────────────────────┤
│ Found p, q is below p              │ Return p immediately — p is already the LCA, no need to find q│
│ Found p, q is elsewhere            │ Bubble p up — other side will find q, parent becomes LCA      │
│ Both sides return non-null         │ Current node is the split point = LCA                         │
│ Only one side returns non-null     │ Both p and q live in that subtree, bubble the result up        │
└────────────────────────────────────┴───────────────────────────────────────────────────────────────┘
```

The recursion **trusts** that if the other side returns null, it found nothing — meaning both nodes are on the side that returned something.

