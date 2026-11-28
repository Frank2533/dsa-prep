# Group 1 — Foundation
# Patterns: Array · HashMap (dict) · Two Pointer · Sliding Window · Intervals · TreeMap (sorted map) · Utilities
# Prerequisite: none — this is the base everything else builds on
# Daily read: open this when working on any Group 1 pattern (3 min)

---

## ── ARRAY ───────────────────────────────────────────────────────────────────
# Real world: numbered lockers in a row — instant access by position.

```python
arr.sort()                                               # ascending, in place
sorted(arr)                                              # new sorted list
arr.sort(key=lambda a: a[0])                             # 2D list by col 0
arr.sort(key=lambda a: (a[0], -a[1]))                    # multi-key: col 0 asc, col 1 desc
arr = [-1] * n                                           # fill entire array
arr[lo:hi] = [-1] * (hi - lo)                            # fill range [lo, hi)
copy = arr[:]                                            # shallow copy
deep_copy = [row[:] for row in grid]                     # 2D copy
grid = [[0] * cols for _ in range(rows)]                 # NEVER [[0] * cols] * rows

# Prefix sum — O(1) range queries after O(n) build
prefix = [0] * (n + 1)
for i in range(n):
    prefix[i + 1] = prefix[i] + nums[i]
range_sum = prefix[r + 1] - prefix[l]                    # sum of nums[l..r]
# or: from itertools import accumulate; prefix = [0, *accumulate(nums)]
```

⚠️ Watch out: prefix array is size n+1, not n. `prefix[i+1] = prefix[i] + nums[i]`. Range query is `prefix[r+1] - prefix[l]`.
⚠️ `[[0] * cols] * rows` creates `rows` references to the SAME list — mutating one row mutates all.

---

## ── HASHMAP ─────────────────────────────────────────────────────────────────
# Real world: a dictionary — look up any word instantly by its spelling.

```python
from collections import defaultdict, Counter

m: dict[int, int] = {}
m[key] = val
m[key]                                                   # KeyError if missing
m.get(key)                                               # None if missing
m.get(key, 0)                                            # safe default (does NOT store)
key in m
del m[key]                                               # or m.pop(key, None)
m[key] = m.get(key, 0) + 1                               # increment count cleanly
m.setdefault(key, []).append(x)                          # init if missing, then use

groups = defaultdict(list)                               # auto-init on first access
groups[key].append(x)

# Iterate entries
for k, v in m.items():
    ...

# Frequency map pattern
freq = Counter(s)                                        # freq['z'] == 0 if missing, no KeyError

# Complement lookup (two-sum pattern) — store value→index, check complement before insert
seen: dict[int, int] = {}
for i, x in enumerate(nums):
    if target - x in seen:
        return [i, seen[target - x]]
    seen[x] = i                                          # insert AFTER check

# Prefix sum + HashMap (subarray sum = k)
prefix_count = defaultdict(int)
prefix_count[0] = 1                                      # empty prefix
total = result = 0
for num in nums:
    total += num
    result += prefix_count[total - k]
    prefix_count[total] += 1
```

⚠️ Watch out: `m.get(key, [])` returns a throwaway list — appending to it does NOT store it. Use `setdefault` or `defaultdict(list)`.
⚠️ `defaultdict` / `Counter` lookups INSERT missing keys when read via `d[k]` on a defaultdict — use `k in d` for membership checks.
⚠️ Complement lookup: always check BEFORE inserting — prevents pairing element with itself.

---

## ── HASHSET ──────────────────────────────────────────────────────────────────
# Real world: a bouncer's list — O(1) "is this person on the list?" with no duplicates allowed.

```python
s: set[int] = set()                                      # NOT {} — that's an empty dict
s.add(n)
n in s                                                   # O(1)
s.discard(n)                                             # O(1), no error if missing (remove() raises)

# Intersection — set does dedup for free
return list(set(nums1) & set(nums2))

# Cycle detection — track visited states
seen = set()
while n not in seen:
    seen.add(n)
    n = next_state(n)                                    # compute next state
# n now in seen → cycle detected

# Sequence start — only count from smallest in chain (n-1 not in set)
num_set = set(nums)
best = 0
for n in num_set:                                        # iterate SET not array
    if n - 1 not in num_set:
        length = 1
        while n + length in num_set:
            length += 1
        best = max(best, length)
```

⚠️ Watch out: iterate over the **set**, not the original array — duplicates in array cause repeated counting.
⚠️ Intersection result must be a set, not list — a list accumulates duplicates from nums2.
⚠️ Lists aren't hashable — store `tuple(path)` / `(r, c)` tuples in sets and as dict keys.

