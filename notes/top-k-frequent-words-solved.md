# Top K Frequent Words — Medium
Problem Link: https://leetcode.com/problems/top-k-frequent-words/
Solved Date: 2026-06-21
Pattern Tag: heap / top-k / custom-comparator

## SRS Tracking
- Stage: 4
- Review Date: 2026-07-17
- Last Rating: Strong
- Review Count: 1
- Graduated: No

---

# Real World Analogy
Like a talent show keeping the best k performers — a bouncer at the door kicks out the weakest act whenever the room gets too full.

## Core Insight
A min-heap of size k keeps the top k candidates by always evicting the weakest one. The comparator must define "weakest" = lowest freq, then largest lex for ties.

## Approach
Build a frequency map. Push each word into a min-heap; evict (poll) when size > k. The comparator puts the least-wanted word at the top. Drain the heap into a list and reverse — heap drains ascending, output must be descending.

## Mental Model

╔══════════════════════════════════════════╦══════════════════════════════════════════════════════╗
║ Decision                                 ║ Why                                                  ║
╠══════════════════════════════════════════╬══════════════════════════════════════════════════════╣
║ Min-heap of size k                       ║ Evict worst; keep best k in O(n log k)               ║
║ Ascending freq in __lt__                 ║ Lowest freq = weakest = at heap top = evicted first  ║
║ self.word > other.word for equal freq    ║ See below — larger lex evicted first                 ║
║ Reverse after draining                   ║ Heap drains ascending; output must be descending     ║
╚══════════════════════════════════════════╩══════════════════════════════════════════════════════╝

**Why `self.word > other.word` and not `self.word < other.word` (inside `__lt__`):**

`__lt__` returning True → self is "smallest" → self gets evicted first.
We want the larger lex word evicted. So `__lt__` must return True when self's word is lex-LARGER.

```
self="love", other="i"  →  "love" > "i" = True   →  "love" evicted ✓
self="i", other="love"  →  "i" > "love" = False  →  "i" stays      ✓
```

Flip to `self.word < other.word` → "i" evicted, "love" stays → wrong.
Rule: **`__lt__` True → self evicted. Want larger lex evicted → `return self.word > other.word`.**
Shortcut: with a full heap of `(-freq, word)` tuples, plain tuple order already does both rules — no `__lt__` needed.

## Pseudocode
```
freq = frequency map of words

min_heap = heapq list of Pair objects ordered by Pair.__lt__:
    sort by freq ascending
    for equal freq: larger lex word is "smaller" (evicted first)

for each (word, count) in freq:
    push to heap
    if size > k: poll (evict weakest)

drain heap into list
reverse list
return list
```

## Complexity

### Time: O(n log k)

╔═══════════════════════╦════════════════╦══════════════════════════════════════════════╗
║ Component             ║ Cost           ║ Why                                          ║
╠═══════════════════════╬════════════════╬══════════════════════════════════════════════╣
║ Build freq map        ║ O(n)           ║ One pass over words                          ║
║ Heap inserts          ║ O(n log k)     ║ n inserts, heap size capped at k             ║
║ Drain + reverse       ║ O(k log k)     ║ k polls                                      ║
║ Total                 ║ O(n log k)     ║ Dominates                                    ║
╚═══════════════════════╩════════════════╩══════════════════════════════════════════════╝

### Space: O(n + k)

╔══════════════════╦══════════╦══════════════════════════════════════════════╗
║ Structure        ║ Size     ║ Why                                          ║
╠══════════════════╬══════════╬══════════════════════════════════════════════╣
║ freq map         ║ O(n)     ║ At most n unique words                       ║
║ heap             ║ O(k)     ║ Capped at k elements                         ║
╚══════════════════╩══════════╩══════════════════════════════════════════════╝

## Watch Out For
- **Drain order is inverted** — min-heap polls ascending (worst first); reverse before returning
- `__lt__` for equal freq: `self.word > other.word` → larger lex word is "smaller" → evicted first
- Evict with `if len(heap) > k: heapq.heappop(heap)` — pop AFTER pushing, not before

## Dry Run
`words = ["the","day","is","sunny","the","the","the","sunny","is","is"], k = 4`
```
freq = {the:4, is:3, sunny:2, day:1}

heap after all inserts (size ≤ 4, no eviction):
  top → day(1), sunny(2), is(3), the(4)

drain: ["day","sunny","is","the"]
reverse: ["the","is","sunny","day"] ✓
```

## My Solution
```python
import heapq
from collections import Counter
from dataclasses import dataclass


@dataclass
class Pair:
    word: str
    freq: int

    def __lt__(self, other: "Pair") -> bool:  # "smaller" = popped first from the min-heap
        if self.freq != other.freq:
            return self.freq < other.freq
        return self.word > other.word         # lex-larger word is evicted first


class Solution:
    def topKFrequent(self, words: list[str], k: int) -> list[str]:
        word_map = Counter(words)

        min_heap: list[Pair] = []
        for word, freq in word_map.items():
            heapq.heappush(min_heap, Pair(word, freq))
            if len(min_heap) > k:
                heapq.heappop(min_heap)

        res = [heapq.heappop(min_heap).word for _ in range(len(min_heap))]
        res.reverse()
        return res
```

## Boilerplate Template
```python
import heapq
from collections import Counter


class Solution:
    def topKFrequent(self, words: list[str], k: int) -> list[str]:
        freq = Counter(words)

        # Max-heap via tuples: (-freq, word) → highest freq first, then lex-smallest word.
        # No custom comparator needed — tuple ordering does both rules.
        heap = [(-f, w) for w, f in freq.items()]
        heapq.heapify(heap)                                   # O(n)
        return [heapq.heappop(heap)[1] for _ in range(k)]     # O(k log n)
```
