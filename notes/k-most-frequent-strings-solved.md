# Top K Frequent Words — Medium
Problem Link: https://leetcode.com/problems/top-k-frequent-words/
Solved Date: 2026-03-25
Pattern Tag: heap / frequency-map / custom-comparator / top-k

## SRS Tracking
- Stage: 4
- Review Date: 2026-04-07
- Last Rating: Strong
- Review Count: 4
- Graduated: No

---

# Real World Analogy
Like finding the k most popular songs on a playlist — count plays, keep a leaderboard of size k, and when two songs are tied, prefer alphabetical order.

## Core Insight
Build a frequency map. Use a min-heap of size k with a custom comparator: lower frequency gets polled first; on equal frequency, lexicographically larger gets polled first (so the heap retains the alphabetically smaller ones).

## Approach
Frequency map. Min-heap of `Item(word, freq)` whose `__lt__` orders by freq asc, then lex-DESC on ties. Push every word; when `len(heap) > k`, pop. Result = heap in reverse order.

## Mental Model
```
┌──────────────────────────────────────┬───────────────────────────────────────┐
│ Decision                             │ Why                                   │
├──────────────────────────────────────┼───────────────────────────────────────┤
│ Min-heap (not max-heap) of size k    │ Evict lowest-priority when > k;       │
│                                      │ keeps top k most frequent             │
├──────────────────────────────────────┼───────────────────────────────────────┤
│ On equal freq: poll lex-LARGER       │ We want to KEEP lex-smaller words;    │
│ (__lt__: self.word > other)          │ min-heap polls "smallest" first       │
├──────────────────────────────────────┼───────────────────────────────────────┤
│ Reverse heap to get result           │ Heap order is least-priority first;   │
│                                      │ result needs most-frequent first      │
└──────────────────────────────────────┴───────────────────────────────────────┘
```

## Pseudocode
```
freq = count each word
heap = min-heap of Item(word, freq), Item.__lt__:
    freq asc; on tie, lex-LARGER word is 'smaller' (evicted first)

for each word:
    heappush(heap, Item(word, freq[word]))
    if len(heap) > k: heappop(heap)

result = []
while heap: result.append(heappop(heap))
return result[::-1]   # popped worst-first → reverse
```

## Complexity
- Time: O(n log k) — n words, each heap op O(log k)
- Space: O(n + k) — frequency map + heap

## Watch Out For
- Tie-breaking: on same frequency, keep LOWER lexicographic word → poll HIGHER lex → comparator reverses string comparison
- Result must be reversed (heap gives ascending priority, result needs descending)

## Dry Run
`words = ["i","love","leetcode","i","love","coding"]`, k=2
```
freq: {i:2, love:2, leetcode:1, coding:1}
Heap (min by freq then rev-lex):
Add "i"→heap={i}, add "love"→heap={i,love}
heap size=k=2: don't evict
Add "leetcode"→heap size=3 → evict min: comparator picks "love" vs "leetcode" vs "i"
...eventually heap={i,love}
Reversed: ["i","love"] ✓
```

## Boilerplate Template
```python
import heapq
from collections import Counter


class Item:
    """Heap entry: 'smaller' = evicted first (lower freq; on tie, lex-larger word)."""
    def __init__(self, word: str, freq: int):
        self.word, self.freq = word, freq

    def __lt__(self, other: "Item") -> bool:
        if self.freq != other.freq:
            return self.freq < other.freq
        return self.word > other.word


class Solution:
    def topKFrequent(self, words: list[str], k: int) -> list[str]:
        freq = Counter(words)

        # min-heap of size k: pop lowest freq; on tie, pop lex-larger (keep lex-smaller)
        heap: list[Item] = []
        for w, f in freq.items():
            heapq.heappush(heap, Item(w, f))
            if len(heap) > k:
                heapq.heappop(heap)

        result = [heapq.heappop(heap).word for _ in range(len(heap))]
        return result[::-1]  # reverse: best first
        # simpler O(n log n): return sorted(freq, key=lambda w: (-freq[w], w))[:k]
```