---

## ── TWO POINTER ─────────────────────────────────────────────────────────────
# Real world: two people walking toward each other — they meet somewhere in the middle.

```python
# Opposite ends (sorted array problems)
left, right = 0, len(arr) - 1
while left < right:
    total = arr[left] + arr[right]
    if total == target:
        left += 1; right -= 1                            # found
    elif total < target:
        left += 1
    else:
        right -= 1

# Skip non-valid characters (palindrome pattern)
while left < right:
    while left < right and not s[left].isalnum():
        left += 1
    while left < right and not s[right].isalnum():
        right -= 1
    if s[left].lower() != s[right].lower():
        return False
    left += 1; right -= 1

# Slow / Fast pointer (middle of list, cycle detection)
slow = fast = head
while fast and fast.next:
    slow = slow.next
    fast = fast.next.next
# slow = middle when fast reaches end

# Three pointer (sort colors / Dutch flag)
lo, mid, hi = 0, 0, len(arr) - 1
while mid <= hi:
    if arr[mid] == 0:
        arr[lo], arr[mid] = arr[mid], arr[lo]; lo += 1; mid += 1
    elif arr[mid] == 1:
        mid += 1
    else:
        arr[mid], arr[hi] = arr[hi], arr[mid]; hi -= 1

# Same-direction scan+place (move zeroes / in-place partition)
# left = next write slot, right scans ahead
left = 0
for right in range(len(nums)):
    if nums[right] != 0:
        nums[left], nums[right] = nums[right], nums[left]
        left += 1
```

⚠️ Watch out: skip condition must ALSO check `left < right` — pointers can cross during skipping. Always guard both inner while loops.

```python
# Sorted count-diff (count pairs satisfying sum < target — batch count, don't check one at a time)
nums.sort()
left, right, count = 0, len(nums) - 1, 0
while left < right:
    if nums[left] + nums[right] < target:
        count += right - left   # every index in (left, right] also < target with this left
        left += 1               # this left fully resolved
    else:
        right -= 1
```

⚠️ Watch out: when sum < target, count ALL of `right-left` at once and advance `left` — do not just `count += 1` and move `right`, that silently drops valid pairs.

---

## ── SLIDING WINDOW ──────────────────────────────────────────────────────────
# Real world: a camera panning across a scene — expand right to see more, shrink left when invalid.

```python
# Variable window — expand until invalid, shrink until valid again
left = result = 0
freq = defaultdict(int)
for right, ch in enumerate(s):
    freq[ch] += 1                                        # expand right
    while window_invalid():                              # shrink left
        freq[s[left]] -= 1
        if freq[s[left]] == 0:
            del freq[s[left]]
        left += 1
    result = max(result, right - left + 1)

# Fixed window — size k (frequency map variant)
left = 0
smap = defaultdict(int)
for right, ch in enumerate(s):
    smap[ch] += 1                                        # expand right
    if right - left + 1 == k:                            # window full
        # record answer (e.g. pmap == smap — dict equality works directly)
        smap[s[left]] -= 1                               # shrink left
        if smap[s[left]] == 0:
            del smap[s[left]]
        left += 1

# Fixed window — size k (array/index variant)
for right in range(len(arr)):
    # add arr[right] to window
    if right >= k:
        pass  # remove arr[right - k] from window
    if right >= k - 1:
        pass  # record answer

# Matched counter trick (find all anagrams)
matched = 0
# matched == total unique chars needed → valid window
```

⚠️ Watch out: window size = `right - left + 1`. For matched counter, decrement matched only when count goes from 1→0 (just became unmatched), not every time you remove.
⚠️ Delete zero-count keys — `{'a': 0} == {}` is False, so stale zeros break dict-equality checks.

---

## ── INTERVALS ───────────────────────────────────────────────────────────────
# Real world: meeting time slots — find conflicts, merge overlaps, count rooms needed.

```python
import heapq

# Sort by start time (merge intervals)
intervals.sort(key=lambda x: x[0])

# Sort by end time (greedy — minimize removals)
intervals.sort(key=lambda x: x[1])

# Overlap check: [a,b] and [c,d] overlap when c <= b (after sorting by start)
# Merge: new end = max(current[1], next[1])

# Merge intervals pattern
merged = [intervals[0]]
for start, end in intervals[1:]:
    if merged[-1][1] >= start:
        merged[-1][1] = max(merged[-1][1], end)          # mutate last merged interval directly
    else:
        merged.append([start, end])

# Count rooms / max overlapping (heap of end times)
intervals.sort(key=lambda x: x[0])
end_times: list[int] = []                                # min-heap
for start, end in intervals:
    if end_times and end_times[0] <= start:
        heapq.heappop(end_times)
    heapq.heappush(end_times, end)
return len(end_times)                                    # rooms needed
```

