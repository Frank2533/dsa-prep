# Group 3 — Trees
# Patterns: Tree DFS · Post-order · Global Variable · Tree BFS · BST · Construct Trees
# Prerequisite: Group 2 (Stack for iterative DFS, Queue for BFS)
# Daily read: open this when working on any tree pattern (3 min)

---

## PREREQUISITE CHAIN
```
DFS recursive (Group 1 concept)
    │
    ├──► Tree DFS (pre/in/post order)
    │       │
    │       ├──► Post-order with global max (diameter, max path sum)
    │       ├──► DFS with bounds (validate BST)
    │       └──► DFS with return value (balanced tree, LCA)
    │
    └──► Tree BFS (level order) ← uses Queue from Group 2
            │
            └──► Vertical order traversal (BFS + column dict, sorted keys)
```

---

## ── TREE DFS — RECURSIVE ────────────────────────────────────────────────────
# Real world: exploring a family tree — go as deep as possible before backtracking.

```python
# LeetCode node shape
class TreeNode:
    def __init__(self, val: int = 0, left: "TreeNode | None" = None, right: "TreeNode | None" = None):
        self.val, self.left, self.right = val, left, right

# Pre-order: root → left → right (good for copying/serializing)
def preorder(node: TreeNode | None) -> None:
    if not node:
        return
    process(node)
    preorder(node.left)
    preorder(node.right)

# In-order: left → root → right (gives sorted order for BST)
def inorder(node: TreeNode | None) -> None:
    if not node:
        return
    inorder(node.left)
    process(node)
    inorder(node.right)

# Post-order: left → right → root (good for bottom-up info — height, size)
def postorder(node: TreeNode | None) -> None:
    if not node:
        return
    postorder(node.left)
    postorder(node.right)
    process(node)

# DFS returning a value (height pattern)
def height(node: TreeNode | None) -> int:
    if not node:
        return 0
    return 1 + max(height(node.left), height(node.right))
```

⚠️ Watch out: always handle `if not node` as the FIRST line. Don't check `node.left is None` before recursing — let the recursive call handle None.
⚠️ Recursion limit is ~1000 by default — for a degenerate (linked-list-shaped) tree of 10⁴+ nodes, use `sys.setrecursionlimit(10**5)` or go iterative.

---

## ── POST-ORDER WITH GLOBAL VARIABLE ────────────────────────────────────────
# Use when: the answer combines info from both subtrees (diameter, max path sum, LCA).
# The trick: return something useful to the parent, track global answer separately.

```python
# Diameter of Binary Tree
def diameterOfBinaryTree(self, root: TreeNode | None) -> int:
    max_diameter = 0                                     # "global" — updated at each node

    def depth(node: TreeNode | None) -> int:
        nonlocal max_diameter                            # REQUIRED to reassign outer var
        if not node:
            return 0
        left, right = depth(node.left), depth(node.right)
        max_diameter = max(max_diameter, left + right)   # path through this node
        return 1 + max(left, right)                      # return height to parent

    depth(root)
    return max_diameter

# Binary Tree Maximum Path Sum
def maxPathSum(self, root: TreeNode | None) -> int:
    max_sum = -math.inf

    def max_gain(node: TreeNode | None) -> int:
        nonlocal max_sum
        if not node:
            return 0
        left = max(0, max_gain(node.left))               # ignore negative branches
        right = max(0, max_gain(node.right))
        max_sum = max(max_sum, node.val + left + right)  # path through this node
        return node.val + max(left, right)               # return best single path

    max_gain(root)
    return max_sum
```

⚠️ Watch out: the global variable tracks the answer; the return value serves the parent. These are two different things — mixing them up is the most common mistake on path sum problems.
⚠️ Forgetting `nonlocal` → `UnboundLocalError`. Alternatives: `self.ans` or a 1-element list `best = [0]`.

---

## ── DFS WITH SENTINEL (-1 pattern) ─────────────────────────────────────────
# Use when: invalid subtree needs to short-circuit the entire recursion.

```python
# Balanced Binary Tree
def check_height(node: TreeNode | None) -> int:
    if not node:
        return 0
    left = check_height(node.left)
    if left == -1:
        return -1                                        # short-circuit
    right = check_height(node.right)
    if right == -1:
        return -1                                        # short-circuit
    if abs(left - right) > 1:
        return -1                                        # this node unbalanced
    return 1 + max(left, right)
# call: check_height(root) != -1
```

⚠️ Watch out: check for -1 sentinel IMMEDIATELY after each recursive call. Don't let it propagate through more computation.

---

