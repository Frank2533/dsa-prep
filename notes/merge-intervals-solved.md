# Merge Intervals — Medium
Problem Link: https://leetcode.com/problems/merge-intervals/
Solved Date: 2026-03-24
Pattern Tag: intervals / sorting / greedy / overlap-merge

## SRS Tracking
- Stage: 4
- Review Date: 2026-07-22
- Last Rating: Okay
- Review Count: 5
- Graduated: No

---

# Real World Analogy
Like merging overlapping calendar appointments — sort them by start time, then fold each overlapping appointment into the previous one.

## Core Insight
Sort by start time. For each interval, if it overlaps with the last merged (start ≤ last.end), extend the end to max. Otherwise add as a new separate interval.

## Approach
Sort intervals by start. Maintain a result list. For each interval: compare its start with the last interval's end in result. If overlapping, update end. Otherwise append.

## Mental Model
```
┌──────────────────────────────────────┬───────────────────────────────────────┐
│ Decision                             │ Why                                   │
├──────────────────────────────────────┼───────────────────────────────────────┤
│ Sort by start time                   │ After sorting, only need to compare   │
│                                      │ each interval with the last one       │
├──────────────────────────────────────┼───────────────────────────────────────┤
│ Overlap: new.start <= last.end       │ ≤ means touching intervals merge too: │
│                                      │ [1,2],[2,3] → [1,3]                  │
├──────────────────────────────────────┼───────────────────────────────────────┤
│ Update end with max(last.end,new.end)│ New interval might be contained in    │
│                                      │ last: [1,10] absorbs [2,5]           │
└──────────────────────────────────────┴───────────────────────────────────────┘
```

## Pseudocode
```
sort intervals by intervals[i][0]
result = [intervals[0]]
for interval in intervals[1..]:
    last = result.last
    if interval[0] <= last[1]:
        last[1] = max(last[1], interval[1])  # extend
    else:
        result.append(interval)                  # no overlap, new entry
return result
```

## Complexity
- Time: O(n log n) — dominated by sort; merge pass is O(n)
- Space: O(n) — result list

## Watch Out For
- Sort before processing — unordered input breaks the approach
- `max(last.end, new.end)` — don't just set to new.end (contained case)
- Handle single interval input (result list starts with intervals[0])
- Don't track a separate `currEnd` variable as a copy of `currInterval[1]` — read/write `currInterval[1]` directly. A shadow copy drifts out of sync after a merge and causes missed merges on chained overlaps (2026-07-01 review bug).

## Dry Run
`[[1,3],[2,6],[8,10],[15,18]]`
```
Sort: already sorted by start
result = [[1,3]]
[2,6]: 2<=3 → extend → result=[[1,6]]
[8,10]: 8>6 → append → result=[[1,6],[8,10]]
[15,18]: 15>10 → append → result=[[1,6],[8,10],[15,18]] ✓
```

## Boilerplate Template
```python
class Solution:
    def merge(self, intervals: list[list[int]]) -> list[list[int]]:
        intervals.sort(key=lambda x: x[0])  # sort by start
        curr_interval = intervals[0]
        merged_intervals = [curr_interval]

        for next_start, next_end in intervals[1:]:
            if curr_interval[1] >= next_start:
                # merge — mutate curr_interval[1] directly (same list object is in merged_intervals)
                curr_interval[1] = max(curr_interval[1], next_end)
            else:
                curr_interval = [next_start, next_end]
                merged_intervals.append(curr_interval)
        return merged_intervals
```
