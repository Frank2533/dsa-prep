# Valid Palindrome — Easy
Problem Link: https://leetcode.com/problems/valid-palindrome/
Solved Date: 2026-03-24
Pattern Tag: two-pointer / string / alphanumeric-filter

## SRS Tracking
- Stage: 6
- Review Date: 2026-07-20
- Last Rating: Strong
- Review Count: 5
- Graduated: Yes

---

# Real World Analogy
Like reading a license plate from both ends simultaneously, skipping any decorative symbols — if every alphanumeric character matches its mirror, it's a palindrome.

## Core Insight
Two pointers from both ends; skip non-alphanumeric characters; compare lowercased characters. Return false on first mismatch.

## Approach
`left = 0`, `right = len(s) - 1`. Skip non-alphanumeric (`not s[i].isalnum()`) on both sides. Compare `s[left].lower() == s[right].lower()`. If mismatch, return false. If pointers cross, return true.

## Mental Model
```
┌──────────────────────────────────────┬───────────────────────────────────────┐
│ Decision                             │ Why                                   │
├──────────────────────────────────────┼───────────────────────────────────────┤
│ c.isalnum()                          │ Only alphanumeric counts — spaces,    │
│                                      │ commas, etc. are skipped              │
├──────────────────────────────────────┼───────────────────────────────────────┤
│ toLowerCase before comparing         │ "A" and "a" are the same palindrome   │
│                                      │ character                             │
├──────────────────────────────────────┼───────────────────────────────────────┤
│ Skip BOTH pointers independently     │ Left might need multiple skips before │
│                                      │ right finds its alphanumeric char     │
└──────────────────────────────────────┴───────────────────────────────────────┘
```

## Pseudocode
```
left = 0, right = n-1
while left < right:
    while left < right AND !isAlphanumeric(s[left]): left++
    while left < right AND !isAlphanumeric(s[right]): right--
    if toLowerCase(s[left]) != toLowerCase(s[right]): return False
    left++, right--
return True
```

## Complexity
- Time: O(n) — each pointer moves at most n steps total
- Space: O(1) — in-place, no converted string

## Watch Out For
- Skip condition must also check `left < right` — pointers could cross during skipping
- Don't build a cleaned copy (`''.join(filter(...))`) unless asked — two pointers keep it O(1) space
- Input with only non-alphanumeric characters (e.g. `" "`) → returns true (valid empty palindrome)

## Dry Run
Input: `"A man, a plan, a canal: Panama"`
```
left=0(A), right=29(a) → 'a'=='a' ✓ → left=1, right=28
skip '  ',' ',',' → left=2(m), right=27(m) → match ✓
...continues matching m-a-n-a-c-a-n-a-l-p-a-n-a-m-a
→ return True ✓
```

## Boilerplate Template
```python
class Solution:
    def isPalindrome(self, s: str) -> bool:
        left, right = 0, len(s) - 1
        while left < right:
            while left < right and not s[left].isalnum():
                left += 1
            while left < right and not s[right].isalnum():
                right -= 1
            if s[left].lower() != s[right].lower():
                return False
            left += 1
            right -= 1
        return True
```
