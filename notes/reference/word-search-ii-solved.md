# Word Search II — Hard
Problem Link: https://leetcode.com/problems/word-search-ii/description/
Solved Date: 2026-03-02
Pattern Tag: trie / dfs / backtracking / matrix
Review Date: 2026-03-09

## SRS Tracking
- Stage: 1
- Review Date: 2026-03-23
- Last Rating: —
- Review Count: 0
- Graduated: No

---

# Real World Analogy
—

## Core Insight
Build a Trie from all target words, then DFS from every board cell — the Trie guides which paths are worth exploring without checking every word independently.

## Approach
Insert all words into a Trie so prefix matching is O(1) per character. Run DFS from every cell on the board, walking the Trie simultaneously. When you reach a Trie node that marks a complete word, collect it and null it out to avoid duplicates.

## Mental Model
```
┌─────────────────────┬──────────────────────────────────────────────────────┐
│ Decision            │ Why                                                  │
├─────────────────────┼──────────────────────────────────────────────────────┤
│ Why Trie?           │ Checking all words per path = O(words × path length) │
│                     │ Trie lets us prune entire subtrees in one step       │
├─────────────────────┼──────────────────────────────────────────────────────┤
│ Why DFS from every  │ Any cell can be the start of a valid word            │
│ cell?               │                                                      │
├─────────────────────┼──────────────────────────────────────────────────────┤
│ Why mark '#'?       │ Prevents reusing the same cell within one word path  │
│                     │ Restored after backtracking for other word paths     │
├─────────────────────┼──────────────────────────────────────────────────────┤
│ Why node.word=null? │ Same word can be found via different paths;          │
│                     │ nulling prevents adding it twice to result           │
├─────────────────────┼──────────────────────────────────────────────────────┤
│ Why store word at   │ Avoids reconstructing the word character by          │
│ Trie leaf?          │ character during DFS — just grab it directly         │
└─────────────────────┴──────────────────────────────────────────────────────┘
```

## Pseudocode
```
build Trie from all words (store full word at end node)

for each cell (row, col) in board:
    dfs(board, row, col, trieRoot, result)

dfs(board, row, col, node, result):
    ch = board[row][col]
    if ch == '#' OR ch not in node.children → return

    board[row][col] = '#'          # mark visited
    node = node.children[ch]       # descend Trie

    if node.word is not None:
        result.append(node.word)
        node.word = None           # deduplicate

    for each of 4 directions:
        if in bounds → dfs(board, nr, nc, node, result)

    board[row][col] = ch           # restore (backtrack)
```

## Complexity
- Time: O(M · 4 · 3^(L-1)) where M = board cells, L = max word length. From each cell we branch into 4 directions initially, then 3 (can't go back where we came from). Trie pruning cuts dead branches early.
- Space: O(N) for the Trie where N = total characters across all words. O(L) recursion stack depth.

## Watch Out For
- Using `row`/`col` consistently — easy to mix up with short `r`/`c` aliases mid-function
- Forgetting to restore the board cell after DFS (breaks other word searches)
- Not nulling `node.word` → duplicate entries if same word reachable via multiple paths
- Off-by-one on boundary check: `nr >= board.length` and `nc >= board[0].length`

## Dry Run
```
Board:
┌───┬───┬───┬───┐
│ o │ a │ a │ n │  row 0
├───┼───┼───┼───┤
│ e │ t │ a │ e │  row 1
├───┼───┼───┼───┤
│ i │ h │ k │ r │  row 2
├───┼───┼───┼───┤
│ i │ f │ l │ v │  row 3
└───┴───┴───┴───┘

Words: ["eat", "oath"]
Trie built:
  root → e → a → t (word="eat")
       → o → a → t → h (word="oath")

--- Finding "eat" ---
Start DFS at (1,3) 'e':
  Trie: root has 'e' ✓ → mark '#', descend to node(e)
  Try (0,3) 'n': node(e) has no 'n' → return
  Try (1,2) 'a': node(e) has 'a' ✓ → mark '#', descend to node(a)
    Try (1,1) 't': node(a) has 't' ✓ → mark '#', descend to node(t)
      node(t).word = "eat" → add to result, None it
      No further Trie children → backtrack
    Restore (1,1) = 't'
    ... other directions pruned by Trie
  Restore (1,2) = 'a'
  Restore (1,3) = 'e'

--- Finding "oath" ---
Start DFS at (0,0) 'o':
  Trie: root has 'o' ✓ → mark '#', descend to node(o)
  Try (0,1) 'a': node(o) has 'a' ✓ → mark '#', descend to node(a)
    Try (1,1) 't': node(a) has 't' ✓ → mark '#', descend to node(t)
      Try (2,1) 'h': node(t) has 'h' ✓ → mark '#', descend to node(h)
        node(h).word = "oath" → add to result, None it
      Restore (2,1) = 'h'
    Restore (1,1) = 't'
  Restore (0,1) = 'a'
  Restore (0,0) = 'o'

Result: ["eat", "oath"] ✓
```

## Boilerplate Template
```python
class TrieNode:
    def __init__(self):
        self.children: dict[str, TrieNode] = {}
        self.word: str | None = None


class Solution:
    def findWords(self, board: list[list[str]], words: list[str]) -> list[str]:
        res: list[str] = []
        root = TrieNode()
        for word in words:
            self._build_trie(root, word)

        for row in range(len(board)):
            for col in range(len(board[0])):
                self._dfs(board, row, col, root, res)

        return res

    def _dfs(self, board: list[list[str]], row: int, col: int, node: TrieNode, res: list[str]) -> None:
        ch = board[row][col]
        if ch == "#" or ch not in node.children:
            return

        board[row][col] = "#"
        node = node.children[ch]

        if node.word is not None:
            res.append(node.word)
            node.word = None  # deduplicate

        for dr, dc in ((-1, 0), (1, 0), (0, -1), (0, 1)):
            nr, nc = row + dr, col + dc
            if 0 <= nr < len(board) and 0 <= nc < len(board[0]):
                self._dfs(board, nr, nc, node, res)

        board[row][col] = ch  # restore

    def _build_trie(self, root: TrieNode, word: str) -> None:
        node = root
        for c in word:
            node = node.children.setdefault(c, TrieNode())
        node.word = word
```
