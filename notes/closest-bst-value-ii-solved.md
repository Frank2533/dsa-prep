# Closest Binary Search Tree Value II — Hard
Problem Link: https://leetcode.com/problems/closest-binary-search-tree-value-ii/
Solved Date: 2026-03-25
Pattern Tag: bst / inorder / two-deque / sliding-window-on-sorted

## SRS Tracking
- Stage: 3
- Review Date: 2026-03-31
- Last Rating: Okay
- Review Count: 2
- Graduated: No

---

# Real World Analogy
Like reading a sorted number line and keeping a sliding window of k numbers closest to a target — each new number you see, decide if it's closer than the farthest number currently in your window.

## Core Insight
BST inorder gives sorted values. Maintain a deque of size k. For each new value in inorder: if deque has k elements, compare which end is farther from target — remove the farther one, add new value.

## Approach
Inorder traversal (iterative or recursive). Maintain a `deque` of size k. For each `val`: if `len(window) == k`, compare `|val - target|` vs `|window[0] - target|`. If new val is closer, remove front; else stop (sorted order means remaining vals are even farther). Add val if deque not full.

## Mental Model
```
┌──────────────────────────────────────┬───────────────────────────────────────┐
│ Decision                             │ Why                                   │
├──────────────────────────────────────┼───────────────────────────────────────┤
│ Compare new val with FRONT of deque  │ Inorder is sorted; deque is a window  │
│                                      │ of consecutive values. Front is       │
│                                      │ always farthest-left (oldest/smallest)│
├──────────────────────────────────────┼───────────────────────────────────────┤
│ Stop adding when new val is farther  │ Sorted order: if current val is       │
│ than front                           │ farther than front, all future vals   │
│                                      │ will be even farther (early exit)     │
├──────────────────────────────────────┼───────────────────────────────────────┤
│ Use deque (not just a list)          │ O(1) removal from front when window   │
│                                      │ slides                                │
└──────────────────────────────────────┴───────────────────────────────────────┘
```

## Pseudocode
```
window = deque()

inorder(node):
    if node is None: return
    inorder(node.left)
    if len(deque) == k:
        if |node.val - target| >= |deque.front - target|:
            return  # early exit — getting farther
        deque.pollFirst()
    deque.addLast(node.val)
    inorder(node.right)

return list(deque)
```

## Complexity
- Time: O(n) — full inorder in worst case, but O(k + log n) in average for balanced BST
- Space: O(k + h) — deque + recursion stack

## Watch Out For
- Early exit when new value is farther than deque front — crucial for efficiency
- Use `>=` not `>` for distance comparison to handle equal distances
- Return the deque as a List

## Dry Run
```
BST:    4
       / \
      2   5
     / \
    1   3
target=3.714286, k=2

Inorder: 1,2,3,4,5
1: deque=[1]
2: deque=[1,2]
3: |3-3.71|=0.71 < |1-3.71|=2.71 → remove 1, deque=[2,3]
4: |4-3.71|=0.29 < |2-3.71|=1.71 → remove 2, deque=[3,4]
5: |5-3.71|=1.29 >= |3-3.71|=0.71 → early exit
Result: [3,4] ✓
```

## Boilerplate Template
```python
from collections import deque


class Solution:
    def closestKValues(self, root: TreeNode | None, target: float, k: int) -> list[int]:
        window: deque[int] = deque()

        def inorder(node: TreeNode | None) -> None:
            if not node:
                return
            inorder(node.left)
            if len(window) == k:
                # if new value is not closer than the front, we're done
                if abs(node.val - target) >= abs(window[0] - target):
                    return
                window.popleft()
            window.append(node.val)
            inorder(node.right)

        inorder(root)
        return list(window)
```
