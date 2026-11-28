# Word Ladder — Medium
Problem Link: [LeetCode](https://leetcode.com/problems/word-ladder/description/)
Solved Date: 2026-02-27
Pattern Tag: bfs / shortest-path / graph-implicit
Review Date: 2026-03-21

## SRS Tracking
- Stage: 3
- Review Date: 2026-04-02
- Last Rating: Okay
- Review Count: 3
- Graduated: No

---

# Real World Analogy
—

## Core Insight
Treat each word as a graph node and a single-letter change as an edge — shortest transformation sequence = shortest path via BFS.

## Approach
Add beginWord to a queue and explore level by level. For each word, try replacing every character with 'a'-'z' to generate valid neighbors from the dictionary. The moment we generate endWord, we return the current level. Remove words from the dictionary as they're visited to avoid revisiting.

## Pseudocode
```
if endWord not in wordList → return 0
add beginWord to queue, mark visited
level = 1

while queue not empty:
    level++
    for each word in current level:
        for each position in word:
            for ch = 'a' to 'z':
                generate neighbor
                if neighbor == endWord → return level
                if neighbor in dict and not visited:
                    add to queue, mark visited, remove from dict

return 0
```

## Flowchart
```mermaid
flowchart TD
    A[Start] --> B{endWord in wordList?}
    B -- No --> C[Return 0]
    B -- Yes --> D[Add beginWord to queue\nmark visited, level = 1]
    D --> E{Queue empty?}
    E -- Yes --> F[Return 0]
    E -- No --> G[level++\nsnapshot current level size]
    G --> H[Poll word from queue]
    H --> I[Try every position × every a-z]
    I --> J{neighbor == endWord?}
    J -- Yes --> K[Return level ✓]
    J -- No --> L{In dict and not visited?}
    L -- Yes --> M[Enqueue, mark visited\nremove from dict]
    M --> I
    L -- No --> N{More words in this level?}
    N -- Yes --> H
    N -- No --> E
```

## Boilerplate Template
```python
def ladderLength(self, beginWord: str, endWord: str, wordList: list[str]) -> int:
    word_set = set(wordList)
    visited: set[str] = set()

    if endWord not in word_set:
        return 0

    queue = deque([beginWord])
    visited.add(beginWord)  # guard against beginWord being in wordList
    level = 1

    while queue:
        level += 1
        for _ in range(len(queue)):
            curr = queue.popleft()
            for pos in range(len(curr)):
                for ch in "abcdefghijklmnopqrstuvwxyz":
                    nbr = curr[:pos] + ch + curr[pos + 1:]  # strings are immutable — build a new one
                    if nbr in word_set:
                        if nbr == endWord:
                            return level
                        if nbr not in visited:
                            visited.add(nbr)
                            queue.append(nbr)
                            word_set.discard(nbr)
    return 0
```

## Complexity
- Time: O(N × M²) — N words, each generating 26×M neighbors, each costing O(M) string creation
- Space: O(N × M) — dict, visited, and queue each store up to N words of length M

## Watch Out For
- `beginWord` must be added to `visited` at start — if it's in wordList, neighbor generation can re-enqueue it
- `dict.remove()` alone prevents cycles for all other words (visited is redundant but harmless)
- Don't check `curr == endWord` on dequeue — endWord is never enqueued, we return the moment it's generated as a neighbor

## Complete Code
```python
from collections import deque
from string import ascii_lowercase


class Solution:
    def ladderLength(self, beginWord: str, endWord: str, wordList: list[str]) -> int:
        word_set = set(wordList)
        visited: set[str] = set()

        if endWord not in word_set:
            return 0

        queue = deque([beginWord])
        visited.add(beginWord)  # guard: beginWord may exist in wordList

        level = 1

        while queue:
            level += 1

            for _ in range(len(queue)):
                curr = queue.popleft()

                for pos in range(len(curr)):
                    for ch in ascii_lowercase:
                        nbr = curr[:pos] + ch + curr[pos + 1:]

                        if nbr in word_set:
                            if nbr == endWord:
                                return level
                            if nbr not in visited:
                                visited.add(nbr)
                                queue.append(nbr)
                                word_set.discard(nbr)

        return 0
```

## Dry Run
```
beginWord = "hit", endWord = "cog"
wordList  = ["hot","dot","dog","lot","log","cog"]

Level 1: queue = [hit]
Level 2: process hit → generate hot → queue = [hot]
Level 3: process hot → generate dot, lot → queue = [dot, lot]
Level 4: process dot → generate dog
         process lot → generate log → queue = [dog, log]
Level 5: process dog → generate cog → cog == endWord → return 5 ✓
```

## Mental Model — Key decisions explained

```
┌─────────────────────────────────────┬─────────────────────────────────────────────────────────────┐
│ Decision                            │ Why                                                         │
├─────────────────────────────────────┼─────────────────────────────────────────────────────────────┤
│ Why level-order BFS?                │ We want shortest path — level = transformation count        │
│ Why remove from dict on visit?      │ Prevents revisiting the same word via a different path      │
│ Why check endWord as neighbor?      │ endWord is never enqueued — return the moment it's generated│
│ Why not DFS?                        │ DFS finds A path, not the SHORTEST path                     │
│ Why visited set + dict.remove()?    │ visited guards beginWord; dict.remove guards everything else│
└─────────────────────────────────────┴─────────────────────────────────────────────────────────────┘
```