⚠️ Watch out: merge end = `max(current[1], next[1])` NOT just `next[1]`. A smaller interval can be fully contained inside a larger one.

---

## ── TREEMAP ─────────────────────────────────────────────────────────────────
# Real world: a sorted phone book — you can jump to any entry and look left or right instantly.
# Python has no built-in TreeMap. Two options:
#   1. `bisect` on a sorted list — O(log n) search, O(n) insert. Fine when inserts are rare.
#   2. `sortedcontainers.SortedList / SortedDict` — O(log n) everything. Available on LeetCode;
#      say "I'd use SortedList" in an interview, or fall back to bisect / a heap.

```python
import bisect

keys = sorted(data)
i = bisect.bisect_left(keys, x)          # first index with keys[i] >= x
ceiling = keys[i] if i < len(keys) else None              # smallest key >= x
j = bisect.bisect_right(keys, x)         # first index with keys[j] > x
higher = keys[j] if j < len(keys) else None               # smallest key > x
floor = keys[j - 1] if j > 0 else None                    # largest key <= x
lower = keys[i - 1] if i > 0 else None                    # largest key < x
keys[0], keys[-1]                        # min / max key
bisect.insort(keys, x)                   # insert keeping order — O(n)

from sortedcontainers import SortedDict, SortedList
sd = SortedDict()
sd[k] = v
idx = sd.bisect_left(x)                  # same bisect semantics on keys
sd.peekitem(0); sd.peekitem(-1)          # min / max entry
sd.popitem(0);  sd.popitem(-1)           # remove and return min / max entry
sl = SortedList(); sl.add(x); sl.remove(x); sl[0]; sl[-1]
```

⚠️ Watch out: always bounds-check the bisect index before reading — `i == len(keys)` means no ceiling, `j == 0` means no floor.

---

## ── COMMON PYTHON UTILITIES ─────────────────────────────────────────────────

```python
# String / char — strings are IMMUTABLE
chars = list(s); "".join(chars)
s[i]; s[lo:hi]                           # [lo, hi) exclusive end
s.find(c)                                # -1 if missing (index() raises)
sub in s
str(int_val); int(s)
parts = []; parts.append(c); parts.pop(); "".join(parts)  # StringBuilder equivalent
s[::-1]                                  # reversed copy

# Character checks
c.isalnum(); c.isdigit(); c.isalpha()
c.lower(); c.upper()
ord(c) - ord('a')                        # char to 0-based index
chr(ord('a') + i)                        # index to char

# Number limits — Python ints never overflow
math.inf; -math.inf                      # sentinels for min/max tracking
float('inf')                             # same thing
max(a, b); min(a, b); abs(x)
a // b                                   # floor division (rounds toward -inf!)
int(a / b)                               # truncates toward 0 (C/Java-style division)
divmod(a, b)                             # (quotient, remainder)
-(-a // b)                               # ceil division without floats

# Lists
lst.reverse(); lst[::-1]
lst.sort(); sorted(lst, reverse=True)
lst[:]; list(lst)                        # copies
lst.pop(); lst.pop(0)                    # pop(0) is O(n) — use deque for queues
```

⚠️ Watch out: `-7 // 2 == -4` in Python (floors), but `int(-7 / 2) == -3` (truncates). Matters for RPN / expression evaluation.

---

## Common Mistakes — Group 1
# (from the original author's history — add your own as reviews surface them)
- **Prefix sum**: forgetting size is `n+1`, not `n`
- **Sliding window size**: using `right - left` instead of `right - left + 1`
- **Skip condition in two pointer**: inner while missing `left < right` guard
- **Merge intervals**: using `next[1]` as new end instead of `max(current[1], next[1])`

---

## Reference Card Examples (notes/reference/)
- Two Pointer: `reference/valid-palindrome-solved.md` · `reference/triplet-sum-to-zero-solved.md`
- Sliding Window: `reference/minimum-window-substring-solved.md` · `reference/find-all-anagrams-solved.md`
- Prefix Sum: `reference/subarray-sum-equals-k-solved.md` · `reference/range-sum-query-immutable-solved.md`
- Intervals: `reference/merge-intervals-solved.md` · `reference/non-overlapping-intervals-solved.md`
