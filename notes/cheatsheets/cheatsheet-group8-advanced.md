# Group 8 — Advanced Structures
# Patterns: Trie · Heap Design · Segment Tree (future)
# Prerequisite: Group 1 (HashMap), Group 2 (Heap/Queue), Group 3 (Tree DFS)
# Daily read: open when working on Trie or design problems (3 min)

---

## PREREQUISITE CHAIN
```
Tree DFS (Group 3) + HashMap (Group 1)
    │
    └──► Trie (prefix tree — 26-ary tree of characters)
              │
              └──► Trie + DFS backtracking (Word Search II)

Heap (Group 2)
    │
    └──► Heap Design (Min Heap from scratch — sift-up / sift-down)

(future) Segment Tree — range queries with updates
```

---

## ── TRIE ────────────────────────────────────────────────────────────────────
# Real world: phone autocomplete — each character is a branch, words end with a flag.

```python
class TrieNode:
    __slots__ = ("children", "is_end")

    def __init__(self):
        self.children: dict[str, TrieNode] = {}      # dict instead of [None] * 26 — idiomatic in Python
        self.is_end = False


class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word: str) -> None:
        node = self.root
        for c in word:
            node = node.children.setdefault(c, TrieNode())
        node.is_end = True

    def _walk(self, s: str) -> TrieNode | None:
        node = self.root
        for c in s:
            if c not in node.children:
                return None
            node = node.children[c]
        return node

    def search(self, word: str) -> bool:
        node = self._walk(word)
        return node is not None and node.is_end      # must be end of a word

    def startsWith(self, prefix: str) -> bool:
        return self._walk(prefix) is not None        # just needs to exist, no is_end check
```

⚠️ Watch out: `search` checks `node.is_end`. `startsWith` does NOT. Mixing these up is the most common Trie bug under pressure.

---

## ── TRIE WITH WILDCARD (DFS) ────────────────────────────────────────────────
# Use when: search with '.' wildcard that matches any character.

```python
def search_with_wildcard(word: str, idx: int, node: TrieNode) -> bool:
    if idx == len(word):
        return node.is_end
    c = word[idx]
    if c == ".":
        return any(search_with_wildcard(word, idx + 1, child)
                   for child in node.children.values())
    nxt = node.children.get(c)
    return nxt is not None and search_with_wildcard(word, idx + 1, nxt)
```

---

## ── HEAP DESIGN (from scratch) ──────────────────────────────────────────────
# Real world: a self-organizing pile — the smallest always floats to the top.

```python
class MinHeap:
    """0-indexed: parent = (i - 1) // 2, children = 2i + 1, 2i + 2."""

    def __init__(self, arr: list[int] | None = None):
        self.heap: list[int] = []
        if arr:
            self.build_heap(arr)

    def insert(self, val: int) -> None:
        self.heap.append(val)
        self._sift_up(len(self.heap) - 1)

    def poll(self) -> int:
        h = self.heap
        h[0], h[-1] = h[-1], h[0]                    # move last to root
        smallest = h.pop()
        if h:
            self._sift_down(0)
        return smallest

    def peek(self) -> int:
        return self.heap[0]

    # Build heap from array — O(n) using sift-down from last parent
    def build_heap(self, arr: list[int]) -> None:
        self.heap = arr[:]
        for i in range(len(self.heap) // 2 - 1, -1, -1):  # start from last parent
            self._sift_down(i)

    def _sift_up(self, i: int) -> None:
        h = self.heap
        while i > 0 and h[i] < h[(i - 1) // 2]:
            parent = (i - 1) // 2
            h[i], h[parent] = h[parent], h[i]
            i = parent

    def _sift_down(self, i: int) -> None:
        h, n = self.heap, len(self.heap)
        while 2 * i + 1 < n:
            child = 2 * i + 1                        # left child
            if child + 1 < n and h[child + 1] < h[child]:
                child += 1                           # pick smaller child
            if h[i] <= h[child]:
                break
            h[i], h[child] = h[child], h[i]
            i = child
```

⚠️ Watch out: `build_heap` starts sift-down from `n // 2 - 1` (last parent, 0-indexed), NOT from the last element. Going bottom-up with sift-down is O(n). Going top-down with sift-up is O(n log n).
⚠️ 0-indexed vs 1-indexed formulas: pick one and stick to it. 0-indexed: parent `(i-1)//2`, kids `2i+1`/`2i+2`.

---

## Common Mistakes — Group 8
# (from the original author's history — add your own as reviews surface them)
- **Trie search vs startsWith**: checking `is_end` in startsWith (should NOT be there)
- **Wildcard search**: returning True immediately instead of checking all children when `c == '.'`
- **Heap build_heap**: starting sift-down from last element instead of last parent
- **Trie insert**: forgetting `node.is_end = True` at the end — word never found

---

## Reference Card Examples (notes/reference/)
- Trie: `reference/implement-trie-solved.md`
- Trie + wildcard: `reference/design-add-search-words-solved.md`
- Trie + backtracking: `reference/word-search-ii-solved.md`
- Heap design: `reference/min-heap-construction-solved.md`
