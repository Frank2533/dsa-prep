# Design Add and Search Words Data Structure — Medium
Problem Link: https://leetcode.com/problems/design-add-and-search-words-data-structure/
Solved Date: 2026-03-25
Pattern Tag: trie / backtracking / wildcard / dfs

## SRS Tracking
- Stage: 3
- Review Date: 2026-03-31
- Last Rating: Okay
- Review Count: 2
- Graduated: No

---

# Real World Analogy
Like a wildcard password search — `'.'` matches any single character, so `".og"` would match "dog", "fog", "log". Try all possibilities at each dot using backtracking on the trie.

## Core Insight
Standard trie insert. Search with `'.'` wildcard: when `'.'` is encountered, try all 26 children recursively. If any branch returns true, the whole search succeeds.

## Approach
Trie with standard insert. Search is a DFS/recursive function taking `(node, word, index)`. For each character: if `'.'`, try all non-null children and OR the results. If regular char, look up `children[c-'a']` and recurse.

## Mental Model
```
┌──────────────────────────────────────┬───────────────────────────────────────┐
│ Decision                             │ Why                                   │
├──────────────────────────────────────┼───────────────────────────────────────┤
│ '.' → try all 26 children            │ Wildcard matches anything — must      │
│ (DFS backtracking)                   │ explore all possibilities             │
├──────────────────────────────────────┼───────────────────────────────────────┤
│ Regular char → single child branch   │ Deterministic navigation (no choice)  │
├──────────────────────────────────────┼───────────────────────────────────────┤
│ Return isEnd when index == length    │ Word fully consumed — check if valid  │
│                                      │ word ends here                        │
└──────────────────────────────────────┴───────────────────────────────────────┘
```

## Pseudocode
```
addWord(word): standard trie insert

search(word): return dfs(root, word, 0)

dfs(node, word, i):
    if i == word.length: return node.isEnd
    char c = word[i]
    if c == '.':
        for each child in node.children:
            if child is not None AND dfs(child, word, i+1): return True
        return False
    else:
        child = node.children[c-'a']
        if child is None: return False
        return dfs(child, word, i+1)
```

## Complexity
- Time: Insert O(m). Search O(26^m) worst case (all dots), but O(m) for no dots
- Space: O(n*m) trie + O(m) recursion stack

## Watch Out For
- For `'.'`, must check ALL children and return true if ANY succeeds
- Return false (not null) when no dot children match
- Base case: `i == word.length` → check `node.isEnd`

## Dry Run
```
addWord("bad"), addWord("dad"), addWord("mad")
search(".ad") → root, '.', try a→bad→ dfs(b,".ad",1)→dfs(a,".ad",2)→dfs(d,".ad",3)→isEnd=True ✓
search("b..") → root→b→a→d→isEnd=True ✓
search("pad") → root, p: no child 'p' → False ✓
```

## Boilerplate Template
```python
class TrieNode:
    def __init__(self):
        self.children: dict[str, TrieNode] = {}
        self.is_end = False


class WordDictionary:
    def __init__(self):
        self.root = TrieNode()

    def addWord(self, word: str) -> None:
        node = self.root
        for c in word:
            node = node.children.setdefault(c, TrieNode())
        node.is_end = True

    def search(self, word: str) -> bool:
        return self._dfs(self.root, word, 0)

    def _dfs(self, node: TrieNode, word: str, i: int) -> bool:
        if i == len(word):
            return node.is_end
        c = word[i]
        if c == ".":
            for child in node.children.values():
                if self._dfs(child, word, i + 1):
                    return True
            return False
        child = node.children.get(c)
        return child is not None and self._dfs(child, word, i + 1)
```
