# Group 5 — Binary Search
# Patterns: Standard · First/Last Occurrence · Search on Answer · Rotated Array · 2D Matrix
# Prerequisite: Group 1 (sorted arrays) — binary search only works on monotonic/sorted spaces
# Daily read: open this when working on any binary search pattern (3 min)

---

## PREREQUISITE CHAIN
```
Sorted Array (Group 1)
    │
    ├──► Standard Binary Search (find target)
    │       │
    │       ├──► First occurrence (leftmost)
    │       ├──► Last occurrence (rightmost)
    │       └──► Lower bound / insertion point
    │
    ├──► Rotated Sorted Array variants
    │
    ├──► Search on Answer (binary search on value range, not index)
    │       │
    │       └──► Koko Eating Bananas · Capacity to Ship · Cutting Wood
    │
    └──► 2D Matrix binary search
```

---

## ── STANDARD BINARY SEARCH ──────────────────────────────────────────────────
# Real world: guessing a number — always cut the remaining range in half.

```python
lo, hi = 0, len(arr) - 1
while lo <= hi:                                     # lo <= hi — runs until range is empty
    mid = (lo + hi) // 2                            # Python ints don't overflow; // is integer division
    if arr[mid] == target:
        return mid
    elif arr[mid] < target:
        lo = mid + 1
    else:
        hi = mid - 1
return -1
```

