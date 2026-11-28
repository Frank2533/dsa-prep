# Range Sum Query - Immutable — Easy
Problem Link: https://leetcode.com/problems/range-sum-query-immutable/
Solved Date: 2026-03-25
Pattern Tag: prefix-sum / design / O(1)-query

## SRS Tracking
- Stage: 4
- Review Date: 2026-04-07
- Last Rating: Strong
- Review Count: 4
- Graduated: No

---

# Real World Analogy
Like a running odometer — precompute cumulative mileage at each city. To find distance between city A and city B, just subtract their odometer readings.

## Core Insight
Build a prefix sum array where `prefix[i] = sum of nums[0..i-1]`. Query `[l, r]` = `prefix[r+1] - prefix[l]`. O(1) per query after O(n) build.

## Approach
Constructor: build `prefix[]` of size `n+1`. `prefix[0] = 0`, `prefix[i] = prefix[i-1] + nums[i-1]`. `sumRange(l, r)` = `prefix[r+1] - prefix[l]`.

## Mental Model
```
┌──────────────────────────────────────┬───────────────────────────────────────┐
│ Decision                             │ Why                                   │
├──────────────────────────────────────┼───────────────────────────────────────┤
│ prefix size = n+1 (not n)            │ prefix[0]=0 as sentinel; avoids       │
│                                      │ special case when l=0                 │
├──────────────────────────────────────┼───────────────────────────────────────┤
│ sumRange = prefix[r+1] - prefix[l]   │ prefix[r+1] = sum[0..r],              │
│                                      │ prefix[l] = sum[0..l-1]               │
│                                      │ difference = sum[l..r]                │
└──────────────────────────────────────┴───────────────────────────────────────┘
```

## Pseudocode
```
build: prefix[0]=0; prefix[i] = prefix[i-1] + nums[i-1] for i in 1..n
query(l, r): return prefix[r+1] - prefix[l]
```

## Complexity
- Time: O(n) build, O(1) query
- Space: O(n) — prefix array

## Watch Out For
- `prefix[r+1] - prefix[l]` not `prefix[r] - prefix[l-1]` (off-by-one)
- prefix array is size n+1 to handle l=0 queries cleanly

## Dry Run
`nums = [−2, 0, 3, −5, 2, −1]`
```
prefix = [0, −2, −2, 1, −4, −2, −3]
sumRange(0,2) = prefix[3] - prefix[0] = 1 - 0 = 1 ✓
sumRange(2,5) = prefix[6] - prefix[2] = −3 − (−2) = −1 ✓
```

## Boilerplate Template
```python
class NumArray:
    def __init__(self, nums: list[int]):
        self.prefix_sums = [nums[0]]  # first element seeds the prefix sums

        # each entry = previous prefix + current element
        for i in range(1, len(nums)):
            self.prefix_sums.append(self.prefix_sums[i - 1] + nums[i])

    def sumRange(self, left: int, right: int) -> int:
        if left == 0:  # range starts at 0 → the prefix IS the answer
            return self.prefix_sums[right]
        # subtract everything before left (left - 1) to keep left inclusive
        return self.prefix_sums[right] - self.prefix_sums[left - 1]
```
