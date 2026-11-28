# Remove All Adjacent Duplicates In String — Easy
Problem Link: https://leetcode.com/problems/remove-all-adjacent-duplicates-in-string/
Solved Date: 2026-03-24
Pattern Tag: stack / string / character-matching

## SRS Tracking
- Stage: 4
- Review Date: 2026-04-07
- Last Rating: Strong
- Review Count: 4
- Graduated: No

---

# Real World Analogy
Like popping bubble wrap — when two adjacent bubbles are the same, they both pop and their neighbors might now be adjacent and match, causing a chain reaction.

## Core Insight
Use a stack. If the current character equals the top of the stack, pop (they annihilate). Otherwise push. The remaining stack characters form the answer.

## Approach
Iterate through the string. For each char: if stack is non-empty and top == current char, pop. Otherwise push. At the end, join the stack into a string.

## Mental Model
```
┌──────────────────────────────────┬─────────────────────────────────────────────┐
│ Decision                         │ Why                                         │
├──────────────────────────────────┼─────────────────────────────────────────────┤
│ Pop on match (annihilation)      │ Matching adjacent pair eliminated →         │
│                                  │ their outer neighbors become adjacent       │
├──────────────────────────────────┼─────────────────────────────────────────────┤
│ Stack preserves processing order │ Stack bottom = leftmost surviving char;     │
│                                  │ build result by iterating bottom to top     │
├──────────────────────────────────┼─────────────────────────────────────────────┤
│ Use a list of chars as stack     │ Efficient: append = push, pop() =           │
│                                  │ pop, ''.join() builds result once           │
└──────────────────────────────────┴─────────────────────────────────────────────┘
```

## Pseudocode
```
stack = []
for each char c in s:
    if stack not empty AND stack.top == c:
        stack.pop()
    else:
        stack.push(c)
return join(stack)
```

## Complexity
- Time: O(n) — each character pushed/popped at most once
- Space: O(n) — stack

## Watch Out For
- Use a list of chars as the stack, then `"".join(stack)` once at the end — repeated `str +=` / slicing is O(n²)
- Chain reactions are handled naturally — each pop might expose the next pair

## Dry Run
`s = "abbaca"`
```
'a' → stack: [a]
'b' → 'b'!='a' → stack: [a,b]
'b' → 'b'=='b' → pop → stack: [a]
'a' → 'a'=='a' → pop → stack: []
'c' → stack: [c]
'a' → 'a'!='c' → stack: [c,a]
Result: "ca" ✓
```

## Boilerplate Template
```python
class Solution:
    def removeDuplicates(self, s: str) -> str:
        stack: list[str] = []  # list of chars as stack (strings are immutable)
        for c in s:
            if stack and stack[-1] == c:
                stack.pop()       # pop — annihilate pair
            else:
                stack.append(c)   # push
        return "".join(stack)
```