## ── BST PATTERNS ────────────────────────────────────────────────────────────
# Real world: a phonebook sorted by name — left is smaller, right is larger at every step.

```python
# Validate BST — pass bounds down, not just compare with parent
def is_valid(node: TreeNode | None, lo: float, hi: float) -> bool:
    if not node:
        return True
    if not (lo < node.val < hi):
        return False
    return is_valid(node.left, lo, node.val) and is_valid(node.right, node.val, hi)
# call: is_valid(root, -math.inf, math.inf)

# Iterative in-order (Kth smallest)
stack: list[TreeNode] = []
count, curr = 0, root
while curr or stack:
    while curr:
        stack.append(curr)
        curr = curr.left
    curr = stack.pop()
    count += 1
    if count == k:
        return curr.val
    curr = curr.right

# BST search
def search(root: TreeNode | None, val: int) -> TreeNode | None:
    if not root or root.val == val:
        return root
    return search(root.left, val) if val < root.val else search(root.right, val)
```

⚠️ Watch out: start bounds at `-math.inf` / `math.inf`, NOT at a min/max node value — a node holding the extreme value would wrongly fail. (Python ints don't overflow, so no Long-style trick needed.)

---

## ── TREE BFS — LEVEL ORDER ──────────────────────────────────────────────────
# Real world: reading a pyramid row by row from top to bottom.

```python
from collections import deque

if not root:
    return []
queue = deque([root])
result: list[list[int]] = []
while queue:
    level = []
    for _ in range(len(queue)):                          # snapshot before inner loop
        node = queue.popleft()
        level.append(node.val)
        if node.left:
            queue.append(node.left)
        if node.right:
            queue.append(node.right)
    result.append(level)

# Right side view — take level[-1] of each level
# OR reverse pre-order DFS: root → right → left, first node at each depth
```

---

## ── CONSTRUCT TREE FROM TRAVERSALS ─────────────────────────────────────────
# Key insight: pre-order first element = root. In-order root position splits left/right.

```python
def buildTree(self, preorder: list[int], inorder: list[int]) -> TreeNode | None:
    inorder_index = {val: i for i, val in enumerate(inorder)}

    def build(pre_start: int, pre_end: int, in_start: int, in_end: int) -> TreeNode | None:
        if pre_start > pre_end:
            return None
        root_val = preorder[pre_start]
        root = TreeNode(root_val)
        mid = inorder_index[root_val]
        left_size = mid - in_start
        root.left = build(pre_start + 1, pre_start + left_size, in_start, mid - 1)
        root.right = build(pre_start + left_size + 1, pre_end, mid + 1, in_end)
        return root

    n = len(preorder)
    return build(0, n - 1, 0, n - 1)
```

⚠️ Watch out: `left_size = mid - in_start` (distance from left boundary to root in inorder). Use this to correctly split the preorder range.
⚠️ Don't slice (`preorder[1:mid+1]`) in the recursion — each slice copies, turning O(n) into O(n²). Pass indices.

---

## ── LCA — LOWEST COMMON ANCESTOR ───────────────────────────────────────────
# Real world: finding the closest common ancestor of two people in a family tree.

```python
def lca(root: TreeNode | None, p: TreeNode, q: TreeNode) -> TreeNode | None:
    if not root or root is p or root is q:
        return root
    left = lca(root.left, p, q)
    right = lca(root.right, p, q)
    if left and right:
        return root                                      # split here → root is LCA
    return left or right                                 # both on one side
```

⚠️ Watch out: if both left and right are non-None, the current root IS the LCA. Don't recurse further.

---

## Common Mistakes — Group 3
# (from the original author's history — add your own as reviews surface them)
- **Global variable**: updating it in the return value instead of separately (and forgetting `nonlocal`)
- **BST validation**: seeding bounds with node values instead of ±infinity — fails on extreme values
- **Sentinel pattern**: not checking -1 immediately after recursive call
- **Level-order**: not snapshotting `len(queue)` before the inner loop — corrupts level boundary
- **LCA**: not handling the case where left AND right are both non-None

---

## Reference Card Examples (notes/reference/)
- Post-order global: `reference/diameter-binary-tree-solved.md` · `reference/binary-tree-maximum-path-sum-solved.md`
- BST: `reference/validate-bst-solved.md` · `reference/kth-smallest-bst-solved.md`
- Tree BFS: `reference/maximum-width-binary-tree-solved.md` · `reference/vertical-order-traversal-solved.md`
- Construct: `reference/construct-binary-tree-preorder-inorder-solved.md`
- LCA: `reference/lowest-common-ancestor-binary-tree-solved.md`
- Serialize: `reference/serialize-deserialize-binary-tree-solved.md`