⚠️ Watch out: use `//`, never `/` — `/` returns a float and `arr[3.0]` raises TypeError. (Say "in Java/C++ I'd write `lo + (hi - lo) / 2` to avoid overflow" if the interviewer asks — Python doesn't need it.)

---

## ── FIRST OCCURRENCE (leftmost target) ──────────────────────────────────────
# Keep searching LEFT after finding target.

```python
lo, hi, result = 0, len(arr) - 1, -1
while lo <= hi:
    mid = (lo + hi) // 2
    if arr[mid] == target:
        result = mid        # save answer
        hi = mid - 1        # keep searching LEFT for earlier occurrence
    elif arr[mid] < target:
        lo = mid + 1
    else:
        hi = mid - 1
return result
# stdlib: i = bisect.bisect_left(arr, target); i if i < len(arr) and arr[i] == target else -1
```

---

## ── LAST OCCURRENCE (rightmost target) ──────────────────────────────────────
# Keep searching RIGHT after finding target.

```python
lo, hi, result = 0, len(arr) - 1, -1
while lo <= hi:
    mid = (lo + hi) // 2
    if arr[mid] == target:
        result = mid        # save answer
        lo = mid + 1        # keep searching RIGHT for later occurrence
    elif arr[mid] < target:
        lo = mid + 1
    else:
        hi = mid - 1
return result
# stdlib: j = bisect.bisect_right(arr, target) - 1; j if j >= 0 and arr[j] == target else -1
```

---

## ── LOWER BOUND (insertion point) ───────────────────────────────────────────
# Smallest index where arr[index] >= target. Used for: Search Insert Position.

```python
lo, hi = 0, len(arr)                                # hi = len (not len-1) — can insert at end
while lo < hi:                                      # lo < hi (not lo <= hi)
    mid = (lo + hi) // 2
    if arr[mid] < target:
        lo = mid + 1
    else:
        hi = mid                                    # arr[mid] >= target: mid could be answer
return lo                                           # lo == hi == insertion point
# stdlib equivalent: bisect.bisect_left(arr, target)   (upper bound: bisect_right)
```

⚠️ Watch out: `hi = len(arr)` (not `len - 1`) and `lo < hi` (not `lo <= hi`). This is the lower bound template — different from standard search.
⚠️ Know the hand-written version cold — interviewers often ask you to implement it rather than call `bisect`.

---

## ── SEARCH ON ANSWER ─────────────────────────────────────────────────────────
# Real world: adjusting a dial — find the minimum setting that satisfies a condition.
# Use when: "find minimum/maximum X such that condition(X) is true"
# Signal words: "minimum speed", "minimum capacity", "minimum days"

```python
# Template
lo, hi = MIN_POSSIBLE_ANSWER, MAX_POSSIBLE_ANSWER
while lo < hi:                                      # lo < hi — converges to single answer
    mid = (lo + hi) // 2
    if feasible(mid):
        hi = mid                                    # mid works → try smaller (minimize)
    else:
        lo = mid + 1                                # mid doesn't work → need larger
return lo

# feasible() checks: "can we achieve the goal with value = mid?"

# Example — Koko Eating Bananas: can Koko eat all piles in h hours at speed k?
def feasible(piles: list[int], k: int, h: int) -> bool:
    hours = sum((pile + k - 1) // k for pile in piles)   # ceiling division
    return hours <= h
# lo = 1, hi = max(piles)
```

⚠️ Watch out: ceiling division = `(value + divisor - 1) // divisor` or `-(-value // divisor)`. Don't use `math.ceil(value / divisor)` — float rounding breaks on large values.
⚠️ For MAXIMIZE problems, flip it: `mid = (lo + hi + 1) // 2`, `if feasible(mid): lo = mid else: hi = mid - 1` — without the `+1` the loop never terminates.

---

## ── ROTATED SORTED ARRAY ────────────────────────────────────────────────────
# Real world: a sorted list that got cut and rearranged — one half is still sorted.
# Key insight: one of the two halves [lo,mid] or [mid,hi] is ALWAYS sorted. Check which one.

```python
# Search in Rotated Sorted Array
lo, hi = 0, len(arr) - 1
while lo <= hi:
    mid = (lo + hi) // 2
    if arr[mid] == target:
        return mid
    if arr[lo] <= arr[mid]:                          # LEFT half is sorted
        if arr[lo] <= target < arr[mid]:
            hi = mid - 1                             # target in left
        else:
            lo = mid + 1                             # target in right
    else:                                            # RIGHT half is sorted
        if arr[mid] < target <= arr[hi]:
            lo = mid + 1                             # target in right
        else:
            hi = mid - 1                             # target in left
return -1

# Find Minimum in Rotated Array
lo, hi = 0, len(arr) - 1
while lo < hi:
    mid = (lo + hi) // 2
    if arr[mid] > arr[hi]:
        lo = mid + 1                                 # min is in right half
    else:
        hi = mid                                     # mid could be min
return arr[lo]
```

⚠️ Watch out: use `arr[lo] <= arr[mid]` with `<=` to handle the case where `lo == mid` (2-element array). Using `<` misses this edge case.

---

## ── 2D MATRIX BINARY SEARCH ─────────────────────────────────────────────────
# Treat the entire 2D matrix as a 1D sorted array.

```python
# Matrix where each row is sorted AND first element of next row > last of current
m, n = len(matrix), len(matrix[0])
lo, hi = 0, m * n - 1
while lo <= hi:
    mid = (lo + hi) // 2
    r, c = divmod(mid, n)                            # convert 1D index to 2D
    val = matrix[r][c]
    if val == target:
        return True
    elif val < target:
        lo = mid + 1
    else:
        hi = mid - 1
return False
```

⚠️ Watch out: `row, col = divmod(mid, n)` (divide by COLUMN count). This only works when the matrix is fully sorted end-to-end (LeetCode 74). Not for LeetCode 240 (each row/col sorted separately).

---

## ── FIND PEAK ELEMENT ────────────────────────────────────────────────────────
# Key insight: if arr[mid] < arr[mid+1], a peak exists in the right half (always move toward uphill).

```python
lo, hi = 0, len(arr) - 1
while lo < hi:
    mid = (lo + hi) // 2
    if arr[mid] < arr[mid + 1]:
        lo = mid + 1                                 # uphill → peak is right
    else:
        hi = mid                                     # downhill → peak is here or left
return lo
```

---

## Common Mistakes — Group 5
# (from the original author's history — add your own as reviews surface them)
- **Division**: using `/` instead of `//` for `mid` — float index → TypeError
- **Lower bound**: using `hi = len(arr) - 1` instead of `hi = len(arr)`
- **Lower bound**: using `lo <= hi` instead of `lo < hi`
- **Search on answer**: using `math.ceil(a / b)` instead of integer ceiling `(v + d - 1) // d`
- **Rotated array**: using `<` instead of `<=` in `arr[lo] <= arr[mid]` — misses 2-element edge case
- **First occurrence**: returning immediately on match instead of saving + continuing left

---

## Reference Card Examples (notes/reference/)
- Standard: `reference/search-2d-matrix-solved.md`
- First/Last: `reference/find-first-last-position-sorted-array-solved.md`
- Lower bound: `reference/search-insert-position-solved.md`
- Search on answer: `reference/koko-eating-bananas-solved.md` · `reference/cutting-wood-solved.md`
- Rotated: `reference/search-rotated-sorted-array-solved.md` · `reference/find-minimum-rotated-sorted-array-solved.md`
- Peak: `reference/find-peak-element-solved.md`
- Hard: `reference/median-two-sorted-arrays-solved.md`
